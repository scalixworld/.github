# Scalix Cloud

**Full-stack managed cloud platform built in Rust. One API key. One billing meter.**

> **Proprietary Platform · Public Developer Ecosystem**
> **Scalix Cloud is a proprietary, closed-source managed cloud platform** built and owned by **Scalix World Pvt Ltd** (India). Core platform infrastructure source code is closed-source. This GitHub organization hosts official public developer tooling — SDKs, Terraform provider, GitHub Action, starter templates, CLI packaging, MCP integrations, and the Scalix Marketplace catalog — open-sourced under MIT.

---

## Platform Services

- **ScalixNova (Database):** Serverless PostgreSQL (16 / 17 / 18) with per-tenant isolation, point-in-time recovery, and `pgvector`.
- **Scalix Run & Build (Containers):** Managed container workloads with zero-Dockerfile runtime auto-detection, automated Git-triggered CI/CD, automatic HTTPS, and scale-to-zero.
- **Scalix Functions:** Serverless Node.js and Python functions.
- **Scalix Computers & Sandboxes:** Persistent Linux machines and isolated microVM sandboxes.
- **Scalix AI:** Managed multi-vendor AI model catalog served through an OpenAI-compatible API (`https://api.scalix.world/v1`) with unified metering.
- **Storage, KV, Events, Cron & Auth:** S3-compatible object storage, key-value store, pub/sub events, cron schedules, project-scoped IAM / OAuth / RBAC, and audit logs.
- **Agent-Native MCP (50 tools):** Single remote Streamable HTTP MCP endpoint (`https://api.scalix.world/v1/mcp`, `world.scalix/cloud`) so AI agents and coding assistants operate the full platform programmatically.
- **Developer Suite:** Scalix Desktop / Crew, Scalix Coder, Scalix IDE, and the [Scalix Marketplace](https://github.com/scalixworld/scalix-marketplace) ([catalog API](https://scalix.world/agent-catalog/listings)).

---

## Public Developer Repositories

| Repository | Purpose | Registry / Install | License |
|---|---|---|---|
| [`scalix-world-sdk`](https://github.com/scalixworld/scalix-world-sdk) | Official TypeScript, Python, Rust & Auth SDKs | npm `@scalix-world/sdk` · PyPI `scalix-sdk` · [crates.io `scalix-sdk`](https://crates.io/crates/scalix-sdk) | MIT |
| [`terraform-provider-scalix`](https://github.com/scalixworld/terraform-provider-scalix) | Official Terraform provider (7 resources, 2 data sources) | [Terraform Registry `scalixworld/scalix`](https://registry.terraform.io/providers/scalixworld/scalix/latest) | MIT |
| [`deploy-action`](https://github.com/scalixworld/deploy-action) | Official GitHub Action for Scalix Build, Run & Functions | [GitHub Marketplace `scalixworld/deploy-action@v1`](https://github.com/marketplace/actions/deploy-to-scalix-cloud) | MIT |
| [`examples`](https://github.com/scalixworld/examples) | 17 starter templates (FastAPI, Next.js, Django, Go, Rust, Ruby, PHP, Java, .NET, Elixir, Bun, Astro, Hono, Express, Flask, Static, Docker) + Gemini MCP notebook | `scalix-cloud deploy` | MIT |
| [`scalix-cloud-mcp`](https://github.com/scalixworld/scalix-cloud-mcp) | Official MCP server plugin manifests & agent skills for `https://api.scalix.world/v1/mcp` | Official MCP Registry `world.scalix/cloud` · npm `@scalix-world/scalix-cloud-mcp` | MIT |
| [`scalix-cloud-cli`](https://github.com/scalixworld/scalix-cloud-cli) | Prebuilt binary distribution for the `scalix-cloud` CLI | `npm install -g scalix-cloud` | MIT |
| [`scalix-marketplace`](https://github.com/scalixworld/scalix-marketplace) | Static Git-backed catalog of MCP servers, skills, rules, and subagents | [Catalog API](https://scalix.world/agent-catalog/listings) | MIT |
| [`homebrew-tap`](https://github.com/scalixworld/homebrew-tap) | Homebrew formula for `scalix-cloud` CLI | `brew install scalixworld/tap/scalix-cloud` | MIT |
| [`scoop-bucket`](https://github.com/scalixworld/scoop-bucket) | Scoop manifest for `scalix-cloud` CLI on Windows | `scoop install scalix/scalix-cloud` | MIT |

---

## Links & Trust

| Resource | URL / Contact |
|---|---|
| Website | [scalix.world](https://scalix.world) |
| Console | [console.scalix.world](https://console.scalix.world) |
| Docs | [docs.scalix.world](https://docs.scalix.world) · [`llms-full.txt`](https://docs.scalix.world/llms-full.txt) |
| Terraform Registry | [registry.terraform.io/providers/scalixworld/scalix](https://registry.terraform.io/providers/scalixworld/scalix/latest) |
| Rust Crate | [crates.io/crates/scalix-sdk](https://crates.io/crates/scalix-sdk) |
| GitHub Action | [Deploy to Scalix Cloud](https://github.com/marketplace/actions/deploy-to-scalix-cloud) |
| MCP Endpoint | [`https://api.scalix.world/v1/mcp`](https://api.scalix.world/v1/mcp) |
| Legal & Policies | [Terms](https://scalix.world/terms) · [Privacy](https://scalix.world/privacy) · [Security](https://scalix.world/security) |
| Subprocessors | [scalix.world/subprocessors](https://scalix.world/subprocessors) |
| Security | [`security@scalix.world`](mailto:security@scalix.world) · [security.txt](https://scalix.world/.well-known/security.txt) |
| Discord | [discord.gg/Ktq9qvpzBM](https://discord.gg/Ktq9qvpzBM) |
| X | [@Scalix_World](https://x.com/Scalix_World) |
| LinkedIn | [linkedin.com/company/scalix-world](https://www.linkedin.com/company/scalix-world) |

---

<sub>© 2026 Scalix World Pvt Ltd (India, CIN: U72100KL2026PTC102006).</sub>
