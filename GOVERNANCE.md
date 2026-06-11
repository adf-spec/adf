# Governance

> Status: bootstrap phase.

## Current

The spec is editor-maintained while in draft. Editor: Kurt Overmier ([@kurtovermier](https://github.com/kurtovermier)). Changes happen by pull request; anything that alters normative behavior requires a conformance fixture in the same PR.

## Intent

This repository exists to keep the ADF specification vendor-neutral and separable from any single implementation or company:

- The spec, fixtures, and any `@adf-spec` npm packages stay implementation-agnostic. Implementation code belongs in implementation repos.
- If the AGENTS.md / Agentic AI Foundation community adopts a progressive-disclosure mechanism, this spec will align with it rather than fork the ecosystem — including donating this work to a neutral foundation home if that serves adoption.
- Breaking spec changes require a version bump and a migration note; conformance fixtures are versioned with the spec.

## Decision process (draft phase)

1. Open an issue describing the change and which spec section it touches.
2. Discussion happens in the issue; the editor merges when there's rough consensus and fixtures exist.
3. Disagreements with the editor's call get a labeled `appeal` issue and a written rationale either way.
