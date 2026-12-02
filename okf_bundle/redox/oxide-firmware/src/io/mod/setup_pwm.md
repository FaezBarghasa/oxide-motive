---
okf_version: "0.2"
type: Function
title: setup_pwm
resource: redox/oxide-firmware/src/io/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/io/mod/setup_pwm
language: rust
---

# setup_pwm

## Signature

```rust
pub fn setup_pwm(
    timer: embassy_stm32::peripherals::TIM1,
    pin: embassy_stm32::peripherals::PA8,
) -> SimplePwm<'static, embassy_stm32::peripherals::TIM1>
```

## Visibility

- `pub`

## Source
Lines 25–33 in `redox/oxide-firmware/src/io/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [io](/redox/oxide-firmware/src/io/mod.md) |
