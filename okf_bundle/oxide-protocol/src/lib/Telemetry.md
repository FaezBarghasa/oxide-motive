---
okf_version: "0.2"
type: Class
title: Telemetry
description: Telemetry data from the MCU.
resource: oxide-protocol/src/lib.rs
tags:
  - "lang:rust"
  - "type:Class"
  - "module:oxide-protocol"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: oxide-protocol/src/lib/Telemetry
language: rust
---

# Telemetry

Telemetry data from the MCU.

## Signature

```rust
pub struct Telemetry
```

## Decorators

- `derive(Serialize, Deserialize, Debug, PartialEq)`

## Visibility

- `pub`

## Docstring

Telemetry data from the MCU.
[derive(Serialize, Deserialize, Debug, PartialEq)]

## Methods

- `rpm`
- `throttle`
- `temperature`

## Source
Lines 40–47 in `oxide-protocol/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/oxide-protocol/src/lib.md) |
