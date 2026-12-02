---
okf_version: "0.2"
type: Function
title: main
description: "[embassy_executor::main]"
resource: redox/oxide-firmware/src/main.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/main/main
language: rust
---

# main

[embassy_executor::main]

## Signature

```rust
fn main(spawner: Spawner)
```

## Decorators

- `embassy_executor::main`

## Docstring

[embassy_executor::main]

## Source
Lines 22–38 in `redox/oxide-firmware/src/main.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [src](/redox/oxide-firmware/src/main.md) |
| calls | [adc_task](/redox/oxide-firmware/src/io/mod/adc_task.md) |
| calls | [transport_rx_task](/redox/oxide-firmware/src/transport/mod/transport_rx_task.md) |
| calls | [transport_tx_task](/redox/oxide-firmware/src/transport/mod/transport_tx_task.md) |
| calls | [scheduler_manager_task](/redox/oxide-firmware/src/scheduler/mod/scheduler_manager_task.md) |
