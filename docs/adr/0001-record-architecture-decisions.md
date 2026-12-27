# 0001. Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-12-27

## Context

The reasons behind this repository's defaults were spread across long reference documents and changelog entries. A reader could see what the Terraform does, but had to read several thousand words to learn why a default was chosen and what it costs. Decisions that are hard to find are also easy to undo by accident.

## Decision

Keep one short record per architecturally significant decision in `docs/adr/`, numbered in order. Each record has the same sections: context, decision, alternatives, consequences and references.

A decision is significant when it changes a default with a security, cost or operational trade-off, or when it constrains how the repository is deployed or contributed to.

Accepted records are not edited to reflect a later change of mind. A new record supersedes the old one, and both stay in the repository.

## Alternatives

- **Keep the reasoning only in the reference documents.** They remain the place for detail, but they describe the current state and mix many decisions.
- **Rely on commit messages and pull requests.** They record what changed at a point in time and are hard to browse by topic.

## Consequences

- A reader can learn the main trade-offs in a few minutes.
- A change to a recorded default needs a new record, which adds a small cost to each such pull request.
- Records can drift from the code. The reference documents and the Terraform remain the source of truth for behavior.

## References

- [Index of records](README.md)
- Michael Nygard, "Documenting Architecture Decisions" (2011), the format this follows.
