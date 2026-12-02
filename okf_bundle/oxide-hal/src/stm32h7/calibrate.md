---
okf_version: "0.2"
type: Function
title: calibrate
resource: oxide-hal/src/stm32h7.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/stm32h7/calibrate
language: rust
---

# calibrate

## Signature

```rust
impl HalAdc<ADC3, adc::Enabled> { fn calibrate(&mut self) -> Result<(), Self::Error> }
```

## Type Parameters

- `PIN`

## Source
Lines 79–83 in `oxide-hal/src/stm32h7.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [stm32h7](/oxide-hal/src/stm32h7.md) |
