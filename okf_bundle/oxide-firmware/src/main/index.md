# main

## Classs

- [Local](Local.md) — [local]
- [Shared](Shared.md) — [shared]

## Functions

- [crank_edge](crank_edge.md) — [task(binds = TIM3_CH1, priority = 3, local = [trigger_decoder], shared = [rpm, angle, engine_state])]
- [idle](idle.md) — [idle]
- [init](init.md) — [init]
- [protocol_rx_task](protocol_rx_task.md) — [task(priority = 1)]
- [sensor_and_math_task](sensor_and_math_task.md) — [task(priority = 2)]
- [timer_compare](timer_compare.md) — [task(binds = TIM2, priority = 4, local = [timer, gpio, scheduler])]
