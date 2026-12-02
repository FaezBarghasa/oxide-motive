---
okf_version: "0.2"
type: Function
title: calculate_offset
resource: redox/oxide-protocol/src/clock_sync.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-protocol"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:35Z"
concept_id: redox/oxide-protocol/src/clock_sync/calculate_offset
language: rust
---

# calculate_offset

## Signature

```rust
impl ClockSyncManager { pub fn calculate_offset(&mut self, t1: u64, t2: u64, t3: u64, t4: u64) -> f32 }
```

## Visibility

- `pub`

## Source
Lines 14–20 in `redox/oxide-protocol/src/clock_sync.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [clock_sync](/redox/oxide-protocol/src/clock_sync.md) |
