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
| [**toolsentry**](https://github.com/roei10101/toolsentry) | Static scanner for MCP tool definitions: flags tool poisoning, hidden Unicode, credential-file references, exfiltration wording and tool shadowing, with SARIF output for code scanning | Go (standard library) · SARIF · GitHub Actions | [playground](https://toolsentry.roeiduenyas.dev) |
| [**pqscan**](https://github.com/roei10101/pqscan) | Post-quantum readiness scanner: finds RSA, ECC, Diffie-Hellman and legacy crypto in code, TLS configs, certificates and SSH keys, and maps each finding to ML-KEM / ML-DSA replacements, with SARIF for code scanning | Go (standard library) · SARIF · GitHub Actions | [example](https://github.com/roei10101/pqscan/tree/main/examples/legacy-service) |
| [**injecteval**](https://github.com/roei10101/injecteval) | Harness for measuring indirect prompt injection against tool-using LLM agents: sandboxed tools, deterministic graders, pluggable defenses, HTML reports | Python · OpenAI-compatible APIs · pytest | [scenarios](https://injecteval.roeiduenyas.dev) |

## Recent releases

- **toolsentry [v0.2.0](https://github.com/roei10101/toolsentry/releases/tag/v0.2.0)** (Dec 2026) - per-project config file with suppressions and severity overrides, look-alike tool name detection, prebuilt binaries for Linux, macOS and Windows
- **pqscan [v0.2.0](https://github.com/roei10101/pqscan/releases/tag/v0.2.0)** (Dec 2026) - a GitHub Action that uploads SARIF to code scanning, C/C++ OpenSSL detection, DER certificates and keys

## Tech

`Python` `Go` `Java` `FastAPI` `Spring Boot` `PostgreSQL` `Redis` `Docker` `GitHub Actions` `Linux` `Git`
