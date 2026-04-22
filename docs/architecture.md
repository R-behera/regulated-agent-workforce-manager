# Architecture

## Product framing

- Industry: regulated ai operations
- Core problem: Enterprises need a safer way to coordinate multiple agents with explicit policy, auditability, and review points.
- Upstream source: microsoft/autogen

## Stack

- FastAPI service for manifest and signal endpoints
- 3D static landing page for GitHub Pages in `docs/`
- Docker and Compose for local packaging
- GitHub Actions smoke workflow

## Workflow

1. The operator lands on the static product page and understands the decision context.
2. The app exposes a live manifest and signal layer via API.
3. The repo stays ready for extension into domain-specific data flows.
