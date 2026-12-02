---
okf_version: "0.2"
type: Function
title: send_at_command
resource: redox/oxide-host/src/connectivity/lte/mod.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-host"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:37Z"
concept_id: redox/oxide-host/src/connectivity/lte/mod/send_at_command
language: rust
---

# send_at_command

## Signature

```rust
impl LteModem<T> { pub fn send_at_command(&mut self, cmd: &str) -> Result<String, atcommands::Error> }
```

## Type Parameters

- `T: io::Read + io.Write`

## Visibility

- `pub`

## Source
Lines 14–19 in `redox/oxide-host/src/connectivity/lte/mod.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lte](/redox/oxide-host/src/connectivity/lte/mod.md) |
