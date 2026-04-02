# Axiom Lab

Build the full stack for verifiable intelligence.

Axiom Lab is a research and engineering studio building a vertically integrated computing stack for mathematical reasoning, formal verification, and sovereign AI infrastructure. The work spans language design, operating systems, neurosymbolic AI, and custom hardware.

## What This Repo Contains

This repository is the working home for the Axiom Lab stack:

- `Flux/` - A math-native programming language for writing code like mathematical notation
- `Tenet/` - A domain-specific language for game-theoretic modeling and strategic verification
- `Alexitha/` - A reasoning model designed around verification-first architecture
- `sierra/` - CORA hardware documentation, architecture notes, and carrier-board design files
- Axiom OS artifacts, experiments, papers, demos, and internal planning documents

## The Stack

| Layer | Component | Role |
|---|---|---|
| Reasoning Language | Flux | Mathematical programming and formal structure |
| Strategic Logic | Tenet | Game theory, incentives, and equilibrium reasoning |
| Verified Intelligence | Alexitha | Model reasoning filtered through verification |
| Operating System | Axiom OS | AI-native execution environment |
| Hardware Appliance | CORA | Core Operating & Reasoning Appliance |

## Philosophy

Axiom Lab is built around a simple idea: truth should be structural, not statistical.

Instead of relying on prompt tricks, opaque GPU stacks, or cloud-only inference, the Axiom approach is to design every layer intentionally:

- languages that map closely to formal reasoning
- verification systems that reject inconsistent outputs
- operating environments built around mathematical workloads
- hardware designed to execute the stack with minimal abstraction overhead

## Projects

### Flux

Flux is a dual-mode mathematical programming language for prototyping and production. It is designed to narrow the gap between equations and executable code.

See: [Flux/README.md](/home/fawaz/Documents/Axiom/Flux/README.md)

### Tenet

Tenet is a game-theory language for modeling strategic systems, incentives, and equilibrium behavior.

See: [Tenet/README.md](/home/fawaz/Documents/Axiom/Tenet/README.md)

### Alexitha

Alexitha is the reasoning-model layer in the Axiom stack, built around the idea that architecture and verification can reduce hallucination more effectively than scale alone.

See: [Alexitha/README.md](/home/fawaz/Documents/Axiom/Alexitha/README.md)

### CORA

CORA is the hardware appliance for the Axiom stack: an air-gapped reasoning system combining Axiom OS, Flux, Alexitha, and a custom NPU architecture. It was originally developed under the name SIERRA.

See: [sierra/README.md](/home/fawaz/Documents/Axiom/sierra/README.md)

## Current Focus

- tighten Flux documentation, packaging, and examples
- continue Tenet language and solver development
- mature Alexitha's verifier-first reasoning workflow
- evolve CORA from architecture and prototype board work into a complete appliance story
- unify the stack into a coherent public-facing research narrative

## Status

This repo is an active working repository, not a polished product monorepo. It includes research notes, prototypes, design documents, release artifacts, experiments, and early public materials alongside production-minded code.

## License

Licensing varies by subproject. Check the relevant project directories for their own `LICENSE` files and release notes.
