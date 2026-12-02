---
okf_version: "0.2"
type: Function
title: erase_sector
resource: redox/oxide-firmware/src/storage/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/storage/mod/erase_sector
language: rust
---

# erase_sector

## Signature

```rust
impl MockFlash { fn erase_sector(&mut self, addr: u32) -> Result<(), Self::Error> }
```

## Source
Lines 124–129 in `redox/oxide-firmware/src/storage/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [storage](/redox/oxide-firmware/src/storage/mod.md) |
