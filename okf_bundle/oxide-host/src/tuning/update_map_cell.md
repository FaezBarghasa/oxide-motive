---
okf_version: "0.2"
type: Function
title: update_map_cell
resource: oxide-host/src/tuning.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-host"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:39Z"
concept_id: oxide-host/src/tuning/update_map_cell
language: rust
---

# update_map_cell

## Signature

```rust
impl TuningManager { pub fn update_map_cell(&mut self, table_id: u8, row: u8, col: u8, new_val: f32) -> Result<(), CommError> }
```

## Visibility

- `pub`

## Source
Lines 23–43 in `oxide-host/src/tuning.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [tuning](/oxide-host/src/tuning.md) |
