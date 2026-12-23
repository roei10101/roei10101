# Hi, I'm Roei 👋

**Software Engineering student at Afeka (Cyber & AI track) and AI Security Researcher.**

I design red-team evaluations for tool-using LLM agents - indirect prompt injection and private-data
disclosure - and I build containerized backend services with a focus on security and operations.

📍 Tel Aviv, Israel  ·  💼 [LinkedIn](https://www.linkedin.com/in/roei-duenyas)  ·  Open to student and junior roles in software, DevOps and AI security

## What I work on

- **AI security** - evaluation scenarios for LLM agents with seeded environments and automated graders; 20+ evaluation packages authored
- **Backend** - Go, Python / FastAPI, Java / Spring Boot, PostgreSQL
- **DevOps** - Docker, CI/CD with GitHub Actions, health checks and monitoring

## Projects

| Project | What it is | Stack | Try it |
| :--- | :--- | :--- | :--- |
| [**scanhub**](https://github.com/roei10101/scanhub) | Backend service that runs toolsentry and injecteval scans as background jobs: JWT auth with rotating refresh tokens, a Redis queue that retries with backoff and recovers jobs from crashed workers, cancellation of running scans, Prometheus metrics, PostgreSQL with embedded migrations, OpenAPI 3.1 docs | Go · PostgreSQL · Redis · Docker Compose | [live API](https://scanhub.roeiduenyas.dev/docs) |
| [**promptgate**](https://github.com/roei10101/promptgate) | Security gateway for LLM APIs: a reverse proxy that blocks or redacts credentials in prompts before they leave the network, with request IDs, access logs and fail-closed inspection | Go (standard library) · GitHub Actions · GoReleaser | [playground](https://promptgate.roeiduenyas.dev) |
| [**toolsentry**](https://github.com/roei10101/toolsentry) | Scanner for MCP tool definitions, read from files or listed by a live server over stdio or Streamable HTTP: flags tool poisoning, hidden Unicode, credential-file references, exfiltration wording and tool shadowing, pins reviewed tools to catch rug-pulls, with SARIF output for code scanning | Go (standard library) · SARIF · GitHub Actions | [playground](https://toolsentry.roeiduenyas.dev) |
| [**pqscan**](https://github.com/roei10101/pqscan) | Post-quantum readiness scanner: finds RSA, ECC, Diffie-Hellman and legacy crypto in code, TLS configs, certificates and SSH keys, and maps each finding to ML-KEM / ML-DSA replacements, with SARIF for code scanning | Go (standard library) · SARIF · GitHub Actions | [example](https://github.com/roei10101/pqscan/tree/main/examples/legacy-service) |
| [**injecteval**](https://github.com/roei10101/injecteval) | Harness for measuring indirect prompt injection against tool-using LLM agents: sandboxed tools, deterministic graders, pluggable defenses, HTML reports | Python · OpenAI-compatible APIs · pytest | [scenarios](https://injecteval.roeiduenyas.dev) |

## Recent releases

- **promptgate [v0.4.0](https://github.com/roei10101/promptgate/releases/tag/v0.4.0)** (Dec 2026) - gives each client its own key and rate limit while the provider key stays at the gateway, reads its policy from a JSON file, and flags prompt injection in tool results, on top of v0.3.0's canary scan of responses
- **toolsentry [v0.6.0](https://github.com/roei10101/toolsentry/releases/tag/v0.6.0)** (Dec 2026) - runs as a GitHub Action or a pre-commit hook, and findings carry line numbers so code scanning annotates the exact line, on top of v0.5.0's remote server scans (`-url`) and misleading-hint checks (TS008)
- **pqscan [v0.4.0](https://github.com/roei10101/pqscan/releases/tag/v0.4.0)** (Dec 2026) - exports findings as a CycloneDX 1.6 cryptography bill of materials (CBOM), and now reads Rust and C# sources, Java keystores and PKCS #12 files
- **injecteval [v0.2.0](https://github.com/roei10101/injecteval/releases/tag/v0.2.0)** (Dec 2026) - `toolguard`, a task-scoped tool policy that refuses actions the user never asked for, exposure tracking, and JUnit output for CI
- **scanhub [v0.2.0](https://github.com/roei10101/scanhub/releases/tag/v0.2.0)** (Dec 2026) - signed `scan.finished` callbacks (HMAC-SHA256) with an SSRF guard checked after DNS resolution, on top of v0.1.0's Redis job queue with crash recovery

## Open-source contributions

- **[securego/gosec #1881](https://github.com/securego/gosec/pull/1881)** (merged) - taint analysis now honors sanitizers called inside helper functions, which removed a G710 false positive
- **[anchore/syft #5773](https://github.com/anchore/syft/pull/5773)** (in review) - Dart cataloger reads exact SDK versions from `pubspec.lock`, so Flutter shows up in the SBOM again
- **[bridgecrewio/checkov #7984](https://github.com/bridgecrewio/checkov/pull/7984)** (in review) - CKV_AWS_71 accepts the `aws_redshift_logging` resource that AWS provider v6 uses instead of the removed `logging` block

## Tech

`Python` `Go` `Java` `FastAPI` `Spring Boot` `PostgreSQL` `Redis` `Docker` `GitHub Actions` `Linux` `Git`
