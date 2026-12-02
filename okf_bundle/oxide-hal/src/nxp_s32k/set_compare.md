---
okf_version: "0.2"
type: Function
title: set_compare
resource: oxide-hal/src/nxp_s32k.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/nxp_s32k/set_compare
language: rust
---

# set_compare

## Signature

```rust
impl NxpS32kEngineTimer { fn set_compare(&mut self, channel: u8, ticks: u32) -> Result<(), Self::Error> }
```

## Source
Lines 72–81 in `oxide-hal/src/nxp_s32k.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [nxp_s32k](/oxide-hal/src/nxp_s32k.md) |
