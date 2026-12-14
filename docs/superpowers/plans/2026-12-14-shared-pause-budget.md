# Shared Pause Budget Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** One rolling 24 h budget of 360 minutes that limits price and stove pauses together.

**Architecture:** The budget moves from `price_pause` to a new `pause_budget` config section. The
pure planner counts paused minutes of every kind against it. The controller stops a stove pause
from starting when less than `stove.min_pause_minutes` is left, and ends any running pause when
the budget is used up (end reason `budget`). The guard is unchanged.

**Tech Stack:** Python 3.13, uv, pydantic, pytest, ruff.

**Spec:** `docs/superpowers/specs/2026-12-14-shared-pause-budget-design.md`

## Global Constraints

- Budget: `pause_budget.minutes_per_24h`, default **360**, `ge=0`, counts price + stove minutes in the rolling 24 h window.
- Stove config on the Pi: `burning_above_c: 45`, `hysteresis_c: 5`.
- Planner, guard and `budget.py` stay pure (no I/O). Guard rules are not changed.
- No commits until the developer has reviewed the change (AGENTS.md). Run `uv run ruff format . && uv run ruff check .` and `uv run pytest` after each task.
- Deploy only the changed files to `/home/ulrik/heatpump` on the Pi; don't touch `.venv`.

## Review Focus

1. **The budget runs out in the middle of a stove pause:** the pause ends with reason `budget`, recovery follows, and no new stove pause starts while less than 30 min is left (Task 2 test).
2. **The stove is lit during a price pause with less than 30 min of budget left:** no stove pause starts. The price pause follows its plan and the budget, and is not kept alive by "the stove takes over" (Task 2 test).
3. **The budget frees up while the stove still burns:** once the recovery is over and at least 30 min are free again, a stove pause starts (Task 2 test).
4. **An old config file with `price_pause.budget_minutes_per_24h`:** loading fails with a validation error naming the key, rather than silently using a default (Task 1 test). The Pi config is updated before the restart (Task 3).
5. **A restart while a pause is running and the budget is nearly spent:** the resumed pause still ends at the budget, because minutes come from `pause_events` (covered by the Task 2 logic; no extra test).

---

### Task 1: Shared budget in config and planner

**Files:**
- Modify: `src/heatpump/config.py`, `src/heatpump/budget.py`, `src/heatpump/planner.py`, `src/heatpump/replay.py`, `src/heatpump/controller.py` (`_replan` only), `src/heatpump/cli.py` (`plan now`, `replay`), `config.example.yaml`
- Test: `tests/test_config.py`, `tests/test_budget.py`, `tests/test_planner.py`, `tests/test_planner_scoring.py`, `tests/test_replay.py`

**Interfaces:**
- Produces:
  - `class PauseBudgetSettings(_Section)` with `minutes_per_24h: int = Field(default=360, ge=0)`; `Settings.pause_budget: PauseBudgetSettings`. `PricePauseSettings.budget_minutes_per_24h` is removed.
  - `PauseRules.from_settings(settings: PricePauseSettings, budget_minutes: float) -> PauseRules`
  - `planner.plan_pauses(quarters, history, now, settings, stove_pause=None, stove_settings=None, *, budget_minutes_per_24h: int) -> Plan`
  - `budget.paused_minutes_per_slot(events, first_slot, count, now) -> list[float]` now counts **all** kinds.
  - `replay.replay_day(quarters, start, end, settings, budget_minutes_per_24h: int) -> ReplayResult`
  - `budget.price_paused_minutes_last_24h` is deleted (unused, and its docstring states the old rule), together with its test.

- [ ] **Step 1: Write the failing tests**

`tests/test_config.py`:
```python
def test_the_pause_budget_has_its_own_section() -> None:
    assert Settings().pause_budget.minutes_per_24h == 360


def test_the_old_price_budget_key_is_rejected() -> None:
    with pytest.raises(ValidationError, match="budget_minutes_per_24h"):
        PricePauseSettings(budget_minutes_per_24h=360)
```
Replace the assertion at `tests/test_config.py:33` with one on `settings.pause_budget.minutes_per_24h`.

`tests/test_budget.py`:
```python
def test_paused_minutes_per_slot_counts_stove_pauses_too() -> None:
    # one stove event covering the first two quarters
    assert budget.paused_minutes_per_slot([stove_event(first_slot, 30)], first_slot, 3, NOW) == [
        15,
        15,
        0,
    ]
```
Delete `test_price_paused_minutes_last_24h_ignores_stove_pauses`.

`tests/test_planner.py`: replace `test_a_stove_pause_in_history_does_not_use_price_budget_or_recovery` with:
```python
def test_a_stove_pause_in_history_uses_the_budget_but_not_price_recovery() -> None:
    now = DAY_START + timedelta(hours=12)
    stove = stove_event(now - timedelta(hours=5), minutes=295)  # ended 5 min ago
    prices = [9.0] * 2 + [1.0] * 94
    pauses = plan_day(prices, [stove], now)
    assert pauses[0].start == planner.floor_to_quarter(now)  # no price recovery after a stove pause
    assert minutes_paused(pauses) <= BUDGET - 295  # only 65 min left in the window


def test_a_stove_pause_that_used_the_whole_budget_leaves_no_price_pauses() -> None:
    now = DAY_START + timedelta(hours=12)
    stove = stove_event(now - timedelta(hours=7), minutes=360)
    assert plan_day([9.0] * 8 + [1.0] * 40, [stove], now) == []  # horizon ends before it ages out
```
Add a module constant `BUDGET = 360` and a `stove_event(start, minutes)` helper next to `price_event`. `plan_day` takes `budget_minutes_per_24h: int = BUDGET` and passes it on. Replace every `SETTINGS.budget_minutes_per_24h` / `settings.budget_minutes_per_24h` in the planner, scoring and replay tests with the budget the test passed. In the property test (line 362), draw the budget separately and pass it. `test_zero_budget_gives_no_pauses` passes `budget_minutes_per_24h=0`. The rule check at line 94 counts history events of every kind.

- [ ] **Step 2: Run the tests to verify they fail**

Run: `uv run pytest tests/test_config.py tests/test_budget.py tests/test_planner.py tests/test_planner_scoring.py tests/test_replay.py -q`
Expected: FAIL (no `pause_budget`, unexpected keyword `budget_minutes_per_24h`, stove minutes not counted).

- [ ] **Step 3: Implement**

- `config.py`: add `PauseBudgetSettings`, register it in `Settings` right after `price_pause`, and remove the field from `PricePauseSettings`.
- `budget.py`: `paused_minutes_per_slot` drops the `PauseKind.PRICE` filter. Its docstring becomes "Paused minutes, price and stove, inside each of ...". Delete `price_paused_minutes_last_24h`.
- `planner.py`: `plan_pauses` gains the keyword-only `budget_minutes_per_24h` and passes it to `PauseRules.from_settings`. Update the module docstring and the `:param:` list. `_blocked_slots` is unchanged: price recovery still comes from price pauses only.
- Callers pass `settings.pause_budget.minutes_per_24h`: `Controller._replan`, `cli.plan_now`, `cli.replay_command` → `replay.replay_day` → `plan_pauses`.
- `config.example.yaml`: remove the key from `price_pause` and add, after that section:
  ```yaml
  pause_budget:
    minutes_per_24h: 360              # price + stove pauses together, rolling 24 h
  ```

- [ ] **Step 4: Run all tests and the linter**

Run: `uv run ruff format . && uv run ruff check . && uv run pytest -q`
Expected: all pass. `test_stove_pauses_are_not_charged_to_the_price_budget_but_overrule_the_plan` in `tests/test_controller.py` may now fail on its last assertion. If it does, rename it to `test_a_stove_pause_overrules_the_plan` and drop the "budget moved to the next peak" assertion, because Task 2 defines the new behaviour.

---

### Task 2: The controller enforces the shared budget

**Files:**
- Modify: `src/heatpump/budget.py`, `src/heatpump/controller.py`
- Test: `tests/test_budget.py`, `tests/test_controller.py`

**Interfaces:**
- Consumes: `Settings.pause_budget.minutes_per_24h`, `budget.paused_minutes` (Task 1).
- Produces: `budget.minutes_left(events: Sequence[PauseEvent], now: datetime, budget_minutes: float) -> float`, which is `max(0.0, budget_minutes - paused_minutes(events, now - WINDOW, now, now))` and counts all kinds, including an open pause up to `now`.

- [ ] **Step 1: Write the failing tests**

`tests/test_budget.py`:
```python
def test_minutes_left_counts_price_and_stove_and_never_goes_negative() -> None:
    events = [price_event(NOW - timedelta(hours=3), 60), stove_event(NOW - timedelta(hours=2), 90)]
    assert budget.minutes_left(events, NOW, 360) == 210
    assert budget.minutes_left(events, NOW, 100) == 0
```

`tests/test_controller.py`: build each rig with `pause_budget.minutes_per_24h` set as stated, using the rig's existing settings override.
```python
def test_the_budget_ends_a_stove_pause_and_recovery_follows() -> None:
    # budget 120; stove lit at T0+30 min and burning throughout
    # at T0+30m+120m: the stove event has end_reason "budget"; the next tick's mode is RECOVERY
    # after the recovery is over, the mode is RUNNING (not PAUSED_STOVE): less than 30 min is left

def test_no_stove_pause_starts_with_less_than_the_minimum_left() -> None:
    # history holds a price event of (budget - 20) minutes that ended long enough ago for its
    # recovery to be over; stove lit → mode RUNNING, relay released

def test_a_stove_lit_during_a_price_pause_with_little_budget_left_does_not_take_over() -> None:
    # budget set so that < 30 min is left once the first price pause has run 10 min
    # lighting the stove keeps mode PAUSED_PRICE (no "stove_override"); the pause ends at the
    # plan's end or at the budget, whichever comes first; it never runs past the plan

def test_a_stove_pause_starts_again_when_old_minutes_leave_the_window() -> None:
    # budget 120, a stove pause that used it all; keep the stove burning; once 30 min have aged
    # out of the window and recovery is over, the mode is PAUSED_STOVE again
```
Write each one as concrete ticks with the rig's existing helpers (`run_until`, `tick(temp)`, `events()`). The comments give the expected outcomes.

- [ ] **Step 2: Run the tests to verify they fail**

Run: `uv run pytest tests/test_budget.py tests/test_controller.py -q`
Expected: the new tests FAIL; everything else passes.

- [ ] **Step 3: Implement**

- `budget.py`: add `minutes_left`.
- `controller.py`, in `_tick`, before `_end_pause_if_over`:
  ```python
  events = db.pause_events_since(self._conn, now - budget.WINDOW)
  left = budget.minutes_left(events, now, self._settings.pause_budget.minutes_per_24h)
  stove_may_start = left >= self._settings.stove.min_pause_minutes
  ```
  Re-read `events` after `_end_pause_if_over`, as today, because a closed pause changes the recovery.
- `_end_pause_if_over(now, stove_state, left, stove_may_start)`: first, if there is an active pause and `left <= 0`, close it with `"budget"` and return. In the price branch, the "stove takes over" early return applies only when `stove_may_start`.
- `_wanted_pause` gets `burning and stove_may_start` in place of `burning`. A stove pause that is already active stays wanted until its own rules or the budget end it. Keep the raw `burning` for `_replan_reason`, because re-plan triggers still follow the real stove state.
- Update the module docstring: every pause, price or stove, is charged to one shared budget.

- [ ] **Step 4: Run all tests and the linter**

Run: `uv run ruff format . && uv run ruff check . && uv run pytest -q`
Expected: all pass.

---

### Task 3: Status, docs, and deploy to the Pi

**Files:**
- Modify: `src/heatpump/status.py`, `src/heatpump/cli.py` (`_status_table`), `docs/plan.md`, `README.md` if it mentions the budget
- Test: `tests/test_status.py`, `tests/test_cli_control.py` (whichever asserts the status text and JSON)
- On the Pi: `/etc/heatpump/config.yaml`

**Interfaces:**
- Consumes: `Settings.pause_budget.minutes_per_24h`.
- Produces: `PausedMinutes.budget: float` (the configured minutes); status JSON `paused_24h.budget`; the text row "Paused, last 24 h" ends with `total N of B min budget`.

- [ ] **Step 1: Write the failing test** asserting `report.paused_24h.budget == 360`, the JSON key `budget`, and `"of 360 min budget"` in the status text.
- [ ] **Step 2: Run it to verify it fails:** `uv run pytest tests/test_status.py tests/test_cli_control.py -q` → FAIL.
- [ ] **Step 3: Implement** in `status.collect` and `_status_table`. In `docs/plan.md`:
  - §1 table: stove pauses are charged to the shared budget.
  - §1 paragraph: re-planning while burning means the stove uses up the budget, not that the budget moves.
  - §3 YAML: the new section and stove 50/10 unchanged as the example default.
  - §5 step 1: "paused minutes of every kind".
- [ ] **Step 4: Run everything:** `uv run ruff format . && uv run ruff check . && uv run pytest -q` → all pass.
- [ ] **Step 5: Developer review.** Show the diff summary and wait for the developer's go-ahead before deploying.
- [ ] **Step 6: Deploy after the go-ahead.**
  - Back up `/etc/heatpump/config.yaml` to `config.yaml.bak-2026-12-14`.
  - Edit it: remove `price_pause.budget_minutes_per_24h`, add the `pause_budget` section, and set `stove.burning_above_c: 45`, `stove.hysteresis_c: 5`.
  - `rsync` only the changed `src/heatpump/*.py` files.
  - Run `heatpump --config /etc/heatpump/config.yaml plan now` on the Pi to prove the config loads.
  - `sudo systemctl restart heatpump`, then check `heatpump status` and `journalctl -u heatpump -n 30`.
- [ ] **Step 7: Commit after the developer has reviewed** the spec, the plan and the code together:
  ```bash
  git add -- src tests config.example.yaml docs README.md
  git commit -m "Charge price and stove pauses to one shared 24 h budget"
  ```
