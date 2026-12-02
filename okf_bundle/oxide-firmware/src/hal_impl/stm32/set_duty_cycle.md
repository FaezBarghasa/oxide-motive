---
okf_version: "0.2"
type: Function
title: set_duty_cycle
resource: oxide-firmware/src/hal_impl/stm32.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/stm32/set_duty_cycle
language: rust
---

# set_duty_cycle

## Signature

```rust
impl Stm32PeakAndHoldPwm { fn set_duty_cycle(&mut self, _duty: u16) -> Result<(), Self::Error> }
```

## Source
Lines 71–71 in `oxide-firmware/src/hal_impl/stm32.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [stm32](/oxide-firmware/src/hal_impl/stm32.md) |
