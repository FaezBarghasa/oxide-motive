---
okf_version: "0.2"
type: Function
title: adc_task
description: "[embassy_executor::task]"
resource: redox/oxide-firmware/src/io/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/io/mod/adc_task
language: rust
---

# adc_task

[embassy_executor::task]

## Signature

```rust
pub fn adc_task(mut adc: Adc<'static, embassy_stm32::peripherals::ADC1>)
```

## Decorators

- `embassy_executor::task`

## Visibility

- `pub`

## Docstring

[embassy_executor::task]

## Source
Lines 11–23 in `redox/oxide-firmware/src/io/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [io](/redox/oxide-firmware/src/io/mod.md) |
| called_by | [main](/redox/oxide-firmware/src/main/main.md) |
