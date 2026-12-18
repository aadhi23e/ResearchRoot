# ADR 0001: Use Agent Runtime & Harness SDK as an External Dependency

- **Status:** Accepted
- **Date:** 2026-12-18

## Context

ResearchRoot is intended to demonstrate a practical application built on top of the independently developed Agent Runtime & Harness SDK.

Copying SDK implementation code into ResearchRoot would create duplicated responsibilities and make it difficult to verify that the SDK is independently reusable.

## Decision

ResearchRoot will consume Agent Runtime & Harness SDK as an external Python dependency.

The initial dependency targets SDK release `v0.9.0`.

The application will:
- Import public SDK APIs.
- Configure SDK components through application factories.
- Register application-specific tools through the SDK interfaces.
- Keep research-specific business logic in ResearchRoot.
- Maintain its own dependency lockfile.

## Consequences

### Benefits
- Demonstrates SDK reuse in a separate application.
- Keeps application and SDK responsibilities independent.
- Allows SDK upgrades to be managed explicitly.
- Exposes integration problems through real consumer usage.

### Trade-offs
- SDK changes require a new dependency version or Git reference.
- Application code must follow the SDK's published API.
- SDK limitations may constrain application features until the SDK evolves.

## Alternatives considered

### Copy SDK source into ResearchRoot
Rejected because it creates duplication and undermines SDK independence.

### Use a local editable dependency
Rejected for normal development because it does not demonstrate independent installation.

A local editable dependency may still be used temporarily for SDK development and integration debugging.