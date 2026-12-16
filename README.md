# Delayed OpenSource

**A proposal for accountable source disclosure.**

Delayed OpenSource explores a release model in which software binaries may be distributed before their corresponding source code is publicly available, while the source is preserved, cryptographically committed, and scheduled for future disclosure.

This repository contains the project's public research site and its initial conceptual outline.

## Status

**Research proposal. Not a finalized protocol or standard.**

The project has not yet established a production-ready escrow mechanism, interoperable manifest schema, cryptographic profile, or independent verifier. The website deliberately distinguishes proposed architecture from implemented guarantees.

## Core model

A delayed-source release should bind four separate concerns:

1. **Source identity** — exact Git commit, upstream base, history, dependencies, and build inputs.
2. **Preservation** — an encrypted, self-contained source archive stored independently of the publisher.
3. **Timed disclosure** — a declared future condition for making the decryption material available.
4. **Verification** — signed release evidence binding the source commitment and build recipe to distributed artifact hashes.

## Design candidates

These are research candidates, not finalized dependencies or endorsements:

- Git bundles for preserving source history and objects.
- Authenticated symmetric encryption for source archives.
- Arweave or other durable storage for encrypted archives.
- drand / tlock for time-release encryption.
- Zama / FHE and threshold key-management systems for possible confidential authorization workflows.
- Reproducible Builds practices for independent, byte-for-byte artifact verification.

FHE is not itself a time-lock mechanism. Storage availability, beacon continuity, key recovery, cryptographic agility, and long-term security require explicit threat models and testing.

## Repository

- `index.html` — public project site.

## Terminology

“Delayed OpenSource” is the project's name for this proposed release model. It is not an OSI certification or endorsement. Software whose source is withheld does not meet the OSI Open Source Definition during the withholding period.

## Principles

- Publish the disclosure conditions before distribution.
- Preserve the complete source state, not an ambiguous patch alone.
- Publish signed, portable evidence.
- Distinguish archive integrity from reproducible-build verification.
- Plan for key loss, infrastructure discontinuity, and cryptographic migration.
- Preserve all applicable upstream and third-party license obligations.
- Do not exclude contributors solely because they use AI-assisted tools; evaluate the submitted work, its provenance, licensing, review, tests, and evidence.
- Require AI-assisted engineering workflows to understand repository architecture and invariants before editing, inspect cross-module and failure paths, and clearly distinguish verified results from assumptions.
- Keep humans accountable for design decisions, security review, release approval, and residual risk.
- Treat optional AI-tool/model disclosure as provenance metadata only; it is not proof of correctness, safety, or authorship.

## License

No project-wide license is declared yet. The website and future protocol materials should receive an explicit license before reuse terms are implied.
