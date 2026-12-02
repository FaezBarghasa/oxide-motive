---
okf_version: "0.2"
type: Function
title: write_page
resource: redox/oxide-firmware/src/storage/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/storage/mod/write_page
language: rust
---

# write_page

## Signature

```rust
impl MockFlash { fn write_page(&mut self, addr: u32, data: &[u8]) -> Result<(), Self::Error> }
```

## Source
Lines 119–122 in `redox/oxide-firmware/src/storage/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [storage](/redox/oxide-firmware/src/storage/mod.md) |
