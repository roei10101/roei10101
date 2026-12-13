# Hi, I'm Roei 👋

**Software Engineering student at Afeka (Cyber & AI track) and AI Safety Evaluation Engineer.**

I design red-team evaluations for tool-using LLM agents - indirect prompt injection and private-data
disclosure - and I build full-stack, containerized systems with a focus on security and operations.

📍 Tel Aviv, Israel  ·  💼 [LinkedIn](https://www.linkedin.com/in/roei-duenyas)  ·  Open to student and junior roles in software, DevOps and AI security

## What I work on

- **AI security** - evaluation scenarios for LLM agents with seeded environments and automated graders; 20+ evaluation packages authored
- **Backend & full-stack** - Python / FastAPI, Java / Spring Boot, React, PostgreSQL
- **DevOps** - Docker, CI/CD with GitHub Actions, Kubernetes manifests, health checks and monitoring

## Projects

| Project | What it is | Stack | Try it |
| :--- | :--- | :--- | :--- |
| [**promptgate**](https://github.com/roei10101/promptgate) | Security gateway for LLM APIs: a reverse proxy that blocks or redacts credentials in prompts before they leave the network, with request IDs, access logs and fail-closed inspection | Go (standard library) · GitHub Actions · GoReleaser | [playground](https://promptgate-playground.vercel.app) |
| [**toolsentry**](https://github.com/roei10101/toolsentry) | Static scanner for MCP tool definitions: flags tool poisoning, hidden Unicode, credential-file references, exfiltration wording and tool shadowing, with SARIF output for code scanning | Go (standard library) · SARIF · GitHub Actions | [playground](https://toolsentry.vercel.app) |
| [**pqscan**](https://github.com/roei10101/pqscan) | Post-quantum readiness scanner: finds RSA, ECC, Diffie-Hellman and legacy crypto in code, TLS configs, certificates and SSH keys, and maps each finding to ML-KEM / ML-DSA replacements, with SARIF for code scanning | Go (standard library) · SARIF · GitHub Actions | [example](https://github.com/roei10101/pqscan/tree/main/examples/legacy-service) |
| [**injecteval**](https://github.com/roei10101/injecteval) | Harness for measuring indirect prompt injection against tool-using LLM agents: sandboxed tools, deterministic graders, pluggable defenses, HTML reports | Python · OpenAI-compatible APIs · pytest | [scenarios](https://injecteval.vercel.app) |

## Tech

`Python` `Go` `Java` `TypeScript` `React` `FastAPI` `Spring Boot` `PostgreSQL` `Docker` `Kubernetes` `GitHub Actions` `Linux` `Git`
