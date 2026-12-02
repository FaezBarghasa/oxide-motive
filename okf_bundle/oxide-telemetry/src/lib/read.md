---
okf_version: "0.2"
type: Function
title: read
resource: oxide-telemetry/src/lib.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-telemetry"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:38Z"
concept_id: oxide-telemetry/src/lib/read
language: rust
---

# read

## Signature

```rust
impl MockReader { fn read(&mut self, buf: &mut [u8]) -> Result<usize, embedded_io_async::ReadExactError<()>> }
```

## Source
Lines 78–83 in `oxide-telemetry/src/lib.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [lib](/oxide-telemetry/src/lib.md) |
