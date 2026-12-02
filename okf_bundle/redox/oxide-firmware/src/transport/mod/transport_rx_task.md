---
okf_version: "0.2"
type: Function
title: transport_rx_task
description: "[embassy_executor::task]"
resource: redox/oxide-firmware/src/transport/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/transport/mod/transport_rx_task
language: rust
---

# transport_rx_task

[embassy_executor::task]

## Signature

```rust
pub fn transport_rx_task(mut rx: UartRx<'static, embassy_stm32::peripherals::USART1, Async>)
```

## Decorators

- `embassy_executor::task`

## Visibility

- `pub`

## Docstring

[embassy_executor::task]

## Source
Lines 18–35 in `redox/oxide-firmware/src/transport/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [transport](/redox/oxide-firmware/src/transport/mod.md) |
| called_by | [main](/redox/oxide-firmware/src/main/main.md) |
