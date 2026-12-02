---
okf_version: "0.2"
type: Function
title: send_frame
resource: oxide-hal/src/stm32g4.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/stm32g4/send_frame
language: rust
---

# send_frame

## Signature

```rust
impl Stm32g4CanBus { fn send_frame(&mut self, _id: u32, data: &[u8]) -> Result<(), Self::Error> }
```

## Source
Lines 157–164 in `oxide-hal/src/stm32g4.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [stm32g4](/oxide-hal/src/stm32g4.md) |
