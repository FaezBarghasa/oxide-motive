---
okf_version: "0.2"
type: Function
title: read
resource: oxide-firmware/src/storage/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/storage/mod/read
language: rust
---

# read

## Signature

```rust
impl MockFlash { fn read(&mut self, address: u32, buffer: &mut [u8]) -> Result<(), ()> }
```

## Source
Lines 71–78 in `oxide-firmware/src/storage/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [storage](/oxide-firmware/src/storage/mod.md) |
