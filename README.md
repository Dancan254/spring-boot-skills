[![Spring Boot Skills. Your coding agent, taught to build Spring Boot 4 properly. 17 open source skills.](docs/images/banner.png)](#install)

<div align="center">

**17 skills that teach your coding agent to build Spring Boot 4 backends.**<br>
Works in Claude Code, Codex and Kimi Code. Ask for what you want, and the right skill steps in.

### [Install it →](#install)

[The skills](#the-skills) · [Use them](#use-them) · [Versions](#versions-you-can-trust) · [Changelog](CHANGELOG.md)

</div>

## The skills

![The 17 skills in six groups: start and upgrade, store and send data, build the API, add AI, test and watch it, and lock it down.](docs/images/skills.png)

### Start and upgrade

| Skill | What it does |
|---|---|
| [`spring-scaffold`](skills/spring-scaffold/SKILL.md) | Scaffold a convention-compliant Spring Boot 4 project (pom, feature slices, global exception handling, ProblemDetail, Testcontainers, Dockerfile, GitHub Actions CI, project `AGENTS.md`, README). |
| [`devops-scaffold`](skills/devops-scaffold/SKILL.md) | Add or update `Dockerfile`, `docker-compose.yml`, and GitHub Actions CI for an existing project. |
| [`legacy-migration`](skills/legacy-migration/SKILL.md) | Migrate Spring Boot 2.x/3.x apps to Boot 4.x — audit-first, OpenRewrite-led, one green build per hop (2.7 → 3.5 Jakarta jump → 4.0 Jackson 3 + modular starters → 4.1), with a symptom table for the changes that compile but break at runtime. |

### Store and send data

| Skill | What it does |
|---|---|
| [`spring-data-jpa`](skills/spring-data-jpa/SKILL.md) | Add JPA persistence — entities, repositories, auditing, Flyway migrations, and integration tests. |
| [`redis-setup`](skills/redis-setup/SKILL.md) | Add Redis caching and rate limiting — Jackson 3 JSON serialization, per-cache TTLs, graceful cache failure, Bucket4j rate limiting, and a test that proves the cache intercepts calls. |
| [`kafka-setup`](skills/kafka-setup/SKILL.md) | Add Kafka producers/consumers — Spring Kafka config, JSON events, DLT handling, and Testcontainers tests. |
| [`rabbitmq-setup`](skills/rabbitmq-setup/SKILL.md) | Add RabbitMQ producers/consumers — Spring AMQP config, JSON events, DLX handling, and Testcontainers tests. |

### Build the API

| Skill | What it does |
|---|---|
| [`api-design`](skills/api-design/SKILL.md) | Add OpenAPI/SpringDoc docs, API versioning, and consistent `ProblemDetail` error schemas. |
| [`http-resilience`](skills/http-resilience/SKILL.md) | Add resilient outbound HTTP — RestClient with explicit timeouts, Resilience4j circuit breaker and retry, and a test that proves the circuit fails fast. |

### Add AI

| Skill | What it does |
|---|---|
| [`spring-ai-chat`](skills/spring-ai-chat/SKILL.md) | Add LLM chat with Spring AI — ChatClient with system prompting, structured output to records, `@Tool` tool calling, Ollama or OpenAI. |
| [`spring-ai-rag`](skills/spring-ai-rag/SKILL.md) | Add a RAG pipeline with Spring AI — PgVector with Flyway-owned DDL and HNSW index, Tika ingestion with token-aware chunking, a retrieval advisor with a similarity floor, and an end-to-end proof that answers are grounded in ingested documents. |
| [`mcp-server`](skills/mcp-server/SKILL.md) | Expose a Spring Boot service as an MCP server — streamable HTTP transport, use-case-shaped `@McpTool` tools with description/validation/error discipline, honest read-only/destructive hints, endpoint security, and verification with a real MCP client. |

### Test and watch it

| Skill | What it does |
|---|---|
| [`spring-testing`](skills/spring-testing/SKILL.md) | Write and repair tests — Testcontainers 2.x setup, integration vs unit routing, and the Boot 4 test API (`@MockitoBean`, `MockMvcTester`, `RestTestClient`). |
| [`otel-setup`](skills/otel-setup/SKILL.md) | Wire OpenTelemetry end to end — OTLP export, the Logback appender Boot does not ship, a local Grafana LGTM backend, and a runbook that proves all three signals land. |

### Lock it down

| Skill | What it does |
|---|---|
| [`spring-security`](skills/spring-security/SKILL.md) | Add JWT resource-server security — config, claim mapping, method security, and tests. |
| [`security-hardening`](skills/security-hardening/SKILL.md) | Add DevSecOps hardening — OWASP dependency check, secrets scanning, container scanning, and SBOM. |
| [`pentest-audit`](skills/pentest-audit/SKILL.md) | Pentest a running app — OWASP ZAP DAST scans (baseline + API), manual probes for auth/JWT/IDOR/CORS/actuator/headers, and a findings report with fixes. |

**Build tool:** the skills are for Maven projects. `spring-testing` and `legacy-migration` also handle Gradle.

## Install

**Claude Code**

```text
/plugin marketplace add Dancan254/spring-boot-skills
/plugin install spring-boot-skills@dancan254
```

**Kimi Code**

```text
/plugins install https://github.com/Dancan254/spring-boot-skills
```

**Codex**, and copying the folders by hand: see [all the ways to install](docs/install.md).

## Use them

Say what you want in plain words. You rarely need a skill's name.

> Scaffold a new Spring Boot project called order-service that manages Orders and Customers.

`spring-scaffold` picks that up and builds the project.

## Versions you can trust

Every version the skills use, from Spring Boot to container images, is listed in [`VERSIONS.md`](VERSIONS.md). A check runs in CI and fails if any skill disagrees with that list.

Leave `testcontainers.version` and `opentelemetry.version` alone. Spring Boot manages them, so upgrade Boot instead.

## Does the right skill step in?

The repo tests that. Each skill has a case with a natural request, plus cases where no skill should answer. [How the evals work](docs/evals.md), and what a run costs.

## Contributing

Read [AGENTS.md](AGENTS.md) first. It covers how the skills are written and checked. To report a security problem, see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
