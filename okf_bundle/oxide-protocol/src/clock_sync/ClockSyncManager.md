---
okf_version: "0.2"
type: Class
title: ClockSyncManager
description: "! PTP-like Clock Synchronization with Kalman Filter"
resource: oxide-protocol/src/clock_sync.rs
tags:
  - "lang:rust"
  - "type:Class"
  - "module:oxide-protocol"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: oxide-protocol/src/clock_sync/ClockSyncManager
language: rust
---

# ClockSyncManager

! PTP-like Clock Synchronization with Kalman Filter

## Signature

```rust
pub struct ClockSyncManager
```

## Visibility

- `pub`

## Docstring

! PTP-like Clock Synchronization with Kalman Filter
![no_std]

## Methods

- `offset_ns`
- `skew_ppm`
- `kalman_p`
- `kalman_q`
- `kalman_r`

## Source
Lines 4–11 in `oxide-protocol/src/clock_sync.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [clock_sync](/oxide-protocol/src/clock_sync.md) |
