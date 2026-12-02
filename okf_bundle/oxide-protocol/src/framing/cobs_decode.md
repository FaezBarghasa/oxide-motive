---
okf_version: "0.2"
type: Function
title: cobs_decode
description: Decodes a COBS frame.
resource: oxide-protocol/src/framing.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-protocol"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: oxide-protocol/src/framing/cobs_decode
language: rust
---

# cobs_decode

Decodes a COBS frame.

## Signature

```rust
pub fn cobs_decode(input: &[u8], output: &mut [u8]) -> Result<usize, FramingError>
```

## Visibility

- `pub`

## Docstring

Decodes a COBS frame.
Output buffer must be at least `input.len()` bytes.

## Source
Lines 51–87 in `oxide-protocol/src/framing.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [framing](/oxide-protocol/src/framing.md) |
