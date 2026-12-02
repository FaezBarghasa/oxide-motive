---
okf_version: "0.2"
type: Function
title: load_active_tables
resource: oxide-firmware/src/storage/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-firmware/src/storage/mod/load_active_tables
language: rust
---

# load_active_tables

## Signature

```rust
impl TableManager<'a, F> { pub fn load_active_tables(&mut self) -> (Table3D<f32, 16, 16>, Table3D<f32, 16, 16>) }
```

## Type Parameters

- `'a`
- `F: ExternalFlash`

## Visibility

- `pub`

## Source
Lines 24–35 in `oxide-firmware/src/storage/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [storage](/oxide-firmware/src/storage/mod.md) |
