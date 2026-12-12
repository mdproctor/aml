<!-- GENERATED FILE — do not edit directly.
     Edit claude-md.yaml in this repo + platform.yaml in parent,
     then run: python3 ../parent/docs/claude-md/generate.py
     Source: docs/claude-md/template.md + platform.yaml + claude-md.yaml -->

# CLAUDE.md

**Name:** casehub-aml

## CaseHub Platform Context

**This repo:** Anti-Money Laundering investigation, SAR filing, FinCEN/FATF compliance

**CaseHub** is a 31-repo Quarkus/Java platform for accountable multi-agent AI systems.
Four tiers:
- **Foundation:** platform, ledger, work, qhorus, eidos, neocortex, connectors, worker, ras, desiredstate, iot, pages, mosaic
- **Orchestration:** engine
- **Integration:** agency, claudony, workers, openclaw, ops, chat-app, casehub-langchain4j
- **Applications:** aml, clinical, devtown, life, drafthouse, quarkmind, soc, fsitrading, scaffold

This repo sits in the **applications** tier.

**Pre-release discipline:**
- Best design is paramount — APIs can change across repos. No backward compatibility constraints.
- Right work in the right repo. Check platform docs first: does this already exist? Is this the right owner?
- Check decisions against the platform for coherence. Don't reinvent what another repo provides.

**Documentation — read via parent, write locally:**

Read all docs — including this repo's — through parent:
- `../parent/docs/INDEX.md` — start here, links to every repo and topic
- `../parent/docs/brief/PLATFORM-BRIEF.md` — full capability catalog
- `../parent/docs/repos/<name>/` — any repo's guides via submodule
- GitHub fallback: `https://raw.githubusercontent.com/casehubio/parent/main/docs/`

Parent aggregates all 31 repos as submodules under `docs/repos/<name>/`.
That includes this repo — don't follow links back into your own repo
through parent; you're already here.

Parent is READ-ONLY. Never commit or write to parent.

Write guide updates to this repo's local copies:
- `docs/guides/consumer-guide.md`
- `docs/guides/contributor-guide.md`

CI syncs local guides into parent's copies automatically.

---

## Project Type

**Type:** java
**Stack:** Java 21 (on Java 26 JVM), Quarkus 3.39.3

---

## Work Tracking

**Issue tracking:** enabled
**Repository:** casehubio/aml

All commits reference an issue — `Refs #N` or `Closes #N`. Before implementation,
check for an active issue. If none, run issue-workflow Phase 1 first.

---

## Routing

| Artifact | Destination | Notes |
|----------|-------------|-------|
| adr | project | `docs/adr/` — promoted at epic close |
| specs | project | `docs/specs/` — promoted at epic close |
| blog | project | `docs/blog/` — promoted at work end |
| plans | workspace | stay permanently |
| design journal | workspace | JOURNAL.md stays permanently |
| snapshots | workspace | stay permanently |
| handover | workspace |  |

---

## Documentation Index

| Topic | Document | Section |
|-------|----------|---------|
| Architecture & layer design | `ARC42STORIES.MD` | §4 Solution Strategy, §9.4 Layer Entries |
| Module structure | `docs/guides/contributor-guide.md` | §Internal Architecture |
| Foundation layers | `docs/guides/contributor-guide.md` | §Foundation Layers |
| Investigation case plan | `docs/guides/contributor-guide.md` | §Investigation CasePlanModel |
| Worker architecture | `docs/guides/contributor-guide.md` | §Worker Architecture |
| Trust routing config | `docs/guides/contributor-guide.md` | §Trust Routing Configuration |
| Flyway migration layout | `docs/guides/contributor-guide.md` | §Flyway Migration Layout |
| Oversight gate architecture | `docs/guides/contributor-guide.md` | §Oversight Gate Architecture |
| CBR integration | `docs/guides/contributor-guide.md` | §CBR Integration |
| Test conventions | `docs/guides/contributor-guide.md` | §Build and Test |
| Domain model & capability tags | `docs/guides/consumer-guide.md` | §What It Owns |
| REST APIs | `docs/guides/consumer-guide.md` | §REST APIs |
| Anti-patterns | `docs/guides/contributor-guide.md` | §Anti-patterns |
| Web UI views & panels | `docs/guides/consumer-guide.md` | §Web UI |
| Key services | `docs/guides/consumer-guide.md` | §Key Services |
| Dependencies | `docs/guides/consumer-guide.md` | §Dependencies |
| AML use case rationale | `../parent/docs/use-case-analysis.md` | §8.2 |

---

## Build & Test

```bash
mvn install -DskipTests -q              # install all modules
mvn verify                               # full test suite
mvn verify -pl app -am                   # app module only
```

**GitHub Packages:** `server-id: github` at `https://maven.pkg.github.com/casehubio/*`

**Use `mvn` not `./mvnw`** — wrapper not configured.

**Multi-module scoping:** `-pl <module> -am`. With `-Dtest=ClassName`, add `-Dsurefire.failIfNoSpecifiedTests=false`.

**Versions:** Quarkus `3.39.3`, casehub `0.4-SNAPSHOT`. Bump together across all repos.

---

## Application Layer Rule

This is an application, not a framework. If the capability requires knowledge of
financial crime, AML regulation, or SAR filing, it belongs here. If it is purely
about cases, commitments, trust, or audit records, it belongs in the foundation.


---

## Critical Gotchas

These cause silent failures — read before making changes in the relevant area.

- **Single PU architecture (aml#10).** All entities on the default PU. Named datasources are aliases for Flyway V-number isolation only. Do NOT create a named PU.
- **Extend `JpaLedgerEntry`, not `LedgerEntry`.** `LedgerEntry` is `@MappedSuperclass` — extending it directly duplicates columns into silent bad INSERTs.
- **Flyway V3000+ range.** AML engine-ledger uses V3000+ to avoid qhorus collisions.
- **`casehub.ledger.hash-chain.enabled=false` in tests.** H2 lacks row-level locking for Merkle chains.
- **Drain investigations to completion in tests.** Poll status to `COMPLETED` before test returns — pending Quartz jobs contaminate subsequent tests.
- **`CbrCaseRetainObserver` excluded in both main and test properties.** AML uses domain-specific retain with `CaseProfile` feature extraction.
- **`LeastLoadedAgentStrategy` excluded in both main and test properties.** AML uses composable strategy for trust-weighted routing.
- **Gate approval before attestation wait.** Workers returning `PlannedAction` block at gate — call `awaitAndApproveGate()` BEFORE waiting for attestations, or deadlock.

---

## IntelliJ MCP Tools

Two servers available: `mcp__intellij__*` and `mcp__intellij-index__*`. Prefer IntelliJ over Bash for all code navigation. Check availability at session start.


---

## Writing Style Guide

Blog and diary entries: load `~/claude-workspace/writing-styles/blog-technical.md` before drafting.
