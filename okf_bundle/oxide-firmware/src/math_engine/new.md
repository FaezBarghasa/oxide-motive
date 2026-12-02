---
okf_version: "0.2"
type: Function
title: new
resource: oxide-firmware/src/math_engine.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-firmware"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: oxide-firmware/src/math_engine/new
language: rust
---

# new

## Signature

```rust
impl MathEngine { pub fn new(
        ve_table: Table3D<16, 16>,
        spark_table: Table3D<16, 16>,
        injector_config: InjectorConfig,
        ignition_config: IgnitionConfig,
    ) -> Self }
```

## Visibility

- `pub`

## Source
Lines 20–32 in `oxide-firmware/src/math_engine.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [math_engine](/oxide-firmware/src/math_engine.md) |
