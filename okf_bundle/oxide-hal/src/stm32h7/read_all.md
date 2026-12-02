---
okf_version: "0.2"
type: Function
title: read_all
resource: oxide-hal/src/stm32h7.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/stm32h7/read_all
language: rust
---

# read_all

## Signature

```rust
impl HalAdc<ADC3, adc::Enabled> { fn read_all(&mut self) -> Result<[u16; 16], Self::Error> }
```

## Type Parameters

- `PIN`

## Source
Lines 68–77 in `oxide-hal/src/stm32h7.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [stm32h7](/oxide-hal/src/stm32h7.md) |
