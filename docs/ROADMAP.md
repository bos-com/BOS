# BOS Project Roadmap

This document outlines the development phases for BOS (Bugema Operating System),
a free, open-source, self-hostable internet OS.

## Vision

BOS aims to provide a unified, browser-based operating system experience that
individuals and organizations can host on their own infrastructure. It connects
the broader Bugema Open Source Community (BOSC) ecosystem — including
GreenCode, OpenCare-Core, and LifeLine-ICT — under a single platform.

---

## Phase 1: Documentation & Governance Foundations *(Current)*

**Goal:** Establish the contributor experience and project governance so the
community can grow sustainably.

| Milestone                          | Status       |
|------------------------------------|--------------|
| Expand README with project overview | 🔄 In Progress |
| Add CONTRIBUTING.md               | 🔄 In Progress |
| Define Code of Conduct             | ⬜ Planned   |
| Create issue and PR templates      | ⬜ Planned   |
| Document architecture decisions    | 🔄 In Progress |
| Choose and document license         | ✅ Done (MIT) |

---

## Phase 2: Core OS Abstractions & API Design

**Goal:** Define the application model, file system abstraction, and user
management APIs that form the kernel of BOS.

| Milestone                                      | Status     |
|------------------------------------------------|------------|
| Design user authentication and session model   | ⬜ Planned |
| Define virtual file system API                 | ⬜ Planned |
| Create application manifest specification      | ⬜ Planned |
| Build REST API for app lifecycle management    | ⬜ Planned |
| Implement basic permission and role system     | ⬜ Planned |

---

## Phase 3: Application Ecosystem Integration

**Goal:** Integrate BOSC projects as first-class BOS applications and enable
third-party app development.

| Milestone                                      | Status     |
|------------------------------------------------|------------|
| Package GreenCode as a BOS application         | ⬜ Planned |
| Package OpenCare-Core as a BOS application     | ⬜ Planned |
| Package LifeLine-ICT as a BOS application      | ⬜ Planned |
| Create app developer SDK and documentation     | ⬜ Planned |
| Build app marketplace / registry               | ⬜ Planned |

---

## Phase 4: Self-Hosting & Deployment Tooling

**Goal:** Make BOS easy to deploy on personal servers, cloud VMs, or
institutional infrastructure.

| Milestone                                      | Status     |
|------------------------------------------------|------------|
| Docker Compose single-command deployment       | ⬜ Planned |
| Automated backup and restore tooling           | ⬜ Planned |
| HTTPS and reverse proxy configuration guide    | ⬜ Planned |
| Resource monitoring and health dashboards      | ⬜ Planned |
| Multi-tenant support                           | ⬜ Planned |

---

## How to Contribute

Pick a milestone from the current phase and open an issue describing your
proposed approach. See [CONTRIBUTING.md](../CONTRIBUTING.md) for workflow
details.

Significant design changes should be captured as Architecture Decision Records
in `docs/adr/`.
