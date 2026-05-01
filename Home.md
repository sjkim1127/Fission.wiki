# Fission Wiki

Welcome to the **operational and tutorial** documentation for [Fission](https://github.com/sjkim1127/Fission): tasks, workflows, onboarding, and troubleshooting.

**Canonical contracts** (architecture, CLI flags, evaluation procedures, changelog) live in the main repository and are linked from each wiki page—do not treat the wiki alone as the source of behavioral truth.

For how repository docs and wiki relate, see **[Documentation Hub](DOCUMENTATION_HUB)**.

---

## Choose your path

| Audience | Start here |
|----------|----------------|
| **Analyst / operator** | [Installation prerequisites](Getting-Started/Installation-Prerequisites) → [First decompilation](Getting-Started/First-Decompilation) → [CLI usage guide](User-Guides/CLI-Usage-Guide) |
| **Contributor** | [Repository map](Contributor-Onboarding/Repository-Map) → [PR checklist](Contributor-Onboarding/PR-Checklist) → [`AGENTS.md`](https://github.com/sjkim1127/Fission/blob/main/AGENTS.md) in-repo |
| **Maintainer / CI** | [CI/CD overview](Contributor-Onboarding/CI-CD-Overview) → [`.github/CI_CD_GUIDE.md`](https://github.com/sjkim1127/Fission/blob/main/.github/CI_CD_GUIDE.md) in-repo |

---

## What Fission is

Fission is a Rust-native reverse-engineering and decompilation workspace built around:

- Sleigh-based instruction semantics and lifting  
- Rust-owned normalization from low-level IR toward **NIR** / **HIR**  
- Graph-based, deterministic structuring  
- Pseudocode rendering with a **CLI-first** product surface (`fission-cli`), plus an optional desktop UI (`fission-tauri`)

For supported formats and maturity, see the repository **[README](https://github.com/sjkim1127/Fission/blob/main/README.md)**.

---

## Wiki table of contents

### Getting started

- [Installation prerequisites](Getting-Started/Installation-Prerequisites)  
- [First decompilation walkthrough](Getting-Started/First-Decompilation)  
- [Common CLI patterns](Getting-Started/Common-CLI-Patterns)

### User guides

- [CLI usage guide](User-Guides/CLI-Usage-Guide)  
- [Tauri desktop workflow](User-Guides/Tauri-Desktop-Workflow)  
- [Reading decompiler output](User-Guides/Reading-Outputs)

### Reverse engineering workflows

- [Function triage workflow](Reverse-Engineering-Workflows/Function-Triage)  
- [Unsupported paths and fallbacks](Reverse-Engineering-Workflows/Unsupported-Path-Fallback)  
- [Comparing with Ghidra](Reverse-Engineering-Workflows/Comparing-To-Ghidra)

### Benchmark and quality playbooks

- [Automated checks overview](Benchmark-and-Quality-Playbooks/Automated-Checks)  
- [NIR-check and CI](Benchmark-and-Quality-Playbooks/NIR-Check-In-CI)  
- [Automation artifacts layout](Benchmark-and-Quality-Playbooks/Automation-Artifacts-Layout)  
- [Interpreting full benchmark results](Benchmark-and-Quality-Playbooks/Full-Benchmark-Interpretation)

### Troubleshooting

- [Common issues](Troubleshooting/Common-Issues)  
- [Performance regression triage](Troubleshooting/Performance-Triage)

### Contributor onboarding

- [Repository map](Contributor-Onboarding/Repository-Map)  
- [PR checklist and review expectations](Contributor-Onboarding/PR-Checklist)  
- [CI/CD overview for contributors](Contributor-Onboarding/CI-CD-Overview)

### Reference

- [FAQ](FAQ/Frequently-Asked-Questions)  
- [Glossary](Glossary/Terminology)  
- [Release notes index](Release-Notes-Index/Changelog-Links)

---

## Canonical repository docs (bookmark these)

| Topic | Location on `main` |
|-------|---------------------|
| Overview | [`README.md`](https://github.com/sjkim1127/Fission/blob/main/README.md) |
| Architecture | [`docs/architecture/ARCHITECTURE.md`](https://github.com/sjkim1127/Fission/blob/main/docs/architecture/ARCHITECTURE.md) |
| CLI reference | [`docs/CLI.md`](https://github.com/sjkim1127/Fission/blob/main/docs/CLI.md) |
| External evaluation | [`docs/EVALUATION.md`](https://github.com/sjkim1127/Fission/blob/main/docs/EVALUATION.md) |
| Release notes | [`docs/changelog/`](https://github.com/sjkim1127/Fission/tree/main/docs/changelog) |
| Contributor rules | [`AGENTS.md`](https://github.com/sjkim1127/Fission/blob/main/AGENTS.md) |

---

## Scope boundaries (wiki vs repository)

- Wiki pages stay **short, task-oriented, and operational**.  
- **Do not duplicate** normative contracts; link to `docs/` and code instead.  
- Command-line behavior must match **`docs/CLI.md`**; when in doubt, trust the repo.

---

## Related repository docs

- [Documentation Hub](DOCUMENTATION_HUB) (how sources are split)  
- In-repo hub in the tree: `wiki/DOCUMENTATION_HUB.md` when browsing a clone  
