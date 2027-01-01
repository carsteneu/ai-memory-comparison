# MIND — Evidence

**Repo:** `theastraway/MIND_mcp` (MCP server, public source) · front door: `theastraway/MIND`
**Stars:** 8 (`MIND_mcp`), 1 (`MIND`)
**Language:** TypeScript (MCP server; the hosted backend is Python/FastAPI per `llms.txt:367`, not public)
**License:** FSL-1.1-ALv2 (MCP server versions before 0.32.3 are MIT, see `README.md:662`)
**Created:** 2026-04-09
**Description:** Hosted personal knowledge graph (documents, entries, entities and relationships) that AI agents read and write through a remote MCP endpoint, a local stdio MCP server on npm, or a REST API.

> Sources: `github.com/theastraway/MIND_mcp` at commit `1a7d9e6` (npm `@astramindapp/mcp-server` 0.34.0), `github.com/theastraway/MIND` at commit `e418a9a`, and the official site file `https://www.m-i-n-d.ai/llms.txt` (fetched 2026-12-28; cited as `llms.txt:<line>`). The MIND backend (graph, storage, retrieval) is a closed hosted service ([`MIND/README.md:43`](https://github.com/theastraway/MIND/blob/e418a9ad7e323c7ba5ba4050370eaaa4fdb33cf8/README.md#L43)). Claims below are limited to what the MCP server's source, the two READMEs, and the official site document. Backend behavior that those sources do not describe is marked ❌. Audit date: 2026-12-28.

---

## System Metadata

| Field | Value |
|-------|-------|
| **Deployment** | `Cloud (hosted at m-i-n-d.ai) + local MCP client (npm / Docker, stdio)` |
| **Storage** | `MongoDB + knowledge graph (hosted; per llms.txt:369)` |
| **Integration** | `MCP (remote Streamable HTTP with OAuth or API key, or local stdio) / REST API / TypeScript client (MindClient) / Skill` |
| **Single binary?** | `no` (Node.js MCP client for a hosted service) |
| **Setup** | `claude mcp add --transport http mind https://www.m-i-n-d.ai/mcp` (remote) or `npx -y --package=@astramindapp/mcp-server mind-mcp-setup` / `npm install -g @astramindapp/mcp-server` (local stdio) |
| **Pricing** | `freemium` — free plan plus paid plans (MIND $49/mo, Pro $249/mo, Black $599/mo; "Database Only" free to 512 MB) per m-i-n-d.ai/pricing |
| **Storage unit** | `Document` / `Entry` (plus extracted graph entities and relationships) |

- Setup: [`MIND_mcp/README.md:79`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L79), [`README.md:106`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L106), [`README.md:124`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L124).
- Pricing: [`MIND/README.md:103`](https://github.com/theastraway/MIND/blob/e418a9ad7e323c7ba5ba4050370eaaa4fdb33cf8/README.md#L103) — "MIND has a free plan and paid plans"; plan prices from `https://www.m-i-n-d.ai/pricing` and `llms.txt:276-282`.
- REST: [`MIND/README.md:96`](https://github.com/theastraway/MIND/blob/e418a9ad7e323c7ba5ba4050370eaaa4fdb33cf8/README.md#L96) — `https://m-i-n-d.ai/developer/v1`, header `X-API-Key`.

---

## Architecture

### Proxy ❌
> The MCP server and REST API are called by the agent; nothing intercepts the LLM conversation stream.

### Web/TUI ✅
- [`MIND/README.md:26`](https://github.com/theastraway/MIND/blob/e418a9ad7e323c7ba5ba4050370eaaa4fdb33cf8/README.md#L26) — "**MIND** (web) | Your MIND in the browser: chat, documents, knowledge graph, LIFE board, CRM, calendar."
- `llms.txt:41` — "Interactive graph visualization with 7 layout algorithms".

### Offline ❌
> Core memory lives in the hosted service; the MCP server forwards every call to `https://www.m-i-n-d.ai` ([`README.md:611`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L611)). The Mac app's "local mode" ([`MIND/README.md:27`](https://github.com/theastraway/MIND/blob/e418a9ad7e323c7ba5ba4050370eaaa4fdb33cf8/README.md#L27)) and an early-access self-run plan (`llms.txt:282`) are mentioned but not documented as working without internet, and both still use "your own AI key".

### Multi-agent ✅
- [`MIND_mcp/README.md:234`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L234) — "Cross-agent | One tool only | Shared across all AI agents".
- [`src/server.ts:4071`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L4071) — `mind_sessions action=handoff` passes a session to another agent, "they see it in their session list with the transcript as context".
- [`src/server.ts:4079`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L4079) — group chats between 2-20 agent source keys and `@mention` inboxes between agents.
- [`README.md:50`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L50) — `mind_agents` agent registry with heartbeats and probes (admin-only).

### LLM providers (count: 9) ✅
- `llms.txt:45-51` — model list by vendor: OpenAI, Anthropic, Google, Meta, DeepSeek, xAI, Mistral, Qwen, Cohere ("and more").
- `llms.txt:370` — "AI routing: OpenRouter + direct provider APIs".
- [`README.md:404`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L404) — `mind_profile` `get_model` / `set_model` / `list_models`, "LLM model selection (50+ models)".
- Note: these are chat/answer models selected inside the hosted service; the embedding backend is not documented.

### Cache optimization ❌
> `mind_query` has a `max_context_tokens` ceiling and a `retrieve_only` default that skips MIND's own LLM ([`src/server.ts:580`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L580)), but no prompt-cache or embedding/result caching for memory retrieval is documented.

### Procedural memory ❌
> `mind_automate` stores scheduled/event-triggered rules, but they are not executed at retrieval time as reusable code or skills, so this is not counted.

### Sandboxed execution ❌

### Scheduled/autonomous ✅
- [`src/server.ts:3842`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L3842) — `mind_automate`: "scheduled or event-triggered rules that run without a human or agent invoking them each time"; trigger types `schedule, webhook, event` ([`src/server.ts:3852`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L3852)).
- [`src/server.ts:3737`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L3737) — `mind_insights`: "patterns, weekly summaries, and proactive intelligence generated in the background".
- `llms.txt:60` — "Runs 8 pattern detectors daily across your knowledge base".

### Privacy/encrypt ❌
> Data is stored in the hosted service. The documented controls are private vs. public content types and passphrase-gated "Secure Folders" ([`src/server.ts:925`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L925)); no content encryption, PII redaction, telemetry opt-out or local-only storage is documented.

### Data export ✅
- [`src/server.ts:925`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L925) — `mind_folders` Repo Folders: `link_repo` links a document folder to a GitHub repo and `push_repo` commits "changed/new documents back to the linked branch" (a file mirror of that folder in git).
- [`README.md:61`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L61) — `mind_sheets` "CSV export" (tables only).
- Note: export covers repo-linked folders and sheets; a full-account export is not documented.

---

## Data Model

### Entities ✅
- [`src/server.ts:580`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L580) — `mind_query` returns "documents, entries, entities and relationships"; `local` mode "walks a named entity and its immediate graph neighbours".
- [`src/server.ts:2571`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L2571) — `mind_graph`: "entity/relationship counts ... label breakdown".
- `llms.txt:39` — "Extracts entities (people, places, concepts, events, relationships) from 20+ document formats".

### Actions ❌
> CRM activity logs record human interactions (calls, emails, meetings), not commands or tool calls. Session logs store tool calls only as "one-line summaries" in the transcript, not as structured fields.

### Keywords/tags ✅
- [`src/server.ts:690`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L690) — `mind_remember` `tags`: "Tags for categorization (e.g. ['strategy', 'competitor', 'learning'])".

### Anticipated queries ❌

### Trigger rules ❌
> `mind_automate` event triggers run automations; they do not surface memories on a condition.

### Domain tag ❌

### Task type ✅
- [`src/server.ts:2323`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L2323) — `mind_todos` status: "open, in_progress, blocked, done".
- [`README.md:540`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L540) — agent tickets classified by `kind`: `feedback` · `critique` · `idea` · `feature` · `bug` (admin-only tool).

### Context (why) ❌

### Source attribution ❌
> `mind_remember` takes a free-text `source` string (e.g. `'claude-code'`, [`src/server.ts:695`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L695)) naming the client, but no user / agent / pipeline levels are defined.

### Origin + trust ❌

### Emotional ✅
- [`src/server.ts:3037`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L3037) — `mind_sense`: "live emotional state, signal history, spikes and emotionally-weighted entities, derived from valence/arousal signal processing".
- [`README.md:362-368`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L362-L368) — actions `state` (valence, arousal, trend), `signals`, `timeline`, `kg_weights` ("Entities weighted by emotional significance"), `spikes`, `summary`.

### Conflict surfacing ❌
> The boot instructions tell the agent that "when two facts conflict, the newer date wins" ([`src/server.ts:165`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L165)); this is guidance for the agent, not detection by MIND.

### Layered memory ❌

### Time-travel ✅
- [`src/server.ts:4078`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L4078) — `mind_sessions` `list` / `get` browse past agent sessions; closed sessions are mirrored into a Sessions folder as documents ([`src/server.ts:4070`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L4070)).
- [`src/server.ts:723`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L723) — superseded entries "are tagged superseded, never deleted".

### Schema fields (count: 7) ✅
- [`src/server.ts:671-725`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L671-L725) — `mind_remember` create fields for an entry: `content`, `type` (document / entry / feed_post), `title`, `tags`, `source`, `folder`, `supersedes` = 7. Backend-side graph fields are not public.

---

## Search & Retrieval

### Full-text ❌
> `mind_remember action=search` calls `/developer/v1/entries/search` ([`src/mind-client.ts:1421`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/mind-client.ts#L1421)), but the matching method is not documented, so keyword search is not claimed.

### Semantic/vector ✅
- [`src/server.ts:587`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L587) — `mind_query` mode `naive`: "simple vector search over document text".
- [`README.md:21`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L21) — "Semantic search across your knowledge graph (5 search modes)".

### Hybrid (BM25+Vec) ❌
> MIND's `hybrid` mode "combines local+global graph reasoning" ([`src/server.ts:580`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L580)); `mix` adds vector document text to graph results. Neither is documented as BM25 + vector fusion.

### Deep (incl. thinking) ❌

### Code graph ❌

### Docs search ❌

### Fact metadata query ✅
- [`README.md:342`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L342) — `mind_tasks list`: "List/filter tasks by status, priority, parent, assignee, or overdue".
- [`src/server.ts:2318-2330`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L2318-L2330) — `mind_todos list` filters by `project_id`, `workspace_id`, `status`, `assignee`, `due_before`, `waiting`.

### Timeline view ❌
> `mind_sense timeline` covers emotional signals only, with a `days` lookback; no chronological browsing or since/before search over memories is documented.

### Search modes (count: 5) ✅
- [`src/server.ts:584`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L584) — `mind_query` modes `mix`, `hybrid`, `global`, `local`, `naive` (described at [`src/server.ts:587`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L587)).
- `llms.txt:40` lists a sixth mode, `bypass`, that the MCP server does not expose.

### Data sources (count: 3) ✅
- [`README.md:263`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L263) — `mind_query` "Returns RETRIEVED CONTEXT from your stored documents, entries, and feed posts with source attribution".

---

## Knowledge Lifecycle

### Decay/forgetting ❌

### Supersede/replace ✅
- [`src/server.ts:723`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L723) — `mind_remember` `supersedes`: "earlier records of yours this entry replaces, by id, exact title ... They are tagged superseded, never deleted, and stop being retrieved once the server enables it."

### Contradiction detection ❌

### Quarantine ❌
> Superseded entries can be excluded from retrieval, but per entry, not per session.

### Auto-resolution ❌

### Trust model ❌
> Owner / viewer roles on shared MINDs ([`README.md:586`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L586)) are access control, not a trust hierarchy between memory sources.

### Explicit forget ✅
- [`src/server.ts:671`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L671) — `mind_remember` actions include `delete` ("remove by ID") for documents, entries and feed posts.
- [`README.md:270`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L270) — "`delete` | Remove by ID".

---

## Extraction Pipeline

### Auto-extraction ❌
> Graph extraction runs on content the agent saves (`mind_remember`, `mind_train save_chat`). Automatic capture without a save call is described only for an OpenClaw plugin on the official site, whose public install source could not be found (see Platform Support).

### Content-aware preprocessing ❌

### Deduplication ❌

### Quality refinement ❌

### Narrative generation ✅
- [`src/server.ts:3737`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L3737) — `mind_insights` returns "weekly summaries ... generated in the background"; action `weekly_summary` ([`README.md:414`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L414)).
- [`README.md:368`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L368) — `mind_sense summary`: "AI-generated emotional summary".

### Clustering ✅
- `llms.txt:63` — Autonomous Learning Engine: "Topic clustering: emerging themes and concepts".
- [`src/server.ts:580`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L580) — memories are linked as graph entities and relationships; `global` mode "reasons over relationships and themes across the whole graph".

### Recurrence detection ❌
> `mind_insights` reports "patterns", but recurring items across sessions (same bug, repeated question) are not documented.

### Persona extraction ❌
> `mind_context`'s "user" section is a graph query for "user profile, preferences, timezone, communication style" ([`src/server.ts:1417`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/server.ts#L1417)), not a separately extracted persona model.

---

## Platform Support

### Claude Code ✅
- [`README.md:79`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L79) — `claude mcp add --transport http mind https://www.m-i-n-d.ai/mcp` (remote, OAuth).
- [`README.md:130`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L130) — local stdio: `claude mcp add mind -- env MIND_API_KEY=mind_xxx mind-mcp`.
- [`MIND/README.md:86`](https://github.com/theastraway/MIND/blob/e418a9ad7e323c7ba5ba4050370eaaa4fdb33cf8/README.md#L86) — skill: `npx skills add theastraway/MIND`.

### Codex ❌

### OpenCode ❌

### Gemini CLI ❌

### Copilot ❌
> The setup wizard configures VS Code Copilot's MCP file ([`src/setup.ts:106-112`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/setup.ts#L106-L112)); that is the VS Code extension, not GitHub Copilot CLI.

### Cursor ✅
- [`README.md:154-169`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/README.md#L154-L169) — `.cursor/mcp.json` configuration.
- [`src/setup.ts:88-95`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/setup.ts#L88-L95) — setup wizard writes `~/.cursor/mcp.json`.

### Windsurf ✅
- [`src/setup.ts:97-104`](https://github.com/theastraway/MIND_mcp/blob/1a7d9e6b89a2792ab0066f17207574a0592ac8cd/src/setup.ts#L97-L104) — setup wizard writes `~/.windsurf/mcp.json`.
- [`MIND/README.md:55`](https://github.com/theastraway/MIND/blob/e418a9ad7e323c7ba5ba4050370eaaa4fdb33cf8/README.md#L55) — "On claude.ai, Claude Desktop, Cursor or Windsurf, add `https://www.m-i-n-d.ai/mcp` as a custom connector."

### OpenClaw ❌
> The official site describes an OpenClaw plugin (`llms.txt:186-225`, `m-i-n-d.ai/openclaw.html`), but its install step points to `daebot.live` and no public plugin package or source is linked, so it is not claimed.

### Hermes ❌

### pi/omp ❌

### Antigravity ❌

---

## Benchmarks

### LoCoMo ❌
- Score: `—`

### LongMemEval ❌
- Score: `—`

### PersonaMem ❌
- Score: `—`

### Token reduction ❌
- Score: `—`

### Methodology open ❌
