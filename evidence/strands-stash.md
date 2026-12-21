# Strands Stash — Evidence

- **Repo:** [strands-agents/stash](https://github.com/strands-agents/stash)
- **Stars:** 63 as of 2026-12-19
- **Language:** Rust *(with Python and TypeScript SDK packages under `integrations/`)*
- **License:** Apache-2.0
- **Created:** 2026-10-30
- **Description:** Filesystem-mounted stateful context workspace and local daemon — projects AgentCore Memory, Bedrock KBs, web search, MCP tools, and local Markdown notes into one directory with progressive disclosure.

Evidence is pinned to commit [`1ccb53d6`](https://github.com/strands-agents/stash/commit/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a). Uses system ID `strands-stash` to avoid colliding with `alash3al/stash` (`evidence/stash.md`).

---

## System Metadata

| Field | Value |
|-------|-------|
| **Deployment** | Local daemon + CLI / MCP (Linux, macOS, container, AgentCore Runtime) |
| **Storage** | Filesystem mount (Markdown/JSON) + pluggable backends (local notes, AgentCore Memory, Gateway, MCP, plugins) |
| **Integration** | MCP, CLI, hooks, skills, Python/TS SDK (`StrandsStash`) |
| **Single binary?** | Yes — prebuilt standalone Rust binary ([README.md:61–72](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/README.md#L61-L72)) |
| **Setup** | `npm install -g @strands-agents/stash` / `pipx install strands-stash` / `install.sh` |
| **Pricing** | Free (Apache-2.0; optional AWS/backend source costs) |
| **Storage unit** | Markdown/JSON files (notes, memory records, tool results) |

---

## Architecture

### Proxy ❌

### Web/TUI ❌
*(Note: `stash configure` is an interactive linear CLI prompt wizard via `cliclack`, not a visual browser or TUI memory viewer.)*

### Offline ✅
- Source: [README.md:100–101](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/README.md#L100-L101), [local-store.md:3–5](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/integrations/local-store.md#L3-L5), [crates/backends/local/src/lib.rs:49–89](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/backends/local/src/lib.rs#L49-L89) — Each mount includes a local store (`local/memories/` and `local/scratchpad/`) that works with no AWS account or internet connection; remote sources require network access.

### Multi-agent ✅
- Source: [harnesses.md:3–4](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/integrations/harnesses.md#L3-L4), [local-memory.md:33–34](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/capabilities/local-memory.md#L33-L34), [feedback-loops.md:3–5](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/capabilities/feedback-loops.md#L3-L5) — One mount serves multiple harnesses/agents simultaneously; subagents and later sessions share notes and writable memory sources.

### LLM providers (count: 0) ✅
- Source: [how-it-works.md:11–27](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/how-it-works.md#L11-L27), [Cargo.toml:1–48](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/Cargo.toml#L1-L48) — Stash makes zero direct LLM or embedding API calls; semantic search and extraction are delegated to configured remote sources such as Amazon Bedrock AgentCore Memory or custom plugins.

### Cache optimization ✅
- Source: [progressive-disclosure.md:16–64](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/capabilities/progressive-disclosure.md#L16-L64), [configuration.md:78–80](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/configuration.md#L78-L80), [strands.md:136–138](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/integrations/strands.md#L136-L138) — Writes full tool results/hits to disk with LRU byte-budgeted caching, compacts JSON into lossless tables when saving at least 300 characters, caps previews at 20,000 characters, and places static steering/digest in the cached portion of the system prompt in `StrandsStash`.

### Procedural memory ❌

### Sandboxed execution ❌
*(Note: sandboxing is delegated to a separate project, Strands Box — [box.md:3–7](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/integrations/box.md#L3-L7).)*

### Scheduled/autonomous ✅
- Source: [managed-workspace.md:7–17](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/capabilities/managed-workspace.md#L7-L17), [configuration.md:68–81](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/configuration.md#L68-L81), [mount.rs:1–4](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/stash-daemon/src/mount.rs#L1-L4), [refresh.rs:47](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/stash-core/src/index/refresh.rs#L47), [expiry.rs:47](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/stash-core/src/index/expiry.rs#L47) — Persistent background daemon owns mounts across restarts and runs autonomous interval-based record refresh, file expiry, LRU cache compaction, and asynchronous write-back queueing/retry.

### Privacy/encrypt ✅
- Source: [security.md:39–84](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/guides/security.md#L39-L84), [TELEMETRY.md:50–59](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/TELEMETRY.md#L50-L59) — Local-first single-tenant mount with `0444` read-only mounted files, `0700` user-only control socket, no plaintext secrets in config (`env`/`file` references only), sanitized child environment stripping AWS keys/tokens, and full telemetry opt-out via `stash usage-analytics disable` or `DO_NOT_TRACK=1`.

### Data export ✅
- Source: [overview.md:18–33](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/overview.md#L18-L33), [local-store.md:10–20](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/integrations/local-store.md#L10-L20), [note.rs:117–121](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/backends/local/src/note.rs#L117-L121) — All notes, hydrated records, and tool results are persisted directly as plain Markdown and JSON files in a standard filesystem directory.

---

## Data Model

### Entities ❌

### Actions ✅
- Source: [configuration.md:334–341](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/configuration.md#L334-L341), [agentcore-memory.md:96–100](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/sources/agentcore-memory.md#L96-L100) — Captures every tool request and result as structured `TOOL` JSON objects (`tool_use` with `name`/`input` and `tool_result` with `name`/`is_error`/`output`), plus call metadata under `_tools_results/`.

### Keywords/tags ❌

### Anticipated queries ❌

### Trigger rules ❌

### Domain tag ❌

### Task type ❌

### Context (why) ✅
- Source: [commands.md:887–898](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/commands.md#L887-L898), [local-memory.md:24–31](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/capabilities/local-memory.md#L24-L31), [episode.md.j2:4–11](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/backends/agentcore-memory/templates/episode.md.j2#L4-L11), [preference.md.j2:4–6](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/backends/agentcore-memory/templates/preference.md.j2#L4-L6) — Local notes enforce structured sections capturing `true when:`/`evidence:` for facts, `because <reason>` for decisions, and symptom-to-cause chains in `## Diagnosis`; AgentCore Memory templates render `## Context`, `## Intent`, and `## Justification`.

### Source attribution ❌

### Origin + trust ❌

### Emotional ❌

### Conflict surfacing ❌

### Layered memory ✅
- Source: [progressive-disclosure.md:16–35](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/capabilities/progressive-disclosure.md#L16-L35), [commands.md:623–633](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/commands.md#L623-L633), [memory.rs:37–41](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/stash-backend/src/memory.rs#L37-L41), [model.rs:77–84](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/backends/agentcore-memory/src/model.rs#L77-L84) — Multi-tier progressive disclosure from `_sources/` mount digest → rank-tiered previews/gists (1,200 / 150 / 100 chars) → full files on disk, plus AgentCore Memory `Base` episode vs `Reflection` hierarchy.

### Time-travel ❌

### Schema fields (count: 7) ✅
- Source: [memory.rs:23–47](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/stash-backend/src/memory.rs#L23-L47), [note.rs:27–100](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/backends/local/src/note.rs#L27-L100) — `MemoryEntry` defines 7 non-auto structured fields (`path`, `title`, `text`, `metadata`, `tier`, `terms`, `templates` — excluding `id`, `created_at`, `updated_at`); local `Note` adds `slug`, `body`, `session` and 4 validated section headings.

---

## Search & Retrieval

### Full-text ✅
- Source: [README.md:41–42](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/README.md#L41-L42), [attachment-modes.md:33](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/guides/attachment-modes.md#L33), [crates/backends/local/src/lib.rs:51–52](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/backends/local/src/lib.rs#L51-L52), [search.rs:247–252](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/stash-daemon/src/search.rs#L247-L252) — Plain-text Markdown/JSON mount built for local keyword/regex search via `grep`.

### Semantic/vector ✅
- Source: [agentcore-memory.md:65–88](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/sources/agentcore-memory.md#L65-L88), [commands.md:568–603](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/commands.md#L568-L603), [search.rs:154–188](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/stash-daemon/src/search.rs#L154-L188) — `stash search` and MCP `search` run semantic search across configured `agentcore-memory` namespaces, Bedrock KBs, AWS Context, and search-capable plugins, merging hits by score.

### Hybrid (BM25+Vec) ❌

### Deep (incl. thinking) ❌
*(Explicitly excludes thinking blocks: [configuration.md:335](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/configuration.md#L335).)*

### Code graph ❌

### Docs search ✅
- Source: [gateway.md:14–39](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/sources/gateway.md#L14-L39) — First-party `gateway.bedrock-knowledge-bases` searches ingested documents/runbooks with rank-tiered passage excerpts; `gateway.web-search` fetches cited pages as Markdown.

### Fact metadata query ❌

### Timeline view ❌

### Search modes (count: 3) ✅
- Source: [attachment-modes.md:30–38](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/guides/attachment-modes.md#L30-L38), [commands.md:568–603](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/commands.md#L568-L603), [gateway.md:14–56](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/sources/gateway.md#L14-L56) — Three distinct modes: local filesystem browse/`grep`/`jq`, scoped semantic/backend `stash search` (exact or subtree `*` paths), and agentic knowledge-graph retrieval via `gateway.aws-context` `AgenticRetrieve`.

### Data sources (count: 6) ✅
- Source: [configuration.md:156–164](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/configuration.md#L156-L164), [local-store.md:1–19](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/integrations/local-store.md#L1-L19) — Six mounted source types: local notes/scratchpad, AgentCore Memory, Bedrock Knowledge Bases, web search, AWS Context knowledge graphs, and MCP server tool results / custom plugins.

---

## Knowledge Lifecycle

### Decay/forgetting ✅
- Source: [managed-workspace.md:11–15](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/capabilities/managed-workspace.md#L11-L15), [configuration.md:79–80](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/configuration.md#L79-L80), [expiry.rs:47](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/stash-core/src/index/expiry.rs#L47), [eviction.rs:3](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/stash-core/src/index/eviction.rs#L3) — Automatic TTL expiry via `expiry_interval_seconds` and LRU eviction under `cache_max_bytes` informed by tracked agent file reads for mounted cache files; local notes and remote source retention do not auto-expire.

### Supersede/replace ❌

### Contradiction detection ❌

### Quarantine ❌

### Auto-resolution ❌

### Trust model ❌

### Explicit forget ✅
- Source: [commands.md:340–369](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/commands.md#L340-L369), [commands.md:905–922](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/commands.md#L905-L922) — `stash compact --older-than` / `--target-percent` evicts mounted files on demand; `stash delete NAME --remove-data` removes the mount, local notes, and scratchpad (remote source deletion stays with the backend).

---

## Extraction Pipeline

### Auto-extraction ✅
- Source: [feedback-loops.md:9–29](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/capabilities/feedback-loops.md#L9-L29), [local-store.md:59–64](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/integrations/local-store.md#L59-L64), [attachment-modes.md:92–104](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/guides/attachment-modes.md#L92-L104) — Hooks automatically queue every completed turn for write-back to AgentCore Memory strategies, and `[extraction]` hooks prompt the agent to extract structured notes after 45,000 tokens of new session text.

### Content-aware preprocessing ✅
- Source: [progressive-disclosure.md:16–64](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/capabilities/progressive-disclosure.md#L16-L64), [commands.md:623–633](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/commands.md#L623-L633), [summary.md.j2:1–10](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/backends/agentcore-memory/templates/summary.md.j2#L1-L10) — Lossless tabular JSON compaction, rank-tiered sentence excerption, HTML-to-Markdown web page fetching, and dedicated per-record-type templates for episodes, summaries, preferences, and reflections.

### Deduplication ❌

### Quality refinement ❌
*(Note: save-time schema validation enforces note headings and length in [note.rs:138–156](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/backends/local/src/note.rs#L138-L156), but there is no post-extraction confidence/contradiction refinement pass.)*

### Narrative generation ❌

### Clustering ❌

### Recurrence detection ❌

### Persona extraction ❌

---

## Platform Support

*(Note: Stash also ships first-class integrations for Kiro and the Strands Agents Python/TypeScript SDK — [harnesses.md:6–15](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/integrations/harnesses.md#L6-L15).)*

### Claude Code ✅
- Source: [harnesses.md:8](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/integrations/harnesses.md#L8), [harness.rs:6–12](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/stash-cli/src/harness.rs#L6-L12), [harness.rs:145–156](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/stash-cli/src/harness.rs#L145-L156) — `stash attach` installs hooks, `CLAUDE.md` steering, and the `stash` MCP server; repository also ships Claude Code agent skills.

### Codex ✅
- Source: [harnesses.md:9](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/docs/user/integrations/harnesses.md#L9), [harness.rs:7–11](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/stash-cli/src/harness.rs#L7-L11), [harness.rs:157–168](https://github.com/strands-agents/stash/blob/1ccb53d61b1955e6c4130576ff08e81b4ecfe69a/crates/stash-cli/src/harness.rs#L157-L168) — `stash attach` installs `.codex/hooks.json`, `AGENTS.md` steering, and the `.codex/config.toml` MCP server; repository also ships agent skills.

### OpenCode ❌

### Gemini CLI ❌

### Copilot ❌

### Cursor ❌

### Windsurf ❌

### OpenClaw ❌

### Hermes ❌

### pi/omp ❌

### Antigravity ❌

---

## Benchmarks

### LoCoMo ❌
- Score: —

### LongMemEval ❌
- Score: —

### PersonaMem ❌
- Score: —

### Token reduction ❌
- Score: — *(Tracks `stash.content.estimated_tokens_deferred` locally as an upper bound and ships `stash-run-eval`, but publishes no baseline percentage.)*

### Methodology open ❌
