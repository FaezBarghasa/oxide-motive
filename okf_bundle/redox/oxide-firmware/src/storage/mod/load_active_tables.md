---
okf_version: "0.2"
type: Function
title: load_active_tables
resource: redox/oxide-firmware/src/storage/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-firmware"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:36Z"
concept_id: redox/oxide-firmware/src/storage/mod/load_active_tables
language: rust
---

# load_active_tables

## Signature

```rust
impl TableManager<F> { pub fn load_active_tables(&mut self, dest: &mut [f32]) -> Result<(), StorageError> }
```

## Type Parameters

- `F: ExternalFlash`

## Visibility

- `pub`

## Source
Lines 32–42 in `redox/oxide-firmware/src/storage/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [storage](/redox/oxide-firmware/src/storage/mod.md) |
