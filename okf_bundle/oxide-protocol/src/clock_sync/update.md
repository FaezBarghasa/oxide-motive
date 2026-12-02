---
okf_version: "0.2"
type: Function
title: update
description: Updates the clock offset using a 4-way PTP handshake.
resource: oxide-protocol/src/clock_sync.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-protocol"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: oxide-protocol/src/clock_sync/update
language: rust
---

# update

Updates the clock offset using a 4-way PTP handshake.

## Signature

```rust
impl ClockSyncManager { pub fn update(&mut self, t1: f64, t2: f64, t3: f64, t4: f64) }
```

## Visibility

- `pub`

## Docstring

Updates the clock offset using a 4-way PTP handshake.
t1: Host send time
t2: MCU receive time
t3: MCU send time
t4: Host receive time

## Source
Lines 29–46 in `oxide-protocol/src/clock_sync.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [clock_sync](/oxide-protocol/src/clock_sync.md) |
