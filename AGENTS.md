# Agent instructions
Read specs/001-comparison.md before changes. Preserve protocol semantics and equivalent business inputs. Never fabricate test output, benchmarks or official logos. Run integration tests, report failures, document versions and cite upstream specifications. Keep secrets out of Git. Update bilingual docs with behavior changes.

## Accessibility requirements

Read [ACCESSIBILITY.md](ACCESSIBILITY.md) and [docs/accessibility-audit.md](docs/accessibility-audit.md) before UI, documentation or interaction changes. Preserve keyboard access, semantic names, visible focus, contrast, text alternatives and reduced motion where applicable. Use native semantics before ARIA. Record test scope, version, results and unresolved barriers in PRs; never invent compliance or device evidence. Do not weaken existing security, privacy, test or approval rules. Escalate critical regressions before release.
