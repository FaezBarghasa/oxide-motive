---
okf_version: "0.2"
type: Function
title: capture_falling_edge
resource: oxide-hal/src/stm32g4.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/stm32g4/capture_falling_edge
language: rust
---

# capture_falling_edge

## Signature

```rust
impl Stm32g4TriggerCapture<TIM, PIN> { fn capture_falling_edge(&mut self) -> Result<u32, Self::Error> }
```

## Type Parameters

- `TIM`
- `PIN`

## Source
Lines 137–141 in `oxide-hal/src/stm32g4.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [stm32g4](/oxide-hal/src/stm32g4.md) |
