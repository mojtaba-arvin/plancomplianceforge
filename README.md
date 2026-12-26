# PlanComplianceForge

**Early-stage architectural design support that evaluates plan options against site, program, building-rule, and regulatory constraints before detailed CAD/BIM work.**

PlanComplianceForge explores how early architectural plan options could be assessed against relevant site conditions, program needs, building rules, and regulatory constraints before detailed CAD/BIM work begins.

This repository is at the product-discovery and documentation stage. The concept does not establish an implemented design-analysis engine, verified rule database, CAD/BIM integration, automated approval, or compliance certification.

## Product direction

The bounded concept is early-stage evaluation of plan options against four constraint categories:

- **Site:** site-related conditions and constraints relevant to an early plan option.
- **Program:** requirements and relationships associated with the intended building program.
- **Building rules:** applicable building-rule constraints, whose jurisdiction, authoritative source, interpretation, and versioning remain open decisions.
- **Regulatory constraints:** other applicable regulatory constraints, which must be identified and interpreted in the correct jurisdictional context.

The exact inputs, representations, evaluation methods, output format, and supported jurisdictions are not established.

## Intended point in the design process

The concept is positioned before detailed CAD/BIM work. It does not claim to author, validate, or modify CAD/BIM models, and no integration with a particular design tool or file format is established.

## Professional and regulatory boundaries

Any future evaluation would need to distinguish source-backed requirements, assumptions, incomplete information, and potential conflicts. A generated or computed finding would be decision support—not an official code interpretation, permit decision, professional certification, or guarantee of compliance.

The concept does not replace the judgment or responsibilities of qualified design professionals, engineers, code officials, legal advisers, or authorities having jurisdiction. The exact professional and approval boundaries require discovery.

## Current status

The repository currently contains the inherited engineering baseline and product-discovery documentation. No implemented plan evaluator, geometry engine, regulatory dataset, jurisdictional ruleset, CAD/BIM integration, automated approval workflow, or production service is established by this repository.

See [product overview](docs/product-overview.md), [capability scope](docs/capability-scope.md), [constraint-evaluation concept](docs/constraint-evaluation-concept.md), and the [execution specification](docs/EXECUTION-SPECIFICATION.md).

## Product documentation

- [Product overview](docs/product-overview.md)
- [Capability scope and boundaries](docs/capability-scope.md)
- [Constraint-evaluation concept](docs/constraint-evaluation-concept.md)
- [Hypothesized workflows](docs/user-journeys.md)
- [Product discovery questions](docs/product-discovery-questions.md)
- [Execution specification](docs/EXECUTION-SPECIFICATION.md)
- [Documentation index](docs/product-documentation-index.md)
- [Product positioning](docs/project-positioning.md)

## Repository engineering baseline

The inherited engineering baseline and agent-work governance remain available while product requirements are discovered.

- The canonical public Agent Skills catalog is at [.agents/skills/README.md](.agents/skills/README.md).
- Repository-specific agent guidance is in [AGENTS.md](AGENTS.md).
- The inherited Pending Work recovery contract is documented in [docs/architecture/pending-work-recovery.md](docs/architecture/pending-work-recovery.md); it describes repository engineering workflow, not a product capability.
- The Gateway operation-routing contract is documented in [docs/gateway-operation-routing.md](docs/gateway-operation-routing.md). The central Gateway uses an Issue Inbox; the authenticated GitHub integration can create and read Issues for request transport, so the absence of a dedicated Gateway tool is not a tooling blocker.
- The original template README and positioning are preserved at [docs/bootstrap-template-reference.md](docs/bootstrap-template-reference.md) and [docs/bootstrap-template-positioning.md](docs/bootstrap-template-positioning.md).

## Evidence and responsible use

Use synthetic plans and fictional jurisdictional examples in public documentation and tests. Do not publish private site plans, client details, unpublished development proposals, confidential project constraints, or proprietary design information. Do not present an unverified rule interpretation as authoritative or current.

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).
