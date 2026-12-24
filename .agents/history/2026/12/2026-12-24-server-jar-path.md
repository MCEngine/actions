---
name: Server Jar Path
description: Release takes the server jar from build/libs, and from platforms/engine for plugins that still have that module.
tags:
  - agents/history
date: 2026-12-24
---

# Server Jar Path

## Goal

Plugins delete `platforms/engine` with `io.github.mcengine.build-logic` 0.5.0, which puts the server jar in the root `build/libs/`.

## Changes

- The `jars` input of `release.yml` defaults to empty. Empty means `build/libs/*-{version}.jar`, or `platforms/engine/build/libs/*-{version}.jar` when the tag has a `platforms/engine` module, so MCLibs and older tags still release. A caller that sets `jars` sees no change.

## Not run

- The workflow itself, before the merge. The choice of the folder was run in a shell for both layouts.
