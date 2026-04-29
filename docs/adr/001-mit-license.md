# ADR-001: MIT License Selection

## Status

Accepted

## Date

2025-01-01

## Context

BOS is an educational and community-driven project created by the Bugema Open
Source Community. The project needs a license that:

- Allows free use, modification, and distribution
- Is simple enough for student contributors to understand
- Does not impose copyleft obligations that might discourage adoption by
  institutions or companies
- Is widely recognized and compatible with most other open-source licenses

## Decision

We chose the **MIT License** for BOS and its sub-projects.

The MIT License is one of the most permissive open-source licenses. It imposes
minimal restrictions — users must include the copyright notice and license text
in copies — but otherwise allows commercial use, modification, distribution,
and private use without restriction.

## Consequences

**Positive:**
- Low barrier to adoption — anyone can use BOS without legal concerns
- Compatible with virtually all other open-source licenses
- Simple text that student contributors can read and understand
- Widely used in the JavaScript, Python, and Java ecosystems the project
  depends on

**Trade-offs:**
- No copyleft protection — third parties can create proprietary forks
- No patent grant (unlike Apache 2.0)
- Contributors' modifications can be closed-sourced by downstream users

These trade-offs are acceptable for an educational project focused on community
learning and collaboration.
