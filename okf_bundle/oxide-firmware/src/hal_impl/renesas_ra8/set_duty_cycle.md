---
okf_version: "0.2"
type: Function
title: set_duty_cycle
resource: oxide-firmware/src/hal_impl/renesas_ra8.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/renesas_ra8/set_duty_cycle
language: rust
---

# set_duty_cycle

## Signature

```rust
impl RenesasPeakAndHoldPwm { fn set_duty_cycle(&mut self, _duty: u16) -> Result<(), Self::Error> }
```

## Source
Lines 22–22 in `oxide-firmware/src/hal_impl/renesas_ra8.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [renesas_ra8](/oxide-firmware/src/hal_impl/renesas_ra8.md) |
