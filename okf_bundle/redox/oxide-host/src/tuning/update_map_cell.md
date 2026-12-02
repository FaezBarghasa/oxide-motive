---
okf_version: "0.2"
type: Function
title: update_map_cell
resource: redox/oxide-host/src/tuning.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-host"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:37Z"
concept_id: redox/oxide-host/src/tuning/update_map_cell
language: rust
---

# update_map_cell

## Signature

```rust
impl TuningManager<T> { pub fn update_map_cell(
        &mut self,
        table_id: u8,
        x: u8,
        y: u8,
        value: f32,
    ) -> Result<(), CommError> }
```

## Type Parameters

- `T: Transport`

## Visibility

- `pub`

## Source
Lines 24–50 in `redox/oxide-host/src/tuning.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [tuning](/redox/oxide-host/src/tuning.md) |
