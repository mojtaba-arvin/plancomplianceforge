# Constraint-Evaluation Concept

## Purpose

This document describes the concept boundary for evaluating early architectural plan options against site, program, building-rule, and regulatory constraints. It does not specify or claim an implemented evaluation engine.

## Evaluation context

Any future evaluation would need to make the following context explicit:

| Context | Open questions |
|---|---|
| Plan option | What constitutes a plan option, and which representation or level of detail is sufficient before CAD/BIM work? |
| Site | Which site facts are relevant, who supplies them, and how are uncertainty and source dates represented? |
| Program | How are program requirements expressed, prioritized, and reconciled when they conflict? |
| Building rules | Which authority and jurisdiction apply, and which source/version controls? |
| Regulatory constraints | Which additional regulations are in scope, and how are applicability and interpretation established? |
| Evaluation result | What can be reported as a potential issue, unresolved question, or constraint interaction without implying approval? |

## Evidence and traceability

A future result should distinguish source-backed requirements from assumptions, user-provided inputs, inferred relationships, and missing information. It should record enough context to explain why a potential constraint was raised, including jurisdiction, source identity/version, applicability assumptions, and review status where those are defined.

The required evidence model, source licensing, update process, and provenance mechanism are not yet established.

## Uncertainty and conflict

A future system must not silently treat missing or ambiguous information as proof that a plan option is acceptable. Conflicting requirements, uncertain applicability, incomplete site information, and unsupported jurisdictions need explicit unresolved states and human review.

The exact result taxonomy, severity model, and conflict-resolution method remain open decisions.

## No compliance certification

This concept does not establish that any plan option is compliant. It does not replace authoritative interpretation, professional review, permit review, or approval by the relevant authority.
