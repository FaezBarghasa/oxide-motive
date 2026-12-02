---
okf_version: "0.2"
type: Function
title: corrected_time_ns
description: Converts a local MCU timestamp to the globally synchronized Host time.
resource: oxide-protocol/src/clock_sync.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-protocol"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: oxide-protocol/src/clock_sync/corrected_time_ns
language: rust
---

# corrected_time_ns

Converts a local MCU timestamp to the globally synchronized Host time.

## Signature

```rust
impl ClockSyncManager { pub fn corrected_time_ns(&self, local_time_ns: f64) -> f64 }
```

## Visibility

- `pub`

## Docstring

Converts a local MCU timestamp to the globally synchronized Host time.

## Source
Lines 49–51 in `oxide-protocol/src/clock_sync.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [clock_sync](/oxide-protocol/src/clock_sync.md) |
