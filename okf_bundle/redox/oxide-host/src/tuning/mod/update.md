---
okf_version: "0.2"
type: Function
title: update
resource: redox/oxide-host/src/tuning/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-host"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:37Z"
concept_id: redox/oxide-host/src/tuning/mod/update
language: rust
---

# update

## Signature

```rust
impl AutoVeLearner<'a> { pub fn update(
        &mut self,
        target_lambda: f32,
        actual_lambda: f32,
        rpm: f32,
        map: f32,
        rpm_stable: bool,
        tps_stable: bool,
        coolant_temp_ok: bool,
    ) }
```

## Type Parameters

- `'a`

## Visibility

- `pub`

## Source
Lines 19–41 in `redox/oxide-host/src/tuning/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [tuning](/redox/oxide-host/src/tuning/mod.md) |
