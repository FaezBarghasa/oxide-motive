---
okf_version: "0.2"
type: Function
title: read_channel
resource: oxide-hal/src/stm32g4.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/stm32g4/read_channel
language: rust
---

# read_channel

## Signature

```rust
impl Stm32g4Adc<ADC, P, C> { fn read_channel(&mut self, _channel_num: u8) -> Result<u16, Self::Error> }
```

## Type Parameters

- `ADC`
- `P`
- `C`

## Source
Lines 49–53 in `oxide-hal/src/stm32g4.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [stm32g4](/oxide-hal/src/stm32g4.md) |
