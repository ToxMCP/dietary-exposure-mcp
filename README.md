# Dietary Exposure MCP

[![Supply-chain security](https://github.com/ToxMCP/dietary-exposure-mcp/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/ToxMCP/dietary-exposure-mcp/actions/workflows/security.yml)
[![Scientific invariants](https://github.com/ToxMCP/dietary-exposure-mcp/actions/workflows/scientific-invariants.yml/badge.svg?branch=main)](https://github.com/ToxMCP/dietary-exposure-mcp/actions/workflows/scientific-invariants.yml)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](./LICENSE)
[![Release](https://img.shields.io/github/v/release/ToxMCP/dietary-exposure-mcp?sort=semver)](https://github.com/ToxMCP/dietary-exposure-mcp/releases)
[![Status](https://img.shields.io/badge/Status-Screening%20Only-D97706)](./docs/release_readiness.md)
[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)

**Dietary Exposure MCP helps safety assessors estimate intake of contaminants and pesticide residues from food.** Ask an AI assistant to compare population groups, identify which foods contribute most, and review short-term and long-term exposure separately.

Trace each estimate to the concentration, food consumption and body weight used. Pass oral doses to [PBPK MCP](https://github.com/ToxMCP/pbpk-mcp) to explore internal exposure.

[Quick start](#quick-start) · [Population profiles](./docs/population_profile_guide.md) · [ToxMCP suite](https://github.com/ToxMCP/toxmcp)

<details>
<summary>Why does the main source of exposure switch from apples to milk?</summary>

A monitoring team can follow up on one food first. In this **fictional example**, apples contain twice the concentration of the same contaminant as milk (20 versus 10 µg/kg). Should the team start with apples?

| Illustrative profile | Apples per day | Milk per day | Larger share of intake |
| --- | ---: | ---: | --- |
| Adult, 70 kg | 180 g | 220 g | Apples, 62% |
| Child, 15 kg | 120 g | 300 g | Milk, 56% |

**Milk contributes more for the child.** The child consumes 2.5 times as much milk as apples by weight. Across these two foods, the child’s estimated daily intake per kilogram of body weight is **4.3 times** the adult’s.

For a review focused on children, check the milk data first. Replace the [illustrative consumption profiles](./defaults/v1/consumption_profiles.json) and fictional concentrations with relevant survey data and measurements before drawing conclusions.

</details>

At [in4R](https://www.in4r.ai/services/next-generation-risk-assessment), [Ivo Djidrovski, PhD](https://www.in4r.ai/founder) helps food safety teams decide which consumption and monitoring data to investigate first.

## Architecture

```mermaid
flowchart LR
    subgraph Clients["Clients and Orchestrators"]
        Codex["Codex CLI / Desktop"]
        Scripts["Scripts / notebooks"]
        Other["Other MCP-aware agents"]
    end

    subgraph MCP["FastMCP Service"]
        Server["Tool and resource surface"]
        Contracts["Schemas, examples,\ncontract manifest"]
        Docs["Operator and\nboundary docs"]
    end

    subgraph Engine["Dietary Engine"]
        Runtime["Deterministic runtime"]
        Survey["Governed raw survey\nand distribution workflows"]
        Monitoring["Contaminant / metals\nmonitoring review"]
        Enforcement["MRL / tolerance\nand trade checks"]
    end

    subgraph Governance["Scientific Control Layer"]
        Defaults["Versioned defaults packs"]
        Provenance["Assumption ledger,\nquality flags, provenance"]
        Validation["Validation dossier,\nrelease metadata, dry runs"]
    end

    subgraph Downstream["Suite Handoffs"]
        PBPK["PBPK MCP oral handoff"]
        Review["Version-pinned review dossiers"]
        FollowUp["Scientific follow-up routing"]
    end

    Clients --> Server
    Server --> Contracts
    Server --> Docs
    Server --> Runtime
    Runtime --> Survey
    Runtime --> Monitoring
    Runtime --> Enforcement
    Runtime --> Defaults
    Runtime --> Provenance
    Server --> Validation
    Server --> PBPK
    Server --> Review
    Server --> FollowUp
```

The released server is broader than a simple dietary calculator, but the boundary is still strict:

- `Dietary Exposure MCP` owns food-mediated oral intake, commodity residue inputs, consumption mappings, dietary survey distribution support, contaminant monitoring review, and oral PBPK handoffs.
- `Direct-Use Exposure MCP` owns direct-use oral regimens, tablets, capsules, tinctures, label-driven serving semantics, and administered-use product scenarios.
- `PBPK MCP` owns internal dose / toxicokinetic simulation after an external dose is already defined.
- The server is deterministic-first, with a governed survey distribution lane and cohort-bootstrap probabilistic support; it is not a general-purpose probabilistic or final-decision engine.

For the suite-level routing view, see [docs/suite_integration.md](./docs/suite_integration.md).

## MCP v2 pilot

The current source branch prepares **v0.2.0**, using stable Python MCP SDK
2.2.0. Modern hosts gain discovery, stateless HTTP and private catalog caching;
legacy MCP hosts keep their existing stdio commands and HTTP endpoint.
The scientific tool surface remains the same. Python applications embedding
the SDK must adapt to `MCPServer` and snake_case result attributes.

This candidate is separate from the released v0.1.1 installation below.
See the [migration decision](docs/adr/0008-stable-mcp-v2-pilot.md) and
[candidate notes](docs/releases/v0.2.0.md). The full MCP Apps and multi-round-trip
workflow features are separate future work.

## What's in v0.1.1

- Deterministic point-estimate dietary intake scenarios with acute, chronic, and bounded summary support
- Governed raw-survey ingestion plus survey distribution summaries and cohort-bootstrap probabilistic intake support
- Maximum residue limit / tolerance enforcement records and cross-jurisdiction trade-risk screening
- Governed source, method, legal-authority, reporting-profile, occurrence-evidence, and analytical-method-evidence registries
- Contaminant and metals monitoring import checks, interpretation bundles, signoff packets, and version-pinned review dossiers
- Scientific follow-up queue, review-board, owner handoff, remediation, signoff, and owner-signoff dossier workflows
- PBPK-ready oral dose export and ToxClaw dietary evidence bundle support
- Published JSON schemas, examples, defaults manifests, release metadata, validation dossiers, and packaged mirrors

## Release snapshot

The release ships schemas, examples, governed defaults, source records,
reference values, consumption profiles, legal and method registries, benchmark
fixtures, and validation dossiers. Counts are intentionally not duplicated in
this README: the machine-readable source of truth is
[release metadata](./docs/releases/v0.1.1.release_metadata.json), with readiness
and validation evidence under [docs/releases/](./docs/releases/).

## Why this project exists

Dietary exposure is often still handled through opaque spreadsheets, partial MRL checks, and scattered reference-value notes. That makes internal review slow and makes regulatory challenge harder to answer.

Dietary Exposure MCP gives the suite a dedicated dietary layer that is:

- **deterministic-first** for auditable Tier 1 and review workflows
- **governed** through versioned defaults, source registries, quality flags, and explicit limitations
- **MCP-native** with typed tools, resources, schemas, examples, and packaged validation assets
- **bounded** so it complements direct-use exposure, PBPK, and review-orchestration services instead of claiming their responsibilities

## Feature snapshot

| Capability | Description |
| --- | --- |
| `🧮 Dietary screening summaries` | Builds deterministic point-estimate and bounded dietary intake summaries from residue profiles and governed consumption profiles. |
| `📚 Survey distribution support` | Parses governed raw survey records, summarizes empirical intake distributions, and runs a bounded bootstrap-style probabilistic support lane with explicit limitations. |
| `⚖️ Enforcement and trade checks` | Applies governed MRL / tolerance records and cross-jurisdiction trade screening before or alongside exposure interpretation. |
| `🧪 Contaminant monitoring review` | Checks monitoring imports, resolves reporting profiles, and exports interpretation, signoff, and review-dossier artifacts for contaminants and metals. |
| `🧾 Provenance and quality flags` | Preserves source references, assumption records, quality flags, and limitation notes as first-class outputs rather than hidden runtime state. |
| `🧭 Readiness and follow-up routing` | Publishes governance-oriented readiness plus machine-readable scientific follow-up queues, owner handoffs, remediation packets, signoff packets, and owner-signoff dossiers with explicit scientific-integrity gates. |
| `🔗 PBPK and evidence handoffs` | Exports PBPK-ready oral input bundles and structured dietary evidence payloads for downstream suite components. |
| `✅ Release and validation surface` | Ships schemas, examples, defaults manifests, release metadata, validation dossiers, dry-run summaries, and packaged parity assets. |

## Release verification

Current validation artifacts report:

- `draft_ready` scientific-review dossier status
- all generated validation suites passing
- scientific-invariant, MCP-conformance, schema-drift, packaging, and security gates
- population coverage for `adolescent_11_17`, `adult_general`, `child_1_6`, `older_adult_65_plus`, and `pregnant_adult`

See:

- [docs/releases/v0.1.1.release_metadata.json](./docs/releases/v0.1.1.release_metadata.json)
- [docs/releases/v0.1.1.validation_dossier.json](./docs/releases/v0.1.1.validation_dossier.json)
- [docs/release_readiness.md](./docs/release_readiness.md)

## Quick start

Download the complete GitHub release, verify it, and install the wheel:

```bash
mkdir dietary-mcp-v0.1.1
cd dietary-mcp-v0.1.1
gh release download v0.1.1 --repo ToxMCP/dietary-exposure-mcp
shasum -a 256 -c SHA256SUMS
uv tool install ./dietary_mcp-0.1.1-py3-none-any.whl
dietary-mcp
```

The wheel reports package version `0.1.1` and is distributed through this
GitHub release. It is not published to PyPI.

Or run from a source checkout:

```bash
uv sync --extra dev
uv run dietary-mcp-generate-artifacts
uv run dietary-mcp-validate
uv run dietary-mcp-write-release-reports
uv run pytest
uv run dietary-mcp
```

Artifact generation is an explicit release-maintenance step; MCP server startup validates and serves the packaged/runtime assets without regenerating checkout files.
The HTTP entrypoint remains loopback-only and fail-closed unless an operator
deliberately configures an authenticated gateway. `v0.1.1` support is centered
on local stdio operation.

Optional public-seed generation:

```bash
uv run --with xlrd dietary-mcp-generate-public-seeds --workbook /path/to/gems_food_cluster_diets.xls
```

## Repository layout

- `src/dietary_mcp/`: package code and MCP server surface
- `defaults/v1/`: curated defaults, taxonomy, legal packs, recipes, reporting profiles, and source databases
- `validation/v1/`: benchmark fixtures, reference cases, monitoring checks, and governed validation packs
- `docs/contracts/schemas/`: generated JSON Schema files
- `schemas/examples/`: generated example payloads
- `docs/releases/`: generated release metadata, validation dossiers, and dry-run reports
- `docs/adr/`: architecture decisions
- `tests/`: runtime, defaults, validation, benchmark, and release regression coverage

## Release status and intended use

> [!IMPORTANT]
> **Release status:** `v0.1.1` is a maintenance patch to the first stable `v0.1.0` GitHub software release of
> Dietary Exposure MCP. It is an early `0.x` release intended for screening and
> governed evidence handoff only. All automated release gates pass. The
> OpenFoodTox 3.0 migration is complete, but its 2,417 bulk records remain
> `review_required`. The project owner has accepted the 16-record high-impact
> report for governed screening, but this is not independent signoff and that
> scientific promotion gate remains open. The stable version label describes the
> packaged software baseline; it is not scientific validation, a safety
> conclusion, regulatory approval, or regulator acceptance.

Use `v0.1.1` to build reproducible screening calculations, inspect assumptions,
and prepare governed evidence handoffs. Do not use an output by itself to make
a legal, clinical, safety, regulatory, or market-access decision. Start with the
[release notes](./docs/releases/v0.1.1.md),
[limitations and intended use](./docs/applicability_limits.md), and
[release readiness](./docs/release_readiness.md).

## Current limitations

| Area | What the limitation means | What users should do |
| --- | --- | --- |
| Software release status | `v0.1.1` updates the first stable `v0.1.0` packaged software baseline and remains an early `0.x` release. “Stable” does not mean scientifically validated, regulator-approved, or interface-frozen. | Pin the exact version, preserve its evidence packet, and review release notes before upgrading. |
| OpenFoodTox bulk review | The OpenFoodTox 3.0 migration is complete, but all 2,417 bulk records remain `review_required`; successful migration does not make them curated or approved. | Preserve the review state and require qualified review before controlled downstream use. |
| Scientific promotion | The [project-owner attestation](./docs/reviews/openfoodtox-3-owner-attestation-2026-07-22.md) accepts the 16-record high-impact report for governed screening. It is not independent signoff, and the scientific promotion gate remains open. | Obtain positive independent signoff for the exact packet and canonical hash before claiming scientific promotion. |
| Source currency | Reference values, MRLs, legal limits, and guidance can change after the pinned snapshots shipped here. | Confirm decision-relevant values against the current primary authority source. |
| Decision scope | The server supports screening and evidence handoff; it does not issue legal, clinical, safety, or regulatory decisions. | Have a qualified assessor review inputs, applicability, uncertainty, and conclusions. |
| Model scope | The runtime is deterministic-first. Its survey, bootstrap, and uncertainty lanes are bounded support workflows, not a universal population model. | Use a validated higher-tier model when the assessment requires one. |
| External engines | The project does not execute or claim formal equivalence to proprietary PRIMo, DEEM, DietEx, PBPK, or submission-portal software. | Use the relevant external engine and retain its native evidence when equivalence matters. |
| Input quality | Results are only as sound as residue, consumption, body-weight, processing, mapping, and censoring assumptions supplied or selected. | Review provenance, quality flags, assumptions, and limitation notes in every output. |
| Deployment | `v0.1.1` support is local stdio. Streamable HTTP is loopback-only and fail-closed unless an operator supplies an authenticated gateway. | Do not expose the server directly to an untrusted network. |
| Data rights | Some third-party source material has separate attribution or redistribution terms. | Review [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) before redistribution or commercial packaging. |

Workflow states such as `signed_off` close a configured review packet; they do
not confer regulator acceptance. The canonical explanation is
[Limitations and Intended Use](./docs/applicability_limits.md), with route
boundaries in the [dietary boundary guide](./docs/dietary_boundary_guide.md).

## Contributing

- [CONTRIBUTING.md](./CONTRIBUTING.md) documents the governed change workflow for collaborators.
- [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md) sets expectations for respectful, scientifically honest collaboration.
- Use the scientific-correction issue form for source, unit, population, or interpretation concerns.
- [docs/release_checklist.md](./docs/release_checklist.md) is the pre-push and pre-release checklist.

## Security

Report vulnerabilities through GitHub private vulnerability reporting. Do not
put exploit details, credentials, unpublished dossiers, or local paths in a
public issue. See [SECURITY.md](./SECURITY.md).

## Citation

Citation metadata is available in [CITATION.cff](./CITATION.cff). Scientific
records should also cite the original authority output identified by the
record's provenance, because this software is not the primary scientific source.

## License

Original project code and documentation are licensed under the
[Apache License 2.0](./LICENSE). Third-party scientific data and vendored
materials retain their own terms; see
[THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).

Historical baseline: [v0.1.0 release notes](./docs/releases/v0.1.0.md).
