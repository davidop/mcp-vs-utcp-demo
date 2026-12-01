# Release v1.0 acceptance gates

- [ ] Official SDK versions locked and installed in clean CI.
- [ ] Product, stock and order operations have equivalent parameter schemas and responses.
- [ ] Invalid SKU, malformed input and duplicate order tests pass.
- [ ] Warm and cold benchmarks record actual raw samples, errors and environment.
- [ ] Connection pooling and transport differences documented; repeated alternating runs completed.
- [ ] Dashboard imports actual CI output and Pages deployment succeeds.
- [ ] Official logos sourced and usage terms documented.
- [ ] Slidev builds successfully.
- [ ] Microsoft Agent Framework example runs; Azure integrations labeled as verified or conceptual.
- [ ] English and Spanish documentation reviewed.
- [ ] License and contribution guide present.
- [ ] Release tag points to passing commit and links evidence.

No checkbox may be marked complete solely because source code exists.

## Candidate evidence register / Registro de evidencias

Verified 2026-11-30 for PR #6 head `1eaf7713a90e69cff3100a96424e6c7feeda398e` (not a release tag):

| Evidence | Successful job steps | Remaining limitation |
|---|---|---|
| [Backend](https://github.com/davidop/mcp-vs-utcp-demo/actions/runs/46332041715) | Docker build, smoke tests | Revalidate final candidate |
| [Integration](https://github.com/davidop/mcp-vs-utcp-demo/actions/runs/46332041726) | Constrained dependency install, pip check, protocol integration, isolated Agent Framework, artifact upload | Revalidate final candidate |
| [Benchmark](https://github.com/davidop/mcp-vs-utcp-demo/actions/runs/46332041772) | Raw sample audit, measured summaries, artifact upload | Preserve final candidate data |
| [Site](https://github.com/davidop/mcp-vs-utcp-demo/actions/runs/46332041762) | Slidev build, static assembly, dashboard JS syntax | Not a public deployment or accessibility audit |

These runs are historical evidence for the exact head above. A subsequent documentation commit requires fresh CI. No release checkbox is closed by this register alone. / Estas ejecuciones corresponden exclusivamente al commit indicado; no certifican la release ni la conformidad WCAG.
