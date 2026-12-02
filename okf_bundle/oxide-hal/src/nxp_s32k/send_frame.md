---
okf_version: "0.2"
type: Function
title: send_frame
resource: oxide-hal/src/nxp_s32k.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/nxp_s32k/send_frame
language: rust
---

# send_frame

## Signature

```rust
impl NxpS32kCanBus { fn send_frame(&mut self, id: u32, data: &[u8]) -> Result<(), Self::Error> }
```

## Source
Lines 139–146 in `oxide-hal/src/nxp_s32k.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [nxp_s32k](/oxide-hal/src/nxp_s32k.md) |
