---
okf_version: "0.2"
type: Function
title: program_page
resource: oxide-hal/src/stm32h7.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-hal"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:56Z"
concept_id: oxide-hal/src/stm32h7/program_page
language: rust
---

# program_page

## Signature

```rust
impl UnlockedFlash { fn program_page(&mut self, page_address: u32, data: &[u8]) -> Result<(), Self::Error> }
```

## Source
Lines 129–131 in `oxide-hal/src/stm32h7.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [stm32h7](/oxide-hal/src/stm32h7.md) |
