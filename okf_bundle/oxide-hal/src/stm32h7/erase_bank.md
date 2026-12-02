---
okf_version: "0.2"
type: Function
title: erase_bank
resource: oxide-hal/src/stm32h7.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/stm32h7/erase_bank
language: rust
---

# erase_bank

## Signature

```rust
impl UnlockedFlash { fn erase_bank(&mut self, bank_num: u8) -> Result<(), Self::Error> }
```

## Source
Lines 111–127 in `oxide-hal/src/stm32h7.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [stm32h7](/oxide-hal/src/stm32h7.md) |
