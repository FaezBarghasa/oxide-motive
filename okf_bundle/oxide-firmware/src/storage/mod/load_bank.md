---
okf_version: "0.2"
type: Function
title: load_bank
resource: oxide-firmware/src/storage/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/storage/mod/load_bank
language: rust
---

# load_bank

## Signature

```rust
impl TableManager<'a, F> { fn load_bank(&mut self, bank: u32) -> Result<(Table3D<f32, 16, 16>, Table3D<f32, 16, 16>), ()> }
```

## Type Parameters

- `'a`
- `F: ExternalFlash`

## Source
Lines 37–56 in `oxide-firmware/src/storage/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [storage](/oxide-firmware/src/storage/mod.md) |
