---
okf_version: "0.2"
type: Function
title: get_telemetry
resource: oxide-cloud/src/main.rs
tags:
  - "lang:rust"
  - "type:Function"
  - "module:oxide-cloud"
  - "domain:src"
  - "git:branch:master"
  - "git:repo:oxide-motive"
timestamp: "2026-07-25T15:09:40Z"
concept_id: oxide-cloud/src/main/get_telemetry
language: rust
---

# get_telemetry

## Signature

```rust
fn get_telemetry(
    data: web::Data<Mutex<AppState>>,
    path: web::Path<String>,
    query: web::Query<TimeRange>,
) -> impl Responder
```

## Source
Lines 35–52 in `oxide-cloud/src/main.rs`

## Relationships

| Type | Target |
|------|--------|
| related | [src](/oxide-cloud/src/main.md) |
