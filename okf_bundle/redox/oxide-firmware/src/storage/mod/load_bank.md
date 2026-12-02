---
okf_version: "0.2"
type: Function
title: load_bank
resource: redox/oxide-firmware/src/storage/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/storage/mod/load_bank
language: rust
---

# load_bank

## Signature

```rust
impl TableManager<F> { fn load_bank(&mut self, offset: u32, dest: &mut [f32]) -> Result<(), StorageError> }
```

## Type Parameters

- `F: ExternalFlash`

## Source
Lines 44–75 in `redox/oxide-firmware/src/storage/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [storage](/redox/oxide-firmware/src/storage/mod.md) |
