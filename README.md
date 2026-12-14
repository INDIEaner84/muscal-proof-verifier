# MUSCAL Proof Verifier

**An independent verification component for supported MUSCAL proof and evidence artifacts.**

The MUSCAL Proof Verifier is intended to make selected MUSCAL evidence independently inspectable and reproducibly verifiable without requiring access to the private MUSCAL Core implementation.

Its purpose is to establish a clear boundary between producing evidence inside a larger system and checking that evidence with a separate, independently reviewable component.

> **Project status:** This repository is currently a project scaffold. The verification capabilities described below are design goals and intended scope, not a claim that they are already implemented, tested, certified or production-ready. Supported formats and guarantees must be established by source code, tests and versioned release documentation in this repository.

## What is MUSCAL?

MUSCAL is a modular, agent-oriented software ecosystem intended to connect applications, tools, knowledge and workflows through explicit interfaces and governed interactions.

Its wider architecture is based on several principles:

- **Intent-oriented work:** goals, constraints and missing information are represented explicitly and can guide subsequent processing.
- **Composable capabilities:** agents, tools, services and data interact through defined contracts.
- **Context continuity:** relevant context can be maintained across workflows and supported devices.
- **Governed execution:** identity, permissions and sensitive decisions are enforced by trusted services and server-side policy.
- **Evidence-aware operation:** significant actions and results can be associated with structured records that can be inspected and, where supported, independently verified.

MUSCAL Core remains a separate private implementation. This verifier is designed to check defined public evidence formats without needing the Core's internal code or runtime.

## Why an independent verifier?

A system that creates a record should not be the only system capable of declaring that record valid.

An independent verifier provides a separate validation path. This makes it possible for developers, auditors, integrators and other relying parties to inspect evidence according to documented rules rather than trusting an assertion made solely by the producing system.

The verifier is intended to:

- validate the structure and required fields of supported proof artifacts;
- recompute and compare cryptographic hashes where the format defines them;
- validate Merkle proofs and roots where the artifact format supports them;
- validate supported digital signatures against explicitly configured trust material;
- validate timestamp evidence, including RFC 3161 tokens, where implemented;
- report missing, malformed, unsupported, inconsistent or unverifiable evidence distinctly;
- produce deterministic, machine-readable verification results suitable for automation and audit workflows.

Only capabilities implemented, tested and documented in a released version are supported. The presence of a feature in this list does not mean it is already available.

## Verification principles

### 1. Independent of MUSCAL Core

The verifier must not require private Core source code, internal databases, privileged runtime access or hidden implementation details to validate a supported public artifact.

### 2. Fail closed

An incomplete or unverifiable proof must never be reported as successfully verified. Unsupported algorithms, missing trust anchors, malformed inputs and validation errors must result in explicit non-success outcomes.

### 3. Reproducible results

Given the same artifact, verifier version, configuration and trust material, verification should produce the same substantive result. Any environmental dependencies must be identified in the result and documentation.

### 4. Explicit trust configuration

Cryptographic validity and trust are different questions. A mathematically valid signature does not automatically establish that its signer is trusted. Trust anchors, certificate policies, revocation behavior, timestamp authority trust and validation time must be explicit and documented.

### 5. No unsupported compliance claims

Technical validation of a signature or RFC 3161 timestamp does not by itself establish eIDAS conformity, qualified status, QTSP certification, legal admissibility or regulatory compliance. Such claims require separate evidence and assessment.

## Intended architecture

| Component | Responsibility |
|---|---|
| **MUSCAL Core** | Private system that coordinates internal workflows and may produce evidence artifacts. |
| **MUSCAL SDK** | Public developer interfaces and integration contracts for the MUSCAL ecosystem. |
| **MUSCAL Proof Verifier** | Separate implementation for validating documented proof and evidence formats. |

The verifier should depend on public format specifications and explicit inputs, not on private Core internals.

## Input, output and auditability

The exact artifact schema and command-line or library interface are not yet established by this scaffold. When implemented, the project should document:

- accepted artifact formats and schema versions;
- required and optional fields;
- supported hash and signature algorithms;
- trust-store and certificate-validation configuration;
- timestamp validation rules and time assumptions;
- stable result codes and machine-readable output;
- treatment of unsupported or partially verifiable evidence;
- reproducibility and test-vector procedures.

Verification output should distinguish at least between valid, invalid, incomplete and unsupported evidence. It must not collapse these states into a single Boolean success response.

## Security considerations

Proof artifacts and their contents must be treated as untrusted input.

The implementation should account for malformed or oversized inputs, parser ambiguity, algorithm downgrade attempts, unsafe file handling, untrusted certificate chains, missing revocation information and configuration substitution.

The verifier must not:

- trust a role, identity or permission merely because it appears in an artifact;
- grant access to MUSCAL services or privileged operations;
- silently fetch or trust arbitrary keys or certificates;
- treat an absent validation step as a successful one;
- expose secrets or private MUSCAL Core data.

The verifier evaluates evidence. It is not an authorization service and does not replace server-side access control.

## Development and validation

Before a capability is described as supported, it should have:

1. a documented input and output contract;
2. positive and negative test vectors;
3. tests for malformed and adversarial inputs;
4. deterministic behavior documented for the supported environment;
5. dependency and cryptographic algorithm review;
6. reproducible build and release instructions;
7. a versioned compatibility statement.

Contributions should include tests and documentation and must preserve the independence and public/private boundaries of the project.

## Relationship to the MUSCAL SDK

The [MUSCAL SDK](https://github.com/MUSCAL-EU/muscal-sdk) is intended for developers integrating with MUSCAL interfaces.

The Proof Verifier has a different responsibility: it checks supported evidence artifacts independently. An application may use the SDK to interact with MUSCAL and use the verifier to inspect evidence, without either component needing to expose the private Core implementation.

## Scope and guarantees

This repository is intended to become an independently reviewable verification project. It does not currently claim:

- that all MUSCAL evidence formats are defined or supported;
- that every listed cryptographic or timestamp validation feature is implemented;
- that a verification result proves the truth of the underlying real-world event;
- that the verifier is certified, qualified or compliant with a particular legal regime;
- that the private MUSCAL Core has been audited or certified.

The code, tests, release artifacts and versioned specifications are the authoritative sources for actual capabilities and guarantees.
