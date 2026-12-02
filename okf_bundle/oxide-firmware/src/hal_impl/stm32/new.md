---
okf_version: "0.2"
type: Function
title: new
resource: oxide-firmware/src/hal_impl/stm32.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/hal_impl/stm32/new
language: rust
---

# new

## Signature

```rust
impl Stm32EngineTimer { pub fn new(tim: pac::TIM2, rcc: &mut stm32h7xx_hal::rcc::CoreClocks) -> Self }
```

## Visibility

- `pub`

## Source
Lines 15–19 in `oxide-firmware/src/hal_impl/stm32.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [stm32](/oxide-firmware/src/hal_impl/stm32.md) |
