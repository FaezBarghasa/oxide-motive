---
okf_version: "0.2"
type: Class
title: VehicleTelemetry
description: "[derive(Serialize, Deserialize, Debug, Clone, PartialEq, OxideSlint)]"
resource: oxide-core/src/lib.rs
tags:
  - "lang:rust"
  - "type:Class"
  - "module:oxide-core"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:35Z"
concept_id: oxide-core/src/lib/VehicleTelemetry
language: rust
---

# VehicleTelemetry

[derive(Serialize, Deserialize, Debug, Clone, PartialEq, OxideSlint)]

## Signature

```rust
pub struct VehicleTelemetry
```

## Decorators

- `derive(Serialize, Deserialize, Debug, Clone, PartialEq, OxideSlint)`
- `cfg_attr(feature = "defmt", derive(defmt::Format))`

## Visibility

- `pub`

## Docstring

[derive(Serialize, Deserialize, Debug, Clone, PartialEq, OxideSlint)]
[cfg_attr(feature = "defmt", derive(defmt::Format))]

## Methods

- `speed`
- `rpm`
- `soc`
- `temp`

## Source
Lines 12–17 in `oxide-core/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/oxide-core/src/lib.md) |
