---
name: One Server Jar Path
description: Release no longer looks in platforms/engine, because no plugin keeps that module.
tags:
  - agents/history
date: 2026-12-24
---

# One Server Jar Path

- The `jars` input of `release.yml` defaults to `build/libs/*-{version}.jar`. The lookup in `platforms/engine/build/libs` from [[2026-12-24-server-jar-path]] is gone: MCLibs drops the module too.
- Release cannot run again for a tag that still has `platforms/engine`. Those tags have their releases.
