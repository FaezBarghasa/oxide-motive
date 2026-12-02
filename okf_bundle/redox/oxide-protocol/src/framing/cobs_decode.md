---
okf_version: "0.2"
type: Function
title: cobs_decode
resource: redox/oxide-protocol/src/framing.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:redox"
  - "domain:oxide-protocol"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:35Z"
concept_id: redox/oxide-protocol/src/framing/cobs_decode
language: rust
---

# cobs_decode

## Signature

```rust
pub fn cobs_decode(input: &[u8], output: &mut [u8]) -> Result<usize, FramingError>
```

## Visibility

- `pub`

## Source
Lines 40–76 in `redox/oxide-protocol/src/framing.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [framing](/redox/oxide-protocol/src/framing.md) |
| called_by | [test_cobs_mutation](/redox/oxide-protocol/src/lib/test_cobs_mutation.md) |
| called_by | [test_telemetry_roundtrip](/redox/oxide-protocol/src/lib/test_telemetry_roundtrip.md) |
