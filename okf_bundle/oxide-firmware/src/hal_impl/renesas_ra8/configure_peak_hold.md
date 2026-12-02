---
okf_version: "0.2"
type: Function
title: configure_peak_hold
resource: oxide-firmware/src/hal_impl/renesas_ra8.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/renesas_ra8/configure_peak_hold
language: rust
---

# configure_peak_hold

## Signature

```rust
impl RenesasPeakAndHoldPwm { fn configure_peak_hold(&mut self, _peak_time_us: u16, _hold_duty_percent: u8) -> Result<(), Self::Error> }
```

## Source
Lines 25–27 in `oxide-firmware/src/hal_impl/renesas_ra8.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [renesas_ra8](/oxide-firmware/src/hal_impl/renesas_ra8.md) |
