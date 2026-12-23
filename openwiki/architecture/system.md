---
type: architecture
title: "Components and data flow"
description: "Components and data flow with maintained source references and explicit evidence limits."
tags: [local, documentation]
verified:
  - by: openwiki/0.7.2
    at: 2026-10-19T15:42:15.743Z
sources:
  - id: openwiki-source-115b2dad781e2a2c5b5a980d
    resource: repo://docs/architecture.md
generated: { by: "codex", at: "2026-10-18T12:12:56.392Z" }
---

# Components and data flow

Standalone mode reads an explicitly selected folder through its filesystem provider. Connected Structure/Context/Hybrid presentation uses the Explorer Protocol boundary and server-authorized snapshots. OmniBrille owns navigation, bounded scene/list presentation and optional local voice input. The external host owns scanning, indexing and persistent intelligence; the client does not infer or persist connected identities.

```mermaid
flowchart LR
 F[Chosen standalone folder] --> P[Filesystem provider]
 X[Authorized Explorer Protocol host] --> C[Connected provider]
 P --> S[Navigation session]
 C --> S
 S --> G[Bounded spatial scene]
 S --> L[Synchronized accessible list]
```

## Authorities and decisions

Read the [maintained architecture](../../docs/architecture.md) for component contracts, design reasons and restrictions. This page routes to that source; it is not a second independently editable architecture. Documentation generation does not release or merge the working tree.

[Start here](../quickstart.md) · [Operations](../operations/use-and-verify.md)
