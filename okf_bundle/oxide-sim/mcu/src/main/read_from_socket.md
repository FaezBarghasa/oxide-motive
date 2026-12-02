---
okf_version: "0.2"
type: Function
title: read_from_socket
resource: oxide-sim/mcu/src/main.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-sim"
  - "domain:mcu"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:35Z"
concept_id: oxide-sim/mcu/src/main/read_from_socket
language: rust
---

# read_from_socket

## Signature

```rust
fn read_from_socket(socket: &mut TcpStream) -> Result<Option<HostToMcu>>
```

## Source
Lines 68–76 in `oxide-sim/mcu/src/main.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [src](/oxide-sim/mcu/src/main.md) |
