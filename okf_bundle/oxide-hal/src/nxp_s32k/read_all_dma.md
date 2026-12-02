---
okf_version: "0.2"
type: Function
title: read_all_dma
resource: oxide-hal/src/nxp_s32k.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/nxp_s32k/read_all_dma
language: rust
---

# read_all_dma

## Signature

```rust
impl NxpS32kAdc { fn read_all_dma(&mut self, buffer: &mut [u16]) -> Result<(), Self::Error> }
```

## Source
Lines 38–44 in `oxide-hal/src/nxp_s32k.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [nxp_s32k](/oxide-hal/src/nxp_s32k.md) |
