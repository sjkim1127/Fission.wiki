# Fission Wiki

This wiki is the operational and tutorial layer for the Fission repository.

If you are looking for canonical contracts (architecture, CLI reference, evaluation path, release notes), prefer the versioned repository docs:

- Repository root: `README.md`
- Architecture: `docs/architecture/ARCHITECTURE.md`
- CLI reference: `docs/CLI.md`
- External evaluation path: `docs/EVALUATION.md`
- Release notes: `docs/changelog/`

## Quick links

- Getting started:
  - [Installation prerequisites](Getting-Started/Installation-Prerequisites)
  - [First decompilation walkthrough](Getting-Started/First-Decompilation)
- User guides:
  - [CLI usage guide](User-Guides/CLI-Usage-Guide)
- Workflows:
  - [Function triage workflow](Reverse-Engineering-Workflows/Function-Triage)
- Quality / benchmarking:
  - [Automated checks](Benchmark-and-Quality-Playbooks/Automated-Checks)
- Help:
  - [Troubleshooting](Troubleshooting/Common-Issues)
  - [FAQ](FAQ/Frequently-Asked-Questions)
  - [Glossary](Glossary/Terminology)
- Contributors:
  - [Repository map](Contributor-Onboarding/Repository-Map)
- Release notes:
  - [Changelog links](Release-Notes-Index/Changelog-Links)

## What Fission is (today)

Fission is a Rust-native reverse-engineering and decompilation workspace built around:

- Sleigh-based instruction semantics
- Rust-owned p-code → NIR/HIR normalization
- Graph-based structuring (deterministic, evidence-driven)
- Pseudocode rendering with a CLI-first product surface

Current strongest external evaluation surface (as documented) is the CLI on Windows x64 binaries.

## Scope boundaries (wiki vs repo)

- Wiki pages should be short, task-oriented, and operational.
- Do not duplicate normative contracts in the wiki. Link to repository docs instead.
- If a wiki page describes a command, prefer matching the canonical reference in `docs/CLI.md`.
