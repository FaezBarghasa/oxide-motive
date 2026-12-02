---
okf_version: "0.2"
type: Function
title: write
resource: oxide-firmware/src/storage/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/storage/mod/write
language: rust
---

# write

## Signature

```rust
impl MockFlash { fn write(&mut self, address: u32, buffer: &[u8]) -> Result<(), ()> }
```

## Source
Lines 80–87 in `oxide-firmware/src/storage/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [storage](/oxide-firmware/src/storage/mod.md) |
