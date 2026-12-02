---
okf_version: "0.2"
type: Function
title: receive_frame
resource: oxide-hal/src/stm32g4.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/stm32g4/receive_frame
language: rust
---

# receive_frame

## Signature

```rust
impl Stm32g4CanBus { fn receive_frame(&mut self, _buffer: &mut CanFrame) -> Result<(), Self::Error> }
```

## Source
Lines 166–170 in `oxide-hal/src/stm32g4.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [stm32g4](/oxide-hal/src/stm32g4.md) |
