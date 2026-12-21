<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./logo-light.svg">
    <img alt="Trackdock" src="./logo-dark.svg" width="56" height="56">
  </picture>
  <h1>Trackdock</h1>
  <p>
    <strong>Self-hosted product analytics, LLM observability, and AI crawler (GEO) tracking in a single Rust binary.</strong>
  </p>
  <p>
    <a href="https://trackdock.dev">Website</a> ·
    <a href="https://github.com/trackdock/trackdock">Core Repository</a> ·
    <a href="https://github.com/trackdock/trackdock/releases">Releases</a>
  </p>
</div>

---

### Why Trackdock

- **One binary, zero to scale**: Start with embedded SQLite (`L0`), then scale cleanly to PostgreSQL (`L1`), ClickHouse (`L2`), Redis (`L3`), and NATS JetStream (`L4`) without changing SDK code.
- **Full-stack analytics**: Real-time traffic, per-page sparklines & bounce/duration, funnels, retention cohorts, revenue attribution (Stripe & Polar webhooks), user profiles, alerts, public shares, and built-in **MCP** tools.
- **AI-native observability**: First-class LLM `$ai_generation` token/cost/latency tracking and verified AI crawler (GEO) & AI search attribution (`ChatGPT`, `Claude`, `Perplexity`, `Gemini`).
- **OpenPanel compatible**: Drop-in compatible ingest (`/track`, `/op1.js`) and migration tooling from OpenPanel.

### Quick Start

```bash
# Run locally with embedded SQLite (zero external dependencies)
docker run -p 3000:3000 -v trackdock-data:/data ghcr.io/trackdock/trackdock:latest
```

See the [deployment playbooks](https://github.com/trackdock/trackdock/tree/main/deploy) for L0–L4 Docker Compose stacks and native binaries.

### Repositories & SDKs

| Repository / Package | Ecosystem | Install |
| --- | --- | --- |
| [**trackdock/trackdock**](https://github.com/trackdock/trackdock) | Rust Server + Web UI + Monorepo | [Releases](https://github.com/trackdock/trackdock/releases) |
| **`@trackdock/web`** · `react` · `vue` · `solid` · `nextjs` · `node` · `react-native` · `desktop` | TypeScript / JS (npm) | `pnpm add @trackdock/web` |
| **`trackdock`** | Python (PyPI, zero deps) | `pip install trackdock` |
| [**trackdock/trackdock-go**](https://github.com/trackdock/trackdock-go) | Go Module (zero deps) | `go get github.com/trackdock/trackdock-go` |
| [**trackdock/trackdock-swift**](https://github.com/trackdock/trackdock-swift) | SwiftPM (iOS 15+ / macOS 12+) | `https://github.com/trackdock/trackdock-swift.git` |
| [**sdks/kotlin**](https://github.com/trackdock/trackdock/tree/main/sdks/kotlin) | Kotlin / Android | Gradle (`io.trackdock:trackdock`) |
