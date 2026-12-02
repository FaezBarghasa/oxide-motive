---
okf_version: "0.2"
type: Function
title: read_channel
resource: oxide-hal/src/nxp_s32k.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/nxp_s32k/read_channel
language: rust
---

# read_channel

## Signature

```rust
impl NxpS32kAdc { fn read_channel(&mut self, channel: u8) -> Result<u16, Self::Error> }
```

## Source
Lines 32–36 in `oxide-hal/src/nxp_s32k.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [nxp_s32k](/oxide-hal/src/nxp_s32k.md) |
