---
okf_version: "0.2"
type: Function
title: get_blended_fuel
resource: redox/oxide-host/src/tuning/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-host"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:37Z"
concept_id: redox/oxide-host/src/tuning/mod/get_blended_fuel
language: rust
---

# get_blended_fuel

## Signature

```rust
impl FlexFuelBlender<'a> { pub fn get_blended_fuel(&self, rpm: f32, map: f32, ethanol_percent: f32) -> f32 }
```

## Type Parameters

- `'a`

## Visibility

- `pub`

## Source
Lines 105–110 in `redox/oxide-host/src/tuning/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [tuning](/redox/oxide-host/src/tuning/mod.md) |
