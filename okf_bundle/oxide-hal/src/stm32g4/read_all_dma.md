---
okf_version: "0.2"
type: Function
title: read_all_dma
resource: oxide-hal/src/stm32g4.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/stm32g4/read_all_dma
language: rust
---

# read_all_dma

## Signature

```rust
impl Stm32g4Adc<ADC, P, C> { fn read_all_dma(&mut self, buffer: &mut [u16]) -> Result<(), Self::Error> }
```

## Type Parameters

- `ADC`
- `P`
- `C`

## Source
Lines 55–61 in `oxide-hal/src/stm32g4.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [stm32g4](/oxide-hal/src/stm32g4.md) |
