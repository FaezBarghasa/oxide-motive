---
okf_version: "0.2"
type: Function
title: test_telemetry_roundtrip
description: "[test]"
resource: redox/oxide-protocol/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-protocol"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:35Z"
concept_id: redox/oxide-protocol/src/lib/test_telemetry_roundtrip
language: rust
---

# test_telemetry_roundtrip

[test]

## Signature

```rust
fn test_telemetry_roundtrip()
```

## Decorators

- `test`

## Docstring

[test]

## Source
Lines 30–51 in `redox/oxide-protocol/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/redox/oxide-protocol/src/lib.md) |
| calls | [cobs_encode](/redox/oxide-protocol/src/framing/cobs_encode.md) |
| calls | [cobs_decode](/redox/oxide-protocol/src/framing/cobs_decode.md) |
