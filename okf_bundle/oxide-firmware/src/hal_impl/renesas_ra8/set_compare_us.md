---
okf_version: "0.2"
type: Function
title: set_compare_us
resource: oxide-firmware/src/hal_impl/renesas_ra8.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/renesas_ra8/set_compare_us
language: rust
---

# set_compare_us

## Signature

```rust
impl RenesasEngineTimer { fn set_compare_us(&mut self, _channel: u8, _ticks_us: u32) -> Result<(), Self::Error> }
```

## Source
Lines 10–10 in `oxide-firmware/src/hal_impl/renesas_ra8.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [renesas_ra8](/oxide-firmware/src/hal_impl/renesas_ra8.md) |
