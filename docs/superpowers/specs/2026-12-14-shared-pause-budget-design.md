# Shared pause budget for price and stove pauses

## Why

When it is below 0 °C the basement and parts of the top floor get too cold. The stove is on the
middle floor and cannot heat the basement. Today stove pauses are free: they are not charged to
the 360-minute price budget, and when the stove covers a planned price pause the planner spends
that budget again later in the day. On cold days the pump was paused 9–12 h per day (the
720-minute guard cap fired 166 times), and price pauses chained directly into stove pauses for
up to 6 h at a time, with the heating circuit down to 19–21 °C.

## Goal

One rolling 24 h budget of **360 minutes** that covers **price and stove pauses together** and
limits both: a fire uses up pause time instead of moving it to later in the day.

Non-goals (possible later steps, not now): budget or pause length scaled by outdoor
temperature; heating-circuit comfort guard; letting price recovery block stove pauses; changing
the guard's 720-minute cap.

## Approaches

- **A. Planner only:** stove minutes count against the budget the planner uses, so after a fire
  there are fewer price pauses. Stove pauses stay unlimited (up to the guard cap). Rejected: the
  stove alone paused the pump 5–9 h on the cold days.
- **B. Planner and controller (chosen by the developer):** as A, and a stove pause does not start,
  or ends, once the shared budget is used up.

## Design

- **Config:** the budget moves out of `price_pause` into its own section, since it is no longer
  about price pauses only (agent's call; the config forbids unknown keys, so
  `/etc/heatpump/config.yaml` is updated in the same deploy):
  ```yaml
  pause_budget:
    minutes_per_24h: 360     # price + stove pauses together, rolling 24 h
  ```
- **Stove threshold (config only, on the Pi):** `burning_above_c: 45`, `hysteresis_c: 5`: the
  pause starts sooner after the fire is lit and still ends at 40 °C.
- **Planner:** the rolling budget counts already-paused minutes of every kind, not only price
  pauses (`budget.paused_minutes_per_slot`). Everything else, including re-planning while the
  stove burns, stays as is.
- **Controller:**
  - A stove pause does not start when less than `stove.min_pause_minutes` (30) is left of the
    shared budget.
  - Any running pause, stove or price, ends when the shared budget is used up, with end reason
    `budget`. The usual recovery follows.
  - As minutes older than 24 h drop out of the window, budget frees up and a stove pause may start
    again if the stove is still burning and recovery is over.
- **Status, plan doc, README, `config.example.yaml`:** say that the budget is shared.
- **Tests first:** planner with stove minutes in the history leaves less room for price pauses;
  controller does not start a stove pause with < 30 min budget left, and ends a running stove
  pause at the budget with reason `budget`.

## Safety

The change only narrows the relay's reach (shorter and fewer pauses). The guard is unchanged.

## Left to the builder

Names of helper functions and where the "budget left" calculation lives (in `budget.py`, pure).
