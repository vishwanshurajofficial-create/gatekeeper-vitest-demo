# gatekeeper-vitest-demo

**This repository is a controlled regression demonstration for [GATEKEEPER](https://github.com/vishwanshurajofficial-create/GATEKEEPER).**

It is not a real project and it is not maintained. It exists so GATEKEEPER's GitHub incident
pipeline can be exercised against a genuine failed pull-request workflow run rather than a fixture.

## What it contains

A small deterministic Vitest suite for `totalCents`, which sums line items and applies a
percentage discount. The code is copied verbatim from GATEKEEPER's `fixtures/vitest-basic`, the
fixture its Docker/Vitest execution profile is built around.

## The intentional defect

The branch `demo/intentional-discount-regression` changes `totalCents` so the discount is
subtracted as a flat cent amount instead of a percentage. One test fails as a result. That failure
is deliberate, and the pull request says so in its description.

Nothing on `main` is broken. `main` passes.

## Why the PR stays open

The open pull request is the evidence: it holds a real failed GitHub Actions run, with real base
and head SHAs and real failure logs, for GATEKEEPER to acquire and replay in hardened containers.

No secrets, no credentials, no third-party services. The workflow uses `contents: read` only.
