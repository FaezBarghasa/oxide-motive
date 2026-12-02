---
okf_version: "0.2"
type: Function
title: enable_interrupt
resource: oxide-hal/src/stm32g4.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/stm32g4/enable_interrupt
language: rust
---

# enable_interrupt

## Signature

```rust
impl Stm32g4EngineTimer<TIM> { fn enable_interrupt(&mut self) -> Result<(), Self::Error> }
```

## Type Parameters

- `TIM`

## Source
Lines 103–106 in `oxide-hal/src/stm32g4.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [stm32g4](/oxide-hal/src/stm32g4.md) |
