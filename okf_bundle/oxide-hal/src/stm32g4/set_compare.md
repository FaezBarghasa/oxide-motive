---
okf_version: "0.2"
type: Function
title: set_compare
resource: oxide-hal/src/stm32g4.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/stm32g4/set_compare
language: rust
---

# set_compare

## Signature

```rust
impl Stm32g4EngineTimer<TIM> { fn set_compare(&mut self, channel: u8, ticks: u32) -> Result<(), Self::Error> }
```

## Type Parameters

- `TIM`

## Source
Lines 88–97 in `oxide-hal/src/stm32g4.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [stm32g4](/oxide-hal/src/stm32g4.md) |
