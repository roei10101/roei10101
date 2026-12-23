# Hi, I'm Roei 👋

**Software Engineering student at Afeka (Cyber & AI track) and AI Security Researcher.**

I design red-team evaluations for tool-using LLM agents - indirect prompt injection and private-data
disclosure - and I build containerized backend services with a focus on security and operations.

📍 Tel Aviv, Israel  ·  💼 [LinkedIn](https://www.linkedin.com/in/roei-duenyas)  ·  Open to student and junior roles in software, DevOps and AI security

## What I work on

- **AI security** - evaluation scenarios for LLM agents with seeded environments and automated graders; 20+ evaluation packages authored
- **Backend** - Go, Python / FastAPI, Java / Spring Boot, PostgreSQL
- **DevOps** - Docker, CI/CD with GitHub Actions, health checks and monitoring

## Post-quantum cryptography

**[pqassay](https://github.com/roei10101/pqassay)** · Python, Docker, GitHub Actions ·
[Marketplace](https://github.com/marketplace/actions/pqassay) · [demo pull requests](https://github.com/roei10101/pqassay-demo) ·
[![release](https://img.shields.io/github/v/release/roei10101/pqassay?label=)](https://github.com/roei10101/pqassay/releases/latest)\
A pull request gate for post-quantum migrations. It builds the app from the pull request in an isolated container and
runs real TLS and SSH handshakes against it with OpenSSL, Go, rustls, Java, BoringSSL and OpenSSH, so a dropped fallback
or a silent downgrade is caught before the merge. When it suggests a fix, it has already re-run every check with it.

**[pqscan](https://github.com/roei10101/pqscan)** · Go, standard library only ·
[example](https://github.com/roei10101/pqscan/tree/main/examples/legacy-service) ·
[![release](https://img.shields.io/github/v/release/roei10101/pqscan?label=)](https://github.com/roei10101/pqscan/releases/latest)\
The step before that: an inventory. It finds RSA, elliptic-curve and legacy crypto in source code, TLS configs, certificates
and SSH keys, and maps each finding to its ML-KEM or ML-DSA replacement. Exports SARIF and a CycloneDX CBOM.

## AI agent security

**[scanhub](https://github.com/roei10101/scanhub)** · Go, PostgreSQL, Redis, Docker Compose ·
[live API](https://scanhub.roeiduenyas.dev/docs) ·
[![release](https://img.shields.io/github/v/release/roei10101/scanhub?label=)](https://github.com/roei10101/scanhub/releases/latest)\
A backend service that runs toolsentry and injecteval as background jobs. The Redis queue recovers jobs from crashed
workers, refresh tokens rotate and revoke on reuse, and finished scans are announced with signed webhooks.

**[toolsentry](https://github.com/roei10101/toolsentry)** · Go, standard library only ·
[playground](https://toolsentry.roeiduenyas.dev) ·
[![release](https://img.shields.io/github/v/release/roei10101/toolsentry?label=)](https://github.com/roei10101/toolsentry/releases/latest)\
A scanner for MCP tool definitions, from a file or a live server. It flags hidden instructions, invisible Unicode and
exfiltration wording, and pins reviewed tools so a later change is noticed. Runs as a CLI, a GitHub Action or a pre-commit hook.

**[injecteval](https://github.com/roei10101/injecteval)** · Python ·
[scenarios](https://injecteval.roeiduenyas.dev) ·
[![release](https://img.shields.io/github/v/release/roei10101/injecteval?label=)](https://github.com/roei10101/injecteval/releases/latest)\
A harness that measures indirect prompt injection by what the agent did, not by what a second model thinks of it.
I ran 910 trials on four small open models: none of the defenses I tried got close to zero, and the keyword filter also broke
ordinary tasks. [Read the results](https://github.com/roei10101/injecteval/blob/main/docs/results/2026-12-small-open-models.md).

**[promptgate](https://github.com/roei10101/promptgate)** · Go, standard library only ·
[playground](https://promptgate.roeiduenyas.dev) ·
[![release](https://img.shields.io/github/v/release/roei10101/promptgate?label=)](https://github.com/roei10101/promptgate/releases/latest)\
A gateway between applications and an LLM API. It blocks or redacts credentials before a prompt leaves the network, watches
responses for leaked system prompts, and gives each client its own key and rate limit.

## Open-source contributions

- **[securego/gosec #1881](https://github.com/securego/gosec/pull/1881)** (merged) - taint analysis now honors sanitizers called inside helper functions, which removed a G710 false positive
- **[anchore/syft #5773](https://github.com/anchore/syft/pull/5773)** (in review) - Dart cataloger reads exact SDK versions from `pubspec.lock`, so Flutter shows up in the SBOM again
- **[bridgecrewio/checkov #7984](https://github.com/bridgecrewio/checkov/pull/7984)** (in review) - CKV_AWS_71 accepts the `aws_redshift_logging` resource that AWS provider v6 uses instead of the removed `logging` block

## Tech

`Python` `Go` `Java` `FastAPI` `Spring Boot` `PostgreSQL` `Redis` `Docker` `GitHub Actions` `Linux` `Git`
