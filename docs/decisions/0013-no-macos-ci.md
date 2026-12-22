# 0013 — CI runs on Linux only

Status: accepted · Date: 2026-12-22

## Context

[`../design.md`](../design.md) specifies macOS jobs for hooks, clang-tidy, build and tests on
every pull request. In practice GitHub regularly had no free `macos-15` runner and cancelled the
jobs after fifteen minutes: nine of the fifteen failed nightly runs before this decision, seven of
them for no other reason. Because the jobs were required checks, the same shortage blocked pull
requests that had nothing wrong with them. Homebrew has also stopped publishing Intel bottles, and
GitHub is retiring its Intel runners in 2027.

## Decision

The `ci.yml` and `extended.yml` workflows run on Linux only, and no macOS job is a required check.

`release.yml` still builds, smoke-tests and publishes the macOS disk images. The macOS presets,
triplets and `scripts/setup-macos.sh` stay, for that job and for developers on a Mac.

## Consequences

- A change that breaks macOS is not caught until a release is built or somebody builds on a Mac.
  Run the suites on a Mac before tagging.
- The Cocoa GUI suite and the macOS Trash no longer run anywhere automatically.
- A release can still wait on, or fail for want of, a macOS runner.
