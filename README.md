# Lukasz Radkiewicz

**Distributed Systems & Backend Architect · AI-Assisted Software Engineering**

I design and deliver high-assurance backend platforms, event-driven architectures, and deterministic verification gates for agent-assisted software engineering.

---

### Engineering Focus

- **Executable Behaviour Governance:** Fail-closed release gates, specification-to-test provenance, mutation proofs, and zero-trust verification for AI coding agents.
- **Distributed Backend Systems:** Event-driven microservices, CQRS, transactional outbox & idempotent streaming, high-volume data pipelines (`Java`, `Scala`, `Spark`, `Kafka`, `Rust`, `V`, `Python`, `TypeScript`).
- **Complex Legacy Modernization:** Contract-first carving of mission-critical enterprise estates (wholesale telco provisioning, high-volume energy billing) into cloud-native architectures (`OpenAPI`, `AsyncAPI`, `Kubernetes`).
- **Agentic Engineering at Scale:** Led enterprise AI-engineering enablement across ~2,000 engineers—designing multi-agent orchestration, MCP toolchains, and deterministic evaluation harnesses.

---

### Selected Open & Technical Work

- **[DRIFT](https://github.com/rad-ox/drift)** — Specification-driven release gate that binds runtime test evidence to owner-approved TOML behaviour contracts (`dr2b:` / `dr2a:` RFC 8785 seals), catching dropped assertions, tautology callbacks, and deleted tests before CI turns falsely green. Ships with a zero-dependency MIT Python verifier, polyglot bridges, differential fuzzers, and mechanized Lean 4 semantics.
- **[DRIFT Real-World Benchmarks](https://github.com/rad-ox/drift-realworld)** — Reproducible false-green evaluation harnesses comparing standard test runners, the DRIFT Gate, and the independent MIT verifier across live codebases:
  - [FastAPI + Pydantic v2](https://github.com/rad-ox/drift-showcase-fastapi) · [Zod (TypeScript/Vitest)](https://github.com/rad-ox/drift-showcase-zod) · [serde_json (Rust)](https://github.com/rad-ox/drift-showcase-serde-json) · [{fmt} (C++20)](https://github.com/rad-ox/drift-showcase-fmt) · [Spring Petclinic REST (Java/JUnit 5)](https://github.com/rad-ox/drift-showcase-spring-petclinic-rest)
