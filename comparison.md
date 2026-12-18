# AI Memory Systems — Feature-Level Comparison

> **Open-source fact table.** Every claim links to public README, docs, or source.
> Corrections via PR welcome. No affiliation with any listed project.

**Last updated:** 2026-12-18  
**Systems:** 88  
**Live:** [carsteneu.github.io/ai-memory-comparison](https://carsteneu.github.io/ai-memory-comparison/)

---

## Systems Overview

| System | Stars | Lang | License | Created | Description |
|---|---:|---|---|---|---|
| [Artesian](https://github.com/aquifer-labs/artesian) | ? | Rust | Apache-2.0 | 2026-06-13 | Local-first ACC memory controller — bounded committed context with admission audit log, 7 search modes, transactional multi-writer |
| [slowave](https://github.com/mrsalty/slowave) | 1 | Python | AGPL-3.0 | 2026-06-08 | Zero-LLM shared local memory layer — one private memory across Claude Code, Cursor, Cline, Windsurf |
| [context-keeper](https://github.com/jarmstrong158/context-keeper) | 1 | Python | MIT | 2026-04-01 | MCP server for project memory — schema-enforced decisions, constraints and pipelines with the rationale behind them, supersession history, and a reproducible retrieval benchmark |
| [Hyperconsciousness](https://github.com/louis030195/hyperconsciousness) | 2 | Rust | MIT | 2026-09-14 | Developer-alpha encrypted, append-only knowledge store — Rust CLI, MCP/HTTP access, device sync, scoped expiring grants, zero LLM dependency |
| [Somnigraph](https://github.com/AlexisOlson/somnigraph) | 3 | Python | Apache-2.0 + CC | 2026-03-07 | Research-driven persistent memory — SQLite+vec+FTS5 hybrid retrieval, LightGBM reranker, biological decay, NREM/REM sleep consolidation |
| [MarsNMe](https://github.com/marsmanleo/MarsNMe) | 7 | JavaScript | MIT | 2026-03 | MCP memory gateway, own Supabase, TTL decay, supersede chains, 5+ platforms |
| [memspec](https://github.com/siimvene/memspec) | 7 | TypeScript | MIT | 2026-04 | Git-backed project memory for AI coding agents — Markdown canonical, SQLite FTS5 derived index, optional embeddings |
| [gitmem](https://github.com/gitmem-dev/gitmem) | 9 | TypeScript | MIT | 2026-04 | MCP server, BM25+semantic, 17 schema fields, keywords, local-first |
| [Midas](https://github.com/vornicx/Midas) | 14 | Python + TS | Apache 2.0 | 2026-06-04 | Local governed memory + trust plane — source-traceable recall, action guard, conflicts/time-travel, $0 default ingest |
| [mnemos](https://github.com/arhuman/mnemos) | 14 | Go | MIT | 2026-06-29 | Local cited memory for AI agents — single Go binary indexing Markdown/docs/code into SQLite FTS5 + optional embeddings, served over MCP |
| [Engram Alpha](https://github.com/techtheist/engram) | 18 | Rust | MIT | 2026-07-03 | Typed graph memory for coding agents — 8 node types, 7 edge types, SQLite+vec+FTS5, IDE plugins, browser UI |
| [Fullerenes](https://github.com/codebreaker77/Fullerenes) | 23 | TypeScript | MIT | 2026-04-25 | Zero-LLM Tree-sitter code graph, blast radius analysis, 64% SWE-bench token reduction |
| [VIR](https://github.com/djolex999/vir) | 24 | TypeScript | MIT | 2026-04 | Obsidian-native LLM Wiki: retroactive Claude Code session distillation, MCP+CLI daemon, confidence-scored markdown notes |
| [fidelis](https://github.com/hermes-labs-ai/fidelis) | 26 | Python | Apache-2.0 | 2026-03 | Non-LLM agent memory, BM25 + rerank, 83.2% R@1 on LongMemEval-S, depends on mem0 |
| [Noosphere](https://github.com/SweetSophia/noosphere) | 26 | TypeScript | Apache-2.0 | 2026-04-11 | Universal wiki + memory layer, multi-provider recall orchestration, conflict resolution, promotion pipeline, Obsidian sync |
| [Kage](https://github.com/kage-core/Kage) | 32 | TypeScript | GPL-3.0-only | 2026-05 | Verified memory for coding agents — every memory is checked against the code it cites |
| [Continuity v2](https://github.com/Haustorium12/continuity-v2) | 35 | Python | MIT | 2026-04 | SSE proxy for Claude Code, FTS5+ANN search, compaction hooks, thread recall via BFS graph |
| [YesMem](https://github.com/carsteneu/yesmem) | 48 | Go | Apache 2.0 | 2026-04-09 | Project continuity layer with deepest data model and proxy collapse |
| [LWC](https://github.com/JanYork/llm-wiki-cli) | 52 | Rust | Apache-2.0 | 2026-07-29 | Agent-driven proactive memory CLI that maintains persistent, source-grounded Wiki knowledge across sessions |
| [pond](https://github.com/tenequm/pond) | 58 | Rust | Apache-2.0 | 2026-05-07 | Lossless session archive and search for AI agents — Lance storage, local embeddings, every session from every client in one pond |
| [Origin](https://github.com/7xuanlu/origin) | 64 | Rust | Apache 2.0 | 2026-04-19 | Local-first Rust daemon with git-versioned memories, distilled wiki pages, and knowledge graph |
| [CommonGround](https://github.com/Intelligent-Internet/CommonGround) | 153 | TypeScript | MIT | 2025-11 | Shared agent workspace: collaborative memory, pub/sub events, agent directory |
| [Mengram](https://github.com/alibaizhanov/mengram) | 192 | Python | Apache 2.0 | 2026-02-10 | 3-tier memory (semantic/episodic/procedural), 30 MCP tools, experience-driven procedure evolution |
| [ClawMem](https://github.com/yoloshii/ClawMem) | 215 | TypeScript | MIT | 2026-02-06 | On-device, hybrid BM25+vector+RRF+cross-encoder, 5+ search modes, conflict detection |
| [omega-memory](https://github.com/omega-memory/omega-memory) | 233 | Python | MIT | 2026-01 | 28-tool multi-agent memory, 5 search modes, all lifecycle features, LongMemEval 76.8% |
| [MoltBrain](https://github.com/nhevers/MoltBrain) | 252 | TypeScript | ? | 2026-01-26 | Long-term memory, MoltBook multi-agent, web viewer, ChromaDB |
| [ArcRift](https://github.com/Eshaan-Nair/ArcRift) | 252 | TypeScript | MIT | 2026-04-21 | Tauri desktop app + Chrome ext + MCP, hybrid search, KG extraction, codebase indexing |
| [YourMemory](https://github.com/sachitrafa/YourMemory) | 265 | Python | CC BY-NC 4.0 | 2026-03-02 | Self-hosted MCP server, Ebbinghaus forgetting, NER+graph, LoCoMo 59%/LongMemEval 89.4% |
| [Jumbo](https://github.com/jumbocontext/jumbo.cli) | 270 | TypeScript | AGPL-3.0 | 2025-12-05 | Goal-driven memory system that serves the right context at the right time |
| [icarus](https://github.com/esaradev/icarus-memory-infra) | 289 | Python | MIT | 2026-03-24 | Provenance, rollback, 3-layer: working+session+wiki, 23 schema fields |
| [MemLayer](https://github.com/divagr18/memlayer) | 308 | Python | MIT | 2025-11-16 | 3-line LTM for any LLM: hybrid vector+graph, 3 speed tiers, salience gating, offline mode |
| [Memory Palace](https://github.com/AGI-is-going-to-arrive/Memory-Palace) | 319 | Python | MIT | 2026-02-19 | Forgetting engine, snapshot rollback, intent-aware search, 4 maintenance engines |
| [Statewave](https://github.com/smaramwbc/statewave) | 322 | Python | Apache-2.0 | 2026-04-24 | Memory runtime that compiles raw episodes into typed, provenance-tagged memories and assembles deterministic, token-bounded context bundles — instead of query-time retrieval |
| [AIPass](https://github.com/AIOSAI/AIPass) | 323 | Python | MIT | 2026-02 | CLI-native agent workspace, ChromaDB, auto-rollover, no delete |
| [shodh-memory](https://github.com/varun29ankuS/shodh-memory) | 335 | Rust | ? | 2025-12-03 | Cognitive: learns from use, forgets irrelevant, TinyBERT NER, RichContext |
| [ClickHouse Loom](https://github.com/ClickHouse/loom) | 338 | Python | Apache-2.0 | 2026-10-08 | Self-hosted shared memory, cited document search, and a structural code index for coding agents |
| [memorix](https://github.com/memorix-ai/memorix) | 433 | Python | Apache 2.0 | 2026-02-14 | Generic vector-store SDK wrapping FAISS/Qdrant — NOT agent memory |
| [TeleMem](https://github.com/Tele-AI/TeleMem) | 461 | Python | MIT | 2026-05 | Mem0 drop-in replacement: semantic dedup, multimodal video, multi-user |
| [Octopoda-OS](https://github.com/RyjoxTechnologies/Octopoda-OS) | 486 | Python | MIT | 2026-04-02 | Memory OS: loop detection, agent messaging, crash recovery, 29 MCP tools |
| [Caura](https://github.com/caura-ai/caura) | 487 | Python | Apache-2.0 | 2026-04-27 | Governed shared memory for multi-tenant, multi-agent AI fleets — LLM-enriched memories with visibility scopes, trust tiers, keystone policies, auto-extracted knowledge graph, exposed over MCP and REST |
| [MemoMind](https://github.com/24kchengYe/MemoMind) | 593 | Python | ? | 2026-03-15 | GPU-accelerated, 4-way hybrid retrieval, 4600+ entities, web dashboard |
| [memoir](https://github.com/zhangfengcdt/memoir) | 656 | Python | Apache-2.0 | 2025-08 | Git-like branch/commit/merge memory, visual explorer, Claude+Codex plugins |
| [vestige](https://github.com/samvallad33/vestige) | 666 | Rust | AGPL-3.0 | 2026-01-25 | Local-first cognitive memory for AI agents — FSRS-6 decay, prediction-error-gated ingest, MCP-native, single Rust binary with embedded dashboard |
| [second-brain](https://github.com/rahilp/second-brain-cloudflare) | 746 | TypeScript | MIT | 2026-05-17 | Serverless Cloudflare memory, time-decay reranking, smart merge LLM, one-click deploy |
| [Memora](https://github.com/agentic-box/memora) | 756 | Python | MIT | 2025-11-11 | MCP memory: hybrid RRF, auto-hierarchy, LLM dedup, live graph UI, event-driven multi-agent |
| [stash](https://github.com/alash3al/stash) | 773 | Go | Apache 2.0 | 2026-04-24 | Go binary, 8-stage consolidation pipeline, causal link + hypothesis engine |
| [Wax](https://github.com/christopherkarani/Wax) | 815 | Swift | Apache 2.0 | 2026-01-20 | Swift/Metal, Apple Silicon, single-file, sub-ms RAG, EAV entities, hybrid FTS+HNSW |
| [context-infra](https://github.com/grapeot/context-infrastructure) | 908 | Python | MIT | 2026-03-16 | Memory + rules + skills + scheduled observations |
| [mem9](https://github.com/mem9-ai/mem9) | 1237 | TypeScript | Apache 2.0 | 2026-01 | TiDB Cloud backed, hybrid search, multi-agent spaces, conflict resolution, 6 platforms |
| [LightMem](https://github.com/zjunlp/LightMem) | 1238 | Python | MIT | 2025-05 | ICLR 2026: lightweight memory-augmented generation with adaptive gating |
| [token-savior](https://github.com/Mibayy/token-savior) | 1250 | Python | MIT | 2026-03-30 | FTS5+vector hybrid RRF, Tree-sitter code graph, Thompson-sampled persona lattice |
| [nocturne](https://github.com/Dataojitori/nocturne_memory) | 1453 | Python | MIT | 2025-12-25 | Rollbackable, visual LTM for MCP agents, no vector RAG, 9 MCP clients |
| [LangMem](https://github.com/langchain-ai/langmem) | 1825 | Python | MIT | 2025-02 | LangChain memory toolkit — library only, no CLI/plugin, requires API keys |
| [mcp-memory-service](https://github.com/doobidoo/mcp-memory-service) | 1928 | Python | Apache 2.0 | 2024-12-26 | Persistent memory for AI agent pipelines, REST API + MCP + knowledge graph + auto-consolidation |
| [deja-vu](https://github.com/vshulcz/deja-vu) | 1945 | Go | MIT | 2026-07-01 | Retroactive local memory for 43 coding agents — indexes existing session transcripts, no capture step, no LLM calls, serves via MCP/hooks |
| [opencode-mem](https://github.com/tickernelz/opencode-mem) | 1949 | TypeScript | ? | 2026-01-10 | OpenCode plugin, local vector DB, dashboard, dedup, persona extraction |
| [memanto](https://github.com/moorcheh-ai/memanto) | 2538 | Python | MIT | 2026-03 | Vector-only (no graph), 13 memory types, 5 search modes, LoCoMo 87.1% SOTA |
| [memsearch](https://github.com/zilliztech/memsearch) | 2570 | Python | Apache 2.0 | 2025-08 | Cross-platform semantic memory: hybrid RRF, SHA-256 dedup, 3-layer progressive recall, ONNX bge-m3 |
| [MemMachine](https://github.com/MemMachine/MemMachine) | 3107 | Python | Apache 2.0 | 2025-08 | Agentic retrieval with ChainOfQueryAgent multi-hop, 3-layer memory, Neo4j+PG |
| [MIRIX](https://github.com/MIRIX-AI/MIRIX) | 3533 | Python | MIT | 2025-09 | 6-type memory architecture, LoCoMo 85.38% SOTA, 99.9% storage reduction, best extraction pipeline |
| [Acontext](https://github.com/memodb-io/Acontext) | 3693 | JS/TS/Go/Python | Apache-2.0 | 2025-10 | Agent Skills as a Memory Layer — auto-captures learnings as Markdown skill files, progressive disclosure retrieval |
| [MemoryBear](https://github.com/Suanmo/MemoryBear) | 4167 | Python | Apache 2.0 | 2025-06 | Bio-inspired 6-engine memory: perception, graph, hybrid search, Ebbinghaus forgetting, reflection |
| [memory-lancedb-pro](https://github.com/CortexReach/memory-lancedb-pro) | 4439 | TypeScript | MIT | 2025-11 | LanceDB plugin: 6-stage hybrid pipeline, Weibull decay, dreaming sidecar, multi-scope |
| [OpenMemory](https://github.com/CaviraOSS/OpenMemory) | 4485 | Python | Apache 2.0 | 2025-10 | HMD v2 cognitive engine: 5-sector decay, temporal KG, waypoint graph, document ingestion |
| [m_flow](https://github.com/FlowElement-ai/m_flow) | 4497 | Python | Apache 2.0 | 2026-02 | Bio-inspired Graph RAG, 4-layer cone, graph-routed path-cost search, LoCoMo 81.8% #1 |
| [ByteRover](https://github.com/campfirein/byterover-cli) | 4945 | TypeScript | Elastic 2.0 | 2025-06-19 | Context tree with git-like VC, strongest benchmarks (LoCoMo 96.1) |
| [obsidian-mind](https://github.com/breferrari/obsidian-mind) | 5609 | TypeScript | MIT | 2026-02-28 | Obsidian vault template, markdown-native memory, QMD hybrid RRF search |
| [Honcho](https://github.com/plastic-labs/honcho) | 8541 | Python | AGPL-3.0 | 2024-04 | Memory library for stateful agents, theory-of-mind reasoning, multi-agent capable |
| [engram](https://github.com/Gentleman-Programming/engram) | 8613 | Go | MIT | 2026-02-16 | Go binary agent memory with conflict surfacing and TUI |
| [MemOS](https://github.com/MemTensor/MemOS) | 12669 | Python | Apache 2.0 | 2025-10 | Self-evolving memory OS, L1/L2/L3, MemCubes, time machine, strong benchmarks |
| [EverOS](https://github.com/EverMind-AI/EverOS) | 14111 | Python | Apache 2.0 | 2025-10-28 | Self-evolving agent memory with evaluation framework |
| [memU](https://github.com/NevaMind-AI/memU) | 14387 | Python | MIT | 2025-09 | Always-on memory for 24/7 proactive agents, 3-tier layered, LoCoMo 92.09%, 5 modality preprocessing |
| [ai-memory](https://github.com/akitaonrails/ai-memory) | 17110 | Rust | MIT | 2026-05-21 | Git-versioned markdown wiki, zero LLM mode, cross-agent handoffs |
| [Memvid](https://github.com/memvid/memvid) | 17461 | Rust | Apache 2.0 | 2025-05-27 | Single-file memory (.mv2) with Smart Frames and time-travel |
| [Memori](https://github.com/MemoriLabs/Memori) | 18672 | Python | Apache 2.0 | 2025-07-24 | Agent-native memory (captures execution, not just conversation) |
| [Letta](https://github.com/letta-ai/letta) | 25765 | Python | Apache-2.0 | 2023-10 | Stateful agent platform, 3-tier memory (core/recall/archival), sleep-time dreaming |
| [TencentDB-AM](https://github.com/Tencent/TencentDB-Agent-Memory) | 26051 | TypeScript | MIT | 2026-04-07 | Mermaid symbolic memory, L0→L3 pyramid, 61% token reduction |
| [agentmemory](https://github.com/rohitg00/agentmemory) | 30983 | TypeScript | Apache 2.0 | 2026-02-25 | 53 MCP tools, 12 hooks, 4-tier lifecycle, 3-way RRF, pi native |
| [Supermemory](https://github.com/supermemoryai/supermemory) | 32234 | TypeScript | MIT | 2024 | Cloud memory API, hybrid RAG+Memory, #1 benchmarks, Chrome ext+MCP+plugins |
| [Graphiti](https://github.com/getzep/graphiti) | 33658 | Python | Apache 2.0 | 2024-08-08 | Temporal knowledge graph engine (powers Zep) |
| [Cognee](https://github.com/topoteretes/cognee) | 34068 | Python | Apache 2.0 | 2023-08-16 | Memory control plane with remember/recall/forget/improve API |
| [gbrain](https://github.com/garrytan/gbrain) | 34498 | TypeScript | MIT | 2025-07 | Garry Tan's production agent brain: zero-LLM KG, gap-aware synthesis, PGLite, dream cycle |
| [OpenViking](https://github.com/volcengine/OpenViking) | 43836 | Python | AGPL-3.0 | 2026-01-05 | ByteDance context DB, filesystem paradigm, L0/L1/L2 tiers, LoCoMo 82% |
| [Nanobot](https://github.com/HKUDS/nanobot) | 50851 | Python | MIT | 2025-05 | 43.3k star AI agent framework — Dream is one subsystem, NOT dedicated memory |
| [MemPalace](https://github.com/MemPalace/mempalace) | 60998 | Python | MIT | 2026-04-05 | Verbatim storage, palace metaphor, 96.6% LongMemEval raw retrieval |
| [hindsight](https://github.com/vectorize-io/hindsight) | 64262 | Python | MIT | 2025-10 | Self-improving agentic memory, 91.4% LongMemEval, reflect engine, web dashboard |
| [Mem0](https://github.com/mem0ai/mem0) | 70675 | Python | Apache 2.0 | 2023-06-20 | Memory-as-a-Service platform with best published benchmarks |
| [claude-mem](https://github.com/thedotmack/claude-mem) | 123294 | TypeScript | Apache 2.0 | 2025-08-31 | Hooks-based observation capture with progressive disclosure |

---

## Vital Signs

| System | Stars | Language | License | Single binary | Created | Coverage |
| --- | --- | --- | --- | --- | --- | --- |
| Artesian | 0 | Rust | Apache-2.0 | ✅ | 2026-06-13 | 60% |
| slowave | 1 | Python | AGPL-3.0 | — | 2026-06-08 | 38% |
| context-keeper | 1 | Python | MIT | — | 2026-04-01 | 63% |
| Hyperconsciousness | 2 | Rust | MIT | ✅ | 2026-09-14 | 32% |
| Somnigraph | 3 | Python | Apache-2.0 + CC | — | 2026-03-07 | 42% |
| MarsNMe | 7 | JavaScript | MIT | — | 2026-03 | 25% |
| memspec | 7 | TypeScript | MIT | — | 2026-04 | 50% |
| gitmem | 9 | TypeScript | MIT | — | 2026-04 | 17% |
| Midas | 14 | Python + TS | Apache 2.0 | — | 2026-06-04 | 53% |
| mnemos | 14 | Go | MIT | ✅ | 2026-06-29 | 23% |
| Engram Alpha | 18 | Rust | MIT | ✅ | 2026-07-03 | 53% |
| Fullerenes | 23 | TypeScript | MIT | — | 2026-04-25 | 15% |
| VIR | 24 | TypeScript | MIT | — | 2026-04 | 35% |
| fidelis | 26 | Python | Apache-2.0 | — | 2026-03 | 18% |
| Noosphere | 26 | TypeScript | Apache-2.0 | — | 2026-04-11 | 48% |
| Kage | 32 | TypeScript | GPL-3.0-only | — | 2026-05 | 67% |
| Continuity v2 | 35 | Python | MIT | — | 2026-04 | 13% |
| YesMem | 48 | Go | Apache 2.0 | ✅ | 2026-04-09 | 87% |
| LWC | 52 | Rust | Apache-2.0 | ✅ | 2026-07-29 | 52% |
| pond | 58 | Rust | Apache-2.0 | ✅ | 2026-05-07 | 40% |
| Origin | 64 | Rust | Apache 2.0 | — | 2026-04-19 | 63% |
| CommonGround | 153 | TypeScript | MIT | — | 2025-11 | 8% |
| Mengram | 192 | Python | Apache 2.0 | — | 2026-02-10 | 37% |
| ClawMem | 215 | TypeScript | MIT | — | 2026-02-06 | 38% |
| omega-memory | 233 | Python | MIT | — | 2026-01 | 43% |
| MoltBrain | 252 | TypeScript | ? | — | 2026-01-26 | 20% |
| ArcRift | 252 | TypeScript | MIT | — | 2026-04-21 | 32% |
| YourMemory | 265 | Python | CC BY-NC 4.0 | — | 2026-03-02 | 28% |
| Jumbo | 270 | TypeScript | AGPL-3.0 | — | 2025-12-05 | 58% |
| icarus | 289 | Python | MIT | — | 2026-03-24 | 18% |
| MemLayer | 308 | Python | MIT | — | 2025-11-16 | 15% |
| Memory Palace | 319 | Python | MIT | — | 2026-02-19 | 33% |
| Statewave | 322 | Python | Apache-2.0 | — | 2026-04-24 | 52% |
| AIPass | 323 | Python | MIT | — | 2026-02 | 28% |
| shodh-memory | 335 | Rust | ? | ✅ | 2025-12-03 | 32% |
| ClickHouse Loom | 338 | Python | Apache-2.0 | — | 2026-10-08 | 80% |
| memorix | 433 | Python | Apache 2.0 | — | 2026-02-14 | 7% |
| TeleMem | 461 | Python | MIT | — | 2026-05 | 7% |
| Octopoda-OS | 486 | Python | MIT | — | 2026-04-02 | 15% |
| Caura | 487 | Python | Apache-2.0 | — | 2026-04-27 | 73% |
| MemoMind | 593 | Python | ? | — | 2026-03-15 | 23% |
| memoir | 656 | Python | Apache-2.0 | — | 2025-08 | 18% |
| vestige | 666 | Rust | AGPL-3.0 | ✅ | 2026-01-25 | 48% |
| second-brain | 746 | TypeScript | MIT | — | 2026-05-17 | 23% |
| Memora | 756 | Python | MIT | — | 2025-11-11 | 27% |
| stash | 773 | Go | Apache 2.0 | ✅ | 2026-04-24 | 33% |
| Wax | 815 | Swift | Apache 2.0 | ✅ | 2026-01-20 | 17% |
| context-infra | 908 | Python | MIT | — | 2026-03-16 | 23% |
| mem9 | 1237 | TypeScript | Apache 2.0 | — | 2026-01 | 33% |
| LightMem | 1238 | Python | MIT | — | 2025-05 | 3% |
| token-savior | 1250 | Python | MIT | — | 2026-03-30 | 28% |
| nocturne | 1453 | Python | MIT | — | 2025-12-25 | 23% |
| LangMem | 1825 | Python | MIT | — | 2025-02 | 3% |
| mcp-memory-service | 1928 | Python | Apache 2.0 | — | 2024-12-26 | 68% |
| deja-vu | 1945 | Go | MIT | ✅ | 2026-07-01 | 60% |
| opencode-mem | 1949 | TypeScript | ? | — | 2026-01-10 | 15% |
| memanto | 2538 | Python | MIT | — | 2026-03 | 28% |
| memsearch | 2570 | Python | Apache 2.0 | — | 2025-08 | 18% |
| MemMachine | 3107 | Python | Apache 2.0 | — | 2025-08 | 32% |
| MIRIX | 3533 | Python | MIT | — | 2025-09 | 40% |
| Acontext | 3693 | JS/TS/Go/Python | Apache-2.0 | — | 2025-10 | 22% |
| MemoryBear | 4167 | Python | Apache 2.0 | — | 2025-06 | 55% |
| memory-lancedb-pro | 4439 | TypeScript | MIT | — | 2025-11 | 15% |
| OpenMemory | 4485 | Python | Apache 2.0 | — | 2025-10 | 25% |
| m_flow | 4497 | Python | Apache 2.0 | — | 2026-02 | 23% |
| ByteRover | 4945 | TypeScript | Elastic 2.0 | — | 2025-06-19 | 25% |
| obsidian-mind | 5609 | TypeScript | MIT | — | 2026-02-28 | 22% |
| Honcho | 8541 | Python | AGPL-3.0 | — | 2024-04 | 37% |
| engram | 8613 | Go | MIT | ✅ | 2026-02-16 | 38% |
| MemOS | 12669 | Python | Apache 2.0 | — | 2025-10 | 27% |
| EverOS | 14111 | Python | Apache 2.0 | — | 2025-10-28 | 23% |
| memU | 14387 | Python | MIT | — | 2025-09 | 17% |
| ai-memory | 17110 | Rust | MIT | ✅ | 2026-05-21 | 32% |
| Memvid | 17461 | Rust | Apache 2.0 | — | 2025-05-27 | 17% |
| Memori | 18672 | Python | Apache 2.0 | — | 2025-07-24 | 15% |
| Letta | 25765 | Python | Apache-2.0 | — | 2023-10 | 20% |
| TencentDB-AM | 26051 | TypeScript | MIT | — | 2026-04-07 | 17% |
| agentmemory | 30983 | TypeScript | Apache 2.0 | — | 2026-02-25 | 43% |
| Supermemory | 32234 | TypeScript | MIT | — | 2024 | 47% |
| Graphiti | 33658 | Python | Apache 2.0 | — | 2024-08-08 | 25% |
| Cognee | 34068 | Python | Apache 2.0 | — | 2023-08-16 | 55% |
| gbrain | 34498 | TypeScript | MIT | — | 2025-07 | 35% |
| OpenViking | 43836 | Python | AGPL-3.0 | — | 2026-01-05 | 28% |
| Nanobot | 50851 | Python | MIT | — | 2025-05 | 12% |
| MemPalace | 60998 | Python | MIT | — | 2026-04-05 | 15% |
| hindsight | 64262 | Python | MIT | — | 2025-10 | 20% |
| Mem0 | 70675 | Python | Apache 2.0 | — | 2023-06-20 | 17% |
| claude-mem | 123294 | TypeScript | Apache 2.0 | — | 2025-08-31 | 27% |

---

## Architecture

| System | Deployment | Storage | Integration | Proxy | Web/TUI | Offline | Multi-agent | LLM providers | Cache optimization | Procedural memory | Sandboxed exec | Scheduled/autonomous | Privacy/encrypt | Data export | Setup | Pricing |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Artesian | Local CLI + MCP, single binary or Docker | Pluggable (Files, sqlite-vec, Qdrant, pgvector) | MCP (rmcp, stdio/HTTP) + CLI + hooks | — | — | ✅ | ✅ | 5 | ✅ | ✅ | — | ✅ | ✅ | ✅ | brew install aquifer-labs/tap/artesian | free |
| slowave | Local CLI / MCP | SQLite | MCP | — | — | ✅ | — | 0 | — | — | — | — | ✅ | ✅ | pipx install slowave | free |
| context-keeper | Local / MCP | JSON files (.context/) | MCP | — | — | ✅ | — | 2 | ✅ | — | — | — | ✅ | ✅ | pip install context-keeper-mcp | free |
| Hyperconsciousness | Local CLI / self-hosted MCP or HTTP | Signed append-only logs, encrypted blobs, rebuildable encrypted indexes | CLI / MCP / HTTP / instruction skills | — | ✅ | ✅ | ✅ | 0 | ✅ | — | — | ✅ | ✅ | ✅ | cargo build --release --locked | free |
| Somnigraph | Self-host / Local (MCP) | SQLite + sqlite-vec + FTS5 | MCP (FastMCP) | — | — | ✅ | — | 2 | ✅ | — | — | — | ✅ | — | pip install | free |
| MarsNMe | MCP server | Supabase+pgvector | MCP | — | — | — | — | 1 | — | — | — | — | ✅ | — | npm install | free |
| memspec | Local CLI + MCP + Library | Markdown (canonical) + SQLite FTS5 (derived) + optional embeddings | MCP + CLI | — | — | ✅ | — | 2 | ✅ | — | — | ✅ | ✅ | ✅ | npm install | free |
| gitmem | MCP server (npx) | .gitmem/ + Supabase | MCP | — | — | ✅ | — | 1 | — | — | — | — | ✅ | — | npx install | free |
| Midas | Local CLI + MCP + SDK | SQLite/SQLCipher | MCP (10 clients), CLI, SDK, LangGraph | — | ✅ | ✅ | ✅ | 3 | ✅ | — | — | ✅ | ✅ | ✅ | uv / pip / npx | free |
| mnemos | Local CLI + MCP | SQLite (FTS5) | MCP (stdio) + CLI | — | — | ✅ | — | 1 | — | — | — | ✅ | ✅ | — | git clone + make install | free |
| Engram Alpha | Local daemon + IDE plugins + browser UI | SQLite (+ sqlite-vec, FTS5) | MCP + JetBrains plugin + browser | — | ✅ | ✅ | ✅ | 1 | — | — | — | ✅ | ✅ | ✅ | cargo install | free |
| Fullerenes | Local CLI + MCP | SQLite (graph.db) | MCP | — | — | ✅ | — | 0 | — | — | — | — | — | — | npm install | free |
| VIR | Local CLI (npm) | SQLite + Markdown vault | MCP + Hooks + CLI | — | — | ✅ | — | 2 | ✅ | ✅ | — | ✅ | — | ✅ | npm install -g | free |
| fidelis | MCP server + hooks | BM25+ChromaDB | MCP + hooks | — | — | ✅ | — | 1 | — | — | — | — | ✅ | — | pip install | free |
| Noosphere | Docker Compose (self-host) | PostgreSQL+Redis | Plugin (OpenClaw/Hermes/Opencode/Kilo) + REST API | — | ✅ | ✅ | — | 0 | ✅ | — | — | ✅ | ✅ | ✅ | docker compose up | free |
| Kage | Local CLI + MCP + plugin | JSON packets in repo (.agent_memory/) | MCP, hooks, CLI | — | ✅ | ✅ | ✅ | 0 | ✅ | — | — | — | ✅ | ✅ | npx -y kage-graph-mcp install | free |
| Continuity v2 | Local proxy+MCP | SQLite+FTS5+sqlite-vec | Proxy+MCP+Hooks | ✅ | — | ✅ | — | 1 | — | — | — | — | — | — | pip install | free |
| YesMem | Local binary | SQLite+Vector | Proxy+MCP+Hooks | ✅ | — | ✅ | ✅ | 4 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | curl \| bash | free |
| LWC | Local CLI | SQLite | CLI / MCP / Hooks / Skill | — | ✅ | ✅ | — | 0 | — | — | — | — | ✅ | ✅ | brew / npm / cargo install | free |
| pond | Local CLI (self-host object store optional) | Lance (local FS / S3 / GCS / Azure) | MCP / CLI / HTTP | — | — | ✅ | ✅ | 1 | ✅ | — | — | ✅ | ✅ | ✅ | brew install / cargo install | free |
| Origin | Local daemon | libSQL+FTS5 | MCP+CC plugin | — | — | ✅ | — | 2 | — | ✅ | — | ✅ | ✅ | ✅ | npx setup | free |
| CommonGround | Self-hosted | SQLite+Vector | REST+WebSocket | — | ✅ | ✅ | ✅ | 1 | — | — | — | — | — | — | docker compose | free |
| Mengram | Cloud/Self-hosted | PostgreSQL+pgvector | MCP+Hooks | — | — | ✅ | — | 1 | — | ✅ | — | ✅ | — | — | pip install | free |
| ClawMem | Local server (Bun) | SQLite+FTS5+Vector | Hooks + MCP | — | — | ✅ | — | 1 | — | — | — | — | ✅ | ✅ | bun install | free |
| omega-memory | Local server | SQLite+Vector | MCP | — | — | ✅ | ✅ | 1 | — | — | — | — | — | — | pip install | free |
| MoltBrain | Plugin | ChromaDB+SQLite | Plugin+MCP | — | ✅ | ✅ | ✅ | 1 | — | — | — | — | ✅ | — | npm install | free |
| ArcRift | Tauri desktop app + Chrome ext + MCP | sqlite-vec+FTS5 | MCP + browser ext + CLI | — | ✅ | ✅ | — | 2 | — | — | — | — | ✅ | — | npx arcrift-setup | free |
| YourMemory | Self-hosted MCP | DuckDB/SQLite+pgvector | MCP | — | — | ✅ | — | 1 | — | — | — | — | ✅ | — | pip install | free |
| Jumbo | Local CLI | Event store + SQLite | CLI + hooks + AGENTS.md | — | ✅ | ✅ | ✅ | 6 | ✅ | ✅ | — | ✅ | ✅ | ✅ | npm install | free |
| icarus | Local Python | Markdown wiki + archive | MCP | — | — | ✅ | — | 1 | — | — | — | — | ✅ | — | pip install | free |
| MemLayer | Python library | ChromaDB+NetworkX | Library (3 lines) | — | — | ✅ | — | 5 | — | — | — | — | ✅ | — | pip install memlayer | free |
| Memory Palace | Docker / local Python | SQLite+sqlite-vec | MCP+Skills | — | ✅ | ✅ | — | 1 | — | — | — | — | — | — | docker compose | free |
| Statewave | Self-host (Docker Compose / Helm / bare-metal) | PostgreSQL 14+ with pgvector | REST API / SDKs / MCP | — | ✅ | ✅ | ✅ | 100 | ✅ | — | — | ✅ | ✅ | ✅ | docker compose up -d / pip install statewave | free |
| AIPass | Local CLI | ChromaDB+JSON | CLI | — | — | ✅ | — | 1 | — | — | — | — | ✅ | ✅ | pip install | free |
| shodh-memory | Local binary | Tantivy+FTS5+Vector | MCP | — | — | ✅ | ✅ | 1 | — | — | — | — | ✅ | — | cargo install | free |
| ClickHouse Loom | Self-hosted Docker or Kubernetes | ClickHouse, with optional PostgreSQL for live memory and knowledge state | MCP, HTTP API, hooks, CLI, and SDKs | — | ✅ | ✅ | ✅ | 5 | ✅ | — | — | — | ✅ | ✅ | Docker installer or Helm | free |
| memorix | Python library | FAISS/Qdrant | Python SDK | — | — | ✅ | — | 1 | — | — | — | — | — | — | pip install | free |
| TeleMem | Library | Vector DB | SDK | — | — | ✅ | — | 1 | — | — | — | — | — | — | pip install | free |
| Octopoda-OS | Local server | Key-value store | MCP | — | ✅ | ✅ | — | 1 | — | — | — | — | — | ✅ | pip install | free |
| Caura | Self-host (Docker Compose / bare ASGI) + managed cloud | PostgreSQL 16 + pgvector (Redis cache/STM) | MCP (12 tools) / REST / SDKs / OpenClaw plugin / Skills | — | ✅ | ✅ | ✅ | 5 | ✅ | ✅ | — | ✅ | ✅ | ✅ | docker compose up -d / pip install caura-client | freemium |
| MemoMind | Local Python | Local vector DB | MCP | — | ✅ | ✅ | — | 1 | — | — | — | — | — | — | pip install | free |
| memoir | Plugin (Claude Code, Codex) | Hierarchical paths | Plugin+CLI | — | ✅ | ✅ | — | 1 | — | — | — | — | — | — | pip install | free |
| vestige | Local binary (22MB) | SQLite + FTS5 + USearch HNSW | MCP | — | ✅ | ✅ | — | 1 | ✅ | — | — | ✅ | ✅ | ✅ | cargo install / npx @vestige/init | free |
| second-brain | Cloudflare Workers | D1+Vectorize | MCP | — | ✅ | — | — | 1 | — | — | — | — | ✅ | — | one-click deploy | free |
| Memora | MCP server | SQLite+FTS5 | MCP | — | ✅ | ✅ | ✅ | 2 | — | — | — | — | ✅ | — | pip install | free |
| stash | Local binary | Postgres+pgvector | MCP | — | — | ✅ | — | 1 | — | — | — | — | — | — | go install | free |
| Wax | Single file (Apple Silicon) | Single file (frame container) | Library+MCP | — | — | ✅ | — | 1 | — | — | — | — | — | — | swift build | free |
| context-infra | Local Python | Markdown files | MCP | — | — | ✅ | — | 1 | ✅ | — | — | — | — | — | setup_guide.md | free |
| mem9 | Cloud/Self-host | TiDB Cloud | MCP+Hooks | — | ✅ | ✅ | ✅ | 3 | — | — | — | — | ✅ | ✅ | npx install | freemium |
| LightMem | Research library | Memory tokens (model) | Library | — | — | ✅ | — | 1 | — | — | — | — | — | — | pip install | free |
| token-savior | MCP server | SQLite+FTS5+sqlite-vec | MCP | — | ✅ | ✅ | — | 1 | — | — | — | — | — | — | pip install | free |
| nocturne | Local MCP server | SQLite | MCP | — | ✅ | ✅ | — | 1 | — | — | — | — | — | — | pip install | free |
| LangMem | Library | Pluggable backends | LangChain/LangGraph | — | — | — | — | 1 | — | — | — | — | — | — | pip install | free |
| mcp-memory-service | Local/Docker/Cloudflare | SQLite-vec+Cloudflare+Milvus | REST(76ep)+MCP+OAuth2+CLI | — | ✅ | ✅ | ✅ | 5 | ✅ | — | — | — | ✅ | ✅ | pip install | free |
| deja-vu | Local CLI, single binary | Custom append-only log + postings index | MCP + hooks + CLI + opencode plugin | — | ✅ | ✅ | ✅ | 0 | — | — | — | — | ✅ | ✅ | curl \| sh / brew / npm / go install | free |
| opencode-mem | OpenCode plugin | Local vector DB | Plugin (OpenCode) | — | ✅ | ✅ | — | 1 | — | — | — | — | — | — | npm install | free |
| memanto | Local/Cloud | Vector DB | MCP+SaaS | — | — | ✅ | — | 1 | — | — | — | — | — | — | pip install | freemium |
| memsearch | Local CLI+MCP | Milvus+Markdown | MCP+CLI | — | — | ✅ | — | 9 | — | — | — | — | — | — | pip install | free |
| MemMachine | Server+SDK | Neo4j+PostgreSQL+pgvector | MCP+SDK | — | ✅ | ✅ | ✅ | 1 | — | — | — | — | ✅ | — | docker compose | free |
| MIRIX | Self-hosted | PostgreSQL+pgvector | REST API | — | ✅ | ✅ | ✅ | 1 | — | — | — | — | ✅ | — | docker compose | free |
| Acontext | Cloud + Docker self-host | PostgreSQL+pgvector+Redis+RabbitMQ+S3 | SDK+REST | — | ✅ | ✅ | — | 3 | — | — | — | — | ✅ | ✅ | curl \| sh | freemium |
| MemoryBear | Local server | Neo4j+Elasticsearch | REST API+MCP | — | ✅ | ✅ | ✅ | 1 | — | — | — | — | ✅ | ✅ | docker compose | free |
| memory-lancedb-pro | OpenClaw plugin | LanceDB | OpenClaw plugin | — | — | ✅ | — | 1 | — | — | — | — | — | — | npm install | free |
| OpenMemory | Self-hosted | Vector DB | REST API+MCP | — | — | ✅ | — | 1 | — | — | — | — | ✅ | — | docker compose | free |
| m_flow | Local Python | Graph DB | MCP | — | ✅ | ✅ | — | 9 | — | — | — | — | — | — | pip install | free |
| ByteRover | Local CLI / Cloud | SQLite+Context tree | MCP+REPL | — | ✅ | ✅ | — | 20 | — | — | — | — | — | — | npm install -g | freemium |
| obsidian-mind | Obsidian vault + npm | Markdown + QMD/SQLite | CLI + MCP | — | ✅ | ✅ | — | 1 | — | — | — | — | — | — | npm install | free |
| Honcho | Server + SDK | Postgres+pgvector | SDK + REST + MCP | — | ✅ | ✅ | ✅ | 3 | — | — | — | — | — | — | docker compose | free |
| engram | Local bin / Cloud (opt-in) | SQLite+FTS5 | MCP+Hooks (19) | — | ✅ | ✅ | — | 2 | — | — | — | — | ✅ | ✅ | brew install | free |
| MemOS | Cloud/Self-host | Neo4j+Qdrant+Redis | API+Plugin | — | ✅ | ✅ | — | 1 | — | — | — | — | — | — | docker compose | freemium |
| EverOS | Lib/MCP | Vector DB | MCP | — | — | ✅ | — | 1 | — | — | — | — | — | — | ? | free |
| memU | Library+MCP | Vector DB | MCP+SDK | — | — | ✅ | — | 3 | — | — | — | — | — | — | pip install | free |
| ai-memory | Local binary | Git wiki (md) | MCP+Hooks | — | ✅ | ✅ | — | 1 | — | — | — | — | — | — | ? | free |
| Memvid | Lib/Local file | Single .mv2 file | SDK | — | — | ✅ | — | 1 | — | — | — | — | — | — | ? | free |
| Memori | Cloud / BYODB | Cloud | SDK/MCP | — | ✅ | — | — | 1 | — | — | — | — | — | — | ? | free |
| Letta | Server + SDK | Postgres + vector + git | SDK + REST | — | ✅ | ✅ | ✅ | 1 | — | — | — | — | — | — | docker compose | free |
| TencentDB-AM | Plugin (OpenClaw) | SQLite+sqlite-vec | Plugin hooks | — | — | ✅ | — | 1 | — | — | — | — | — | — | ? | free |
| agentmemory | Local server (npm) | SQLite (0 external DBs) | MCP + Hooks (12) | — | ✅ | ✅ | ✅ | 3 | — | — | — | — | ✅ | ✅ | npm install -g | free |
| Supermemory | Cloud (Cloudflare Workers) | Hyperdrive (PG)+KV+Vector | MCP+API+Plugins | — | ✅ | — | — | 1 | — | — | — | — | — | — | npx install-mcp | freemium |
| Graphiti | Library | Graph DB | Library | — | — | ✅ | — | 1 | — | — | — | — | — | — | ? | free |
| Cognee | Lib/Cloud | Graph+Vector | MCP+API+Hooks | — | ✅ | ✅ | ✅ | 11 | ✅ | — | — | — | ✅ | ✅ | ? | free |
| gbrain | Local (PGLite WASM) | PGLite+pgvector | MCP+Hooks | — | ✅ | ✅ | — | 1 | — | — | — | — | ✅ | — | npx install | free |
| OpenViking | Self-hosted | Context DB (filesystem paradigm) | API | — | ✅ | ✅ | — | 1 | — | — | — | — | ✅ | ✅ | pip install | free |
| Nanobot | Agent framework | Filesystem | Agent loop | — | — | ✅ | — | 1 | — | — | — | — | ✅ | ✅ | pip install | free |
| MemPalace | Local CLI | ChromaDB (pluggable) | CLI + MCP | — | — | ✅ | — | 1 | — | — | — | — | ✅ | — | uv tool install | free |
| hindsight | SDK/Cloud | Vector+graph+temporal | Python API+MCP | — | ✅ | ✅ | — | 1 | — | — | — | — | — | — | pip install | freemium |
| Mem0 | Lib/Self-host/Cloud | Qdrant | API/SDK | — | ✅ | — | — | 16 | — | — | — | — | — | — | pip install | freemium |
| claude-mem | Local CLI | SQLite+Chroma | Hooks (5) | — | ✅ | ✅ | — | 1 | — | ✅ | — | — | ✅ | ✅ | npx install | free |

---

## Data Model

| System | Storage unit | Entities | Actions | Keywords/tags | Anticipated queries | Trigger rules | Domain tag | Task type | Context (why) | Source attribution | Origin + trust | Emotional | Conflict surfacing | Layered memory | Time-travel | Schema fields |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Artesian | MemoryRecord (L0Raw/L1Atom/L2Scenario/L3Project) | ✅ | — | ✅ | — | — | — | — | — | ✅ | — | — | ✅ | ✅ | ✅ | 19 |
| slowave | Memory (episode / prototype / schema) | — | — | — | — | — | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | — | 14 |
| context-keeper | Entry (decision / pipeline / constraint) | — | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | 13 |
| Hyperconsciousness | Signed encrypted record (JSON payload) | — | — | ✅ | — | — | — | — | — | — | — | — | — | — | ✅ | 6 |
| Somnigraph | Memory (text row) | — | — | ✅ | — | — | — | — | — | ✅ | ✅ | — | ✅ | ✅ | — | 20 |
| MarsNMe | Memory entry (28 fields) | — | — | — | — | — | — | — | ✅ | ✅ | — | — | ✅ | — | — | 28 |
| memspec | Memory record (fact / decision / procedure / observation) | — | — | ✅ | — | — | — | — | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | 20 |
| gitmem | Learning entry | — | — | ✅ | — | — | — | — | — | — | — | — | — | — | — | 17 |
| Midas | Memory (verbatim text record) | — | — | — | — | — | — | — | — | ✅ | ✅ | — | ✅ | ✅ | ✅ | 8 |
| mnemos | Chunk (file#section + line range) | — | — | ✅ | — | — | — | — | — | — | — | — | — | — | — | 8 |
| Engram Alpha | Typed graph node (8 types) + edge (7 types) | ✅ | — | — | — | — | — | ✅ | ✅ | — | ✅ | — | ✅ | — | ✅ | 8 |
| Fullerenes | Code symbol node | ✅ | — | — | — | — | — | — | — | — | — | — | — | — | — | 8 |
| VIR | Typed markdown note (pattern/gotcha/decision/tool) | — | — | — | — | — | — | — | — | ✅ | ✅ | — | ✅ | — | — | 8 |
| fidelis | Verbatim passage | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 3 |
| Noosphere | Article (wiki page) | — | — | ✅ | — | — | — | — | ✅ | ✅ | — | — | ✅ | ✅ | ✅ | 15 |
| Kage | Memory packet (cited, fingerprinted) | ✅ | — | ✅ | — | ✅ | — | — | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | 12 |
| Continuity v2 | Session entry | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ | 6 |
| YesMem | Learning V2 (structured) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | 51 |
| LWC | Source / Wiki page | ✅ | ✅ | ✅ | — | ✅ | — | — | ✅ | ✅ | — | — | — | ✅ | ✅ | 8 |
| pond | Session (Sessions -> Messages -> Parts, lossless) | — | ✅ | — | — | — | — | — | — | ✅ | — | — | — | — | ✅ | 22 |
| Origin | Memory + Page | ✅ | — | ✅ | — | — | — | — | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | 40 |
| CommonGround | Shared memory entry | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 4 |
| Mengram | Memory (3 tiers, 26 fields) | ✅ | — | ✅ | — | ✅ | — | — | ✅ | — | — | ✅ | — | ✅ | — | 26 |
| ClawMem | Memory entry (12+ fields) | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | ✅ | — | — | ✅ | — | ✅ | 12 |
| omega-memory | Memory entry (15 fields) | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 15 |
| MoltBrain | Observation (17 fields) | — | — | — | — | — | — | — | — | — | — | — | — | — | ✅ | 17 |
| ArcRift | Chunk + sentence + graph triple | ✅ | — | ✅ | — | — | — | — | ✅ | — | — | — | — | — | — | 7 |
| YourMemory | Memory entry (12-14 fields) | ✅ | — | ✅ | — | — | — | — | ✅ | — | — | — | — | — | — | 12 |
| Jumbo | Memory entity node (11 types) + relation graph edge | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | — | — | — | — | ✅ | ✅ | 16 |
| icarus | Working + session + wiki layers | — | — | — | — | — | — | — | — | — | — | — | — | ✅ | ✅ | 23 |
| MemLayer | Memory fact | ✅ | — | — | — | — | — | — | — | — | — | — | — | — | — | 6 |
| Memory Palace | Memory entry | — | — | — | — | ✅ | — | — | — | — | — | — | — | ✅ | ✅ | 8 |
| Statewave | Memory (profile_fact / episode_summary / procedure / artifact_ref) | ✅ | — | — | — | — | — | — | — | ✅ | — | — | ✅ | — | ✅ | 11 |
| AIPass | Document entry (10 metadata fields) | — | — | — | — | — | — | — | — | — | — | — | — | ✅ | ✅ | 10 |
| shodh-memory | Cognitive entry | ✅ | — | — | — | — | — | — | ✅ | ✅ | — | ✅ | — | ✅ | — | 6 |
| ClickHouse Loom | Versioned memory with a textual or structured value | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | 22 |
| memorix | Vector entry | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 6 |
| TeleMem | Memory entry | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 7 |
| Octopoda-OS | Memory entry | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 5 |
| Caura | Memory (14 typed kinds) + Document | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | — | ✅ | ✅ | — | ✅ | ✅ | ✅ | 28 |
| MemoMind | Memory entry | ✅ | — | ✅ | — | — | — | — | — | — | — | — | — | — | — | 6 |
| memoir | Hierarchical memory node | ✅ | — | — | — | — | — | — | — | — | — | — | — | ✅ | ✅ | 5 |
| vestige | Cognitive memory unit | — | — | ✅ | — | ✅ | — | — | — | — | — | — | ✅ | — | — | 27 |
| second-brain | Memory entry (8 fields) | — | — | ✅ | — | — | — | — | — | ✅ | — | — | — | — | — | 8 |
| Memora | Memory entry (hierarchical) | — | — | ✅ | — | — | — | — | — | — | — | — | — | — | — | 8 |
| stash | Episode + Fact + Context | ✅ | — | — | — | — | — | — | ✅ | — | — | — | ✅ | ✅ | — | 7 |
| Wax | Frame entry | ✅ | — | — | — | — | — | — | — | — | — | — | — | — | — | 6 |
| context-infra | Context entry | — | — | — | — | — | — | — | — | — | — | — | — | ✅ | — | 4 |
| mem9 | Memory entry (14 fields) | — | — | ✅ | — | — | — | — | — | ✅ | — | — | ✅ | — | — | 14 |
| LightMem | Memory token | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 3 |
| token-savior | Observation (18+ fields) | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 14 |
| nocturne | Memory entry | — | — | — | — | ✅ | — | — | — | — | — | — | — | — | ✅ | 5 |
| LangMem | Memory namespace | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 3 |
| mcp-memory-service | Memory (text+metadata) | ✅ | — | ✅ | — | — | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | — | ✅ | 28 |
| deja-vu | Message record (verbatim transcript text, redacted) | — | — | ✅ | — | — | — | — | — | ✅ | ✅ | — | ✅ | ✅ | ✅ | 6 |
| opencode-mem | Vector entry | — | — | — | — | — | — | — | — | ✅ | — | — | — | — | — | 10 |
| memanto | Memory (13 types) | — | — | — | — | — | — | — | — | ✅ | — | — | — | — | ✅ | 6 |
| memsearch | Text chunk (no learning abstraction) | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 9 |
| MemMachine | Memory (3 layers) | ✅ | — | — | — | — | — | — | ✅ | ✅ | — | — | — | ✅ | — | 10 |
| MIRIX | Memory (6 types) | ✅ | ✅ | ✅ | — | — | — | — | — | ✅ | — | — | — | ✅ | — | 10 |
| Acontext | Skill file (Markdown) | — | — | — | — | — | — | ✅ | — | — | — | — | — | — | — | 12 |
| MemoryBear | Memory node (12+ fields) | ✅ | — | ✅ | — | — | — | — | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | 12 |
| memory-lancedb-pro | Memory entry (L0-L2) | — | — | — | — | — | — | — | — | — | — | — | — | ✅ | — | 17 |
| OpenMemory | Memory (5 sectors) | — | — | — | — | — | — | — | — | — | — | ✅ | — | ✅ | ✅ | 13 |
| m_flow | Graph node (4-layer cone) | ✅ | — | — | — | — | — | — | — | — | — | — | — | ✅ | — | 8 |
| ByteRover | Context node (tree) | — | — | ✅ | — | — | — | — | — | — | — | — | — | — | ✅ | 6 |
| obsidian-mind | Markdown note (wiki) | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 4 |
| Honcho | User-scoped memory | ✅ | — | — | — | — | — | — | ✅ | — | — | — | — | — | — | 5 |
| engram | Memory (What/Why/Where/Learned) | — | — | ✅ | — | — | — | — | ✅ | — | — | — | ✅ | — | ✅ | 6 |
| MemOS | MemCube | — | — | — | — | — | — | — | — | — | — | — | — | ✅ | ✅ | 19 |
| EverOS | Memory entry | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 8 |
| memU | MemoryItem (3 tiers) | ✅ | — | — | — | — | — | — | — | — | — | — | — | ✅ | — | 8 |
| ai-memory | Wiki page (md) | — | — | — | — | — | — | — | — | — | — | — | — | ✅ | ✅ | 10 |
| Memvid | Smart Frame | ✅ | — | ✅ | — | — | — | — | — | — | — | — | — | ✅ | ✅ | 9 |
| Memori | Memory entry | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 6 |
| Letta | Memory block | — | — | — | — | — | — | — | — | — | — | — | — | ✅ | ✅ | 10 |
| TencentDB-AM | Atom/Scenario/Persona | — | — | — | — | — | — | — | — | — | — | — | — | ✅ | — | 12 |
| agentmemory | Memory entry (structured, confidence-scored) | ✅ | — | — | — | — | — | — | — | — | — | — | — | ✅ | — | 8 |
| Supermemory | Memory entry (versioned, ~23 fields) | ✅ | — | ✅ | — | — | — | — | ✅ | ✅ | — | — | ✅ | ✅ | ✅ | 23 |
| Graphiti | Fact (graph node) | ✅ | — | — | — | — | — | — | — | — | — | — | — | ✅ | ✅ | 8 |
| Cognee | Fact (graph+vec) | ✅ | ✅ | ✅ | — | — | — | — | — | ✅ | — | — | ✅ | ✅ | ✅ | 14 |
| gbrain | Memory entry | ✅ | — | — | — | — | — | — | ✅ | ✅ | — | — | ✅ | ✅ | — | 12 |
| OpenViking | Context node (filesystem tree) | — | — | — | — | — | — | — | ✅ | — | — | — | — | ✅ | — | 6 |
| Nanobot | Dream memory entry | — | — | — | — | — | — | — | ✅ | — | — | — | — | — | ✅ | 7 |
| MemPalace | Verbatim text (no summarization) | ✅ | — | — | — | — | — | — | — | — | — | — | — | — | — | 5 |
| hindsight | Memory entry | ✅ | — | ✅ | — | — | — | — | ✅ | — | — | — | — | — | ✅ | 7 |
| Mem0 | Memory (text) | ✅ | — | — | — | — | — | — | — | — | — | — | — | — | — | 7 |
| claude-mem | Observation (text) | — | — | — | — | — | — | — | — | — | — | — | — | — | — | 4 |

---

## Search & Retrieval

| System | Full-text | Semantic/vector | Hybrid (BM25+Vec) | Deep (incl. thinking) | Code graph | Docs search | Fact metadata query | Timeline view | Search modes | Data sources |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Artesian | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | 7 | 5 |
| slowave | ✅ | ✅ | ✅ | — | — | — | — | — | 2 | 2 |
| context-keeper | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | 3 | 3 |
| Hyperconsciousness | ✅ | — | — | — | — | — | ✅ | ✅ | 3 | 1 |
| Somnigraph | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | 3 | 1 |
| MarsNMe | — | ✅ | — | — | — | — | — | — | 2 | 5 |
| memspec | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | 3 | 4 |
| gitmem | ✅ | ✅ | — | — | — | — | — | — | 2 | 1 |
| Midas | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | 3 | 1 |
| mnemos | ✅ | ✅ | ✅ | — | — | ✅ | ✅ | — | 4 | 1 |
| Engram Alpha | ✅ | ✅ | ✅ | — | — | — | ✅ | — | 5 | 1 |
| Fullerenes | ✅ | — | — | — | ✅ | — | — | — | 9 | 1 |
| VIR | ✅ | ✅ | — | — | — | — | — | ✅ | 3 | 2 |
| fidelis | ✅ | ✅ | — | — | — | — | — | — | 2 | 1 |
| Noosphere | ✅ | ✅ | ✅ | — | — | — | — | — | 2 | 2 |
| Kage | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | 4 | 3 |
| Continuity v2 | ✅ | ✅ | — | — | — | — | — | — | 2 | 2 |
| YesMem | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 9 | 4 |
| LWC | ✅ | — | — | — | ✅ | — | ✅ | ✅ | 4 | 3 |
| pond | ✅ | ✅ | — | — | — | — | ✅ | ✅ | 3 | 3 |
| Origin | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | 3 | 3 |
| CommonGround | ✅ | ✅ | — | — | — | — | — | — | 2 | 1 |
| Mengram | ✅ | ✅ | ✅ | — | — | — | — | — | 4 | 1 |
| ClawMem | ✅ | ✅ | ✅ | — | — | — | — | ✅ | 5 | 3 |
| omega-memory | ✅ | ✅ | ✅ | — | — | — | — | — | 5 | 1 |
| MoltBrain | ✅ | ✅ | — | — | — | — | — | ✅ | 2 | 1 |
| ArcRift | ✅ | ✅ | ✅ | — | — | — | — | ✅ | 3 | 3 |
| YourMemory | ✅ | ✅ | ✅ | — | — | — | — | — | 4 | 1 |
| Jumbo | ✅ | — | — | — | — | — | ✅ | — | 6 | 5 |
| icarus | ✅ | ✅ | ✅ | — | — | — | — | — | 4 | 1 |
| MemLayer | ✅ | ✅ | ✅ | — | — | — | — | — | 3 | 1 |
| Memory Palace | ✅ | ✅ | ✅ | — | — | — | — | — | 3 | 1 |
| Statewave | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | 4 | 4 |
| AIPass | — | ✅ | — | — | — | — | — | ✅ | 3 | 1 |
| shodh-memory | ✅ | ✅ | ✅ | — | — | — | ✅ | — | 1 | 1 |
| ClickHouse Loom | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | 8 | 6 |
| memorix | — | ✅ | — | — | — | — | — | — | 2 | 1 |
| TeleMem | — | ✅ | — | — | — | — | — | — | 1 | 1 |
| Octopoda-OS | — | ✅ | — | — | — | — | — | — | 3 | 1 |
| Caura | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | 6 | 5 |
| MemoMind | ✅ | ✅ | ✅ | — | — | — | — | ✅ | 2 | 3 |
| memoir | ✅ | — | — | — | — | — | — | ✅ | 2 | 1 |
| vestige | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | 7 | 3 |
| second-brain | — | ✅ | — | — | — | — | — | — | 4 | 1 |
| Memora | ✅ | ✅ | ✅ | — | — | — | — | ✅ | 4 | 1 |
| stash | — | ✅ | — | — | — | — | ✅ | — | 1 | 1 |
| Wax | ✅ | ✅ | ✅ | — | — | — | ✅ | — | 1 | 1 |
| context-infra | ✅ | ✅ | — | — | — | — | — | — | 2 | 1 |
| mem9 | ✅ | ✅ | ✅ | — | — | — | — | — | 3 | 1 |
| LightMem | — | — | — | — | — | — | — | — | 1 | 1 |
| token-savior | ✅ | ✅ | ✅ | — | ✅ | — | — | — | 6 | 1 |
| nocturne | ✅ | — | — | — | — | — | — | — | 1 | 1 |
| LangMem | — | ✅ | — | — | — | — | — | — | 1 | 1 |
| mcp-memory-service | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | 7 | 6 |
| deja-vu | ✅ | ✅ | ✅ | — | — | — | ✅ | ✅ | 6 | 43 |
| opencode-mem | — | ✅ | — | — | — | — | — | ✅ | 3 | 1 |
| memanto | — | ✅ | — | — | — | — | — | ✅ | 5 | 1 |
| memsearch | ✅ | ✅ | ✅ | — | — | — | — | — | 3 | 1 |
| MemMachine | — | ✅ | ✅ | — | — | — | — | — | 2 | 1 |
| MIRIX | ✅ | ✅ | — | — | — | — | — | ✅ | 6 | 1 |
| Acontext | ✅ | — | — | — | — | — | — | — | 4 | 4 |
| MemoryBear | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ | 3 | 1 |
| memory-lancedb-pro | ✅ | ✅ | ✅ | — | — | — | — | — | 3 | 1 |
| OpenMemory | — | ✅ | — | — | — | — | — | ✅ | 2 | 1 |
| m_flow | ✅ | ✅ | ✅ | ✅ | — | — | — | — | 5 | 1 |
| ByteRover | ✅ | — | — | — | — | — | — | — | 1 | 1 |
| obsidian-mind | ✅ | ✅ | — | — | — | — | — | — | 2 | 1 |
| Honcho | ✅ | ✅ | ✅ | — | — | — | — | — | 3 | 1 |
| engram | ✅ | — | — | — | — | — | — | ✅ | 4 | 2 |
| MemOS | ✅ | ✅ | ✅ | — | — | — | — | — | 3 | 1 |
| EverOS | ✅ | ✅ | ✅ | — | — | — | — | — | 1 | 1 |
| memU | — | ✅ | — | — | — | — | — | — | 1 | 1 |
| ai-memory | ✅ | ✅ | — | — | — | — | — | — | 3 | 1 |
| Memvid | ✅ | ✅ | ✅ | — | — | — | — | ✅ | 1 | 1 |
| Memori | ✅ | ✅ | — | — | — | — | — | — | 1 | 1 |
| Letta | ✅ | ✅ | — | — | — | — | — | — | 2 | 1 |
| TencentDB-AM | ✅ | ✅ | ✅ | — | — | — | — | — | 1 | 1 |
| agentmemory | ✅ | ✅ | ✅ | — | — | — | — | — | 3 | 1 |
| Supermemory | ✅ | ✅ | ✅ | — | — | — | — | — | 3 | 2 |
| Graphiti | ✅ | ✅ | ✅ | — | — | — | — | — | 2 | 1 |
| Cognee | ✅ | ✅ | — | — | ✅ | — | ✅ | ✅ | 8 | 4 |
| gbrain | ✅ | ✅ | ✅ | — | — | — | — | — | 2 | 1 |
| OpenViking | ✅ | ✅ | ✅ | — | — | — | — | — | 3 | 3 |
| Nanobot | — | — | — | — | — | — | — | — | 1 | 2 |
| MemPalace | — | ✅ | ✅ | — | — | — | — | — | 1 | 2 |
| hindsight | ✅ | ✅ | ✅ | — | — | — | — | — | 4 | 1 |
| Mem0 | ✅ | ✅ | ✅ | — | — | — | — | — | 1 | 1 |
| claude-mem | ✅ | ✅ | — | — | — | — | — | ✅ | 3 | 1 |

---

## Knowledge Lifecycle

| System | Decay/forgetting | Supersede/replace | Contradiction detect | Quarantine | Auto-resolution | Trust model | Explicit forget |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Artesian | ✅ | ✅ | ✅ | — | ✅ | — | ✅ |
| slowave | ✅ | ✅ | ✅ | — | ✅ | — | ✅ |
| context-keeper | ✅ | ✅ | ✅ | — | — | ✅ | ✅ |
| Hyperconsciousness | — | ✅ | — | — | — | — | ✅ |
| Somnigraph | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ |
| MarsNMe | ✅ | ✅ | ✅ | ✅ | — | — | ✅ |
| memspec | ✅ | ✅ | ✅ | — | — | ✅ | ✅ |
| gitmem | — | — | — | — | — | — | ✅ |
| Midas | ✅ | ✅ | ✅ | — | — | ✅ | ✅ |
| mnemos | — | — | — | — | — | — | ✅ |
| Engram Alpha | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ |
| Fullerenes | — | — | — | — | — | — | — |
| VIR | — | ✅ | ✅ | — | — | ✅ | ✅ |
| fidelis | — | — | — | — | — | — | — |
| Noosphere | — | ✅ | ✅ | — | ✅ | ✅ | ✅ |
| Kage | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Continuity v2 | — | — | — | — | — | — | — |
| YesMem | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| LWC | — | ✅ | — | — | — | — | ✅ |
| pond | — | — | — | — | — | — | — |
| Origin | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| CommonGround | — | — | — | — | — | — | — |
| Mengram | — | ✅ | ✅ | — | — | — | ✅ |
| ClawMem | ✅ | ✅ | — | — | — | — | ✅ |
| omega-memory | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| MoltBrain | — | — | — | — | — | — | — |
| ArcRift | — | ✅ | — | — | — | — | ✅ |
| YourMemory | ✅ | ✅ | ✅ | — | — | — | — |
| Jumbo | — | ✅ | ✅ | ✅ | ✅ | — | ✅ |
| icarus | — | ✅ | — | — | — | — | ✅ |
| MemLayer | ✅ | — | — | — | — | — | — |
| Memory Palace | ✅ | — | — | — | — | — | ✅ |
| Statewave | ✅ | ✅ | ✅ | — | ✅ | — | ✅ |
| AIPass | ✅ | ✅ | — | — | — | — | — |
| shodh-memory | ✅ | — | — | — | — | — | ✅ |
| ClickHouse Loom | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ |
| memorix | — | ✅ | — | — | — | — | ✅ |
| TeleMem | — | — | — | — | — | — | — |
| Octopoda-OS | — | — | — | — | — | — | ✅ |
| Caura | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| MemoMind | — | ✅ | — | — | — | — | ✅ |
| memoir | — | ✅ | — | — | — | — | — |
| vestige | ✅ | ✅ | ✅ | — | — | — | ✅ |
| second-brain | ✅ | ✅ | ✅ | — | ✅ | — | ✅ |
| Memora | — | ✅ | ✅ | — | — | — | ✅ |
| stash | ✅ | — | — | — | ✅ | — | ✅ |
| Wax | — | — | — | — | — | — | — |
| context-infra | — | — | — | — | — | — | — |
| mem9 | — | ✅ | — | — | — | — | ✅ |
| LightMem | — | — | — | — | — | — | — |
| token-savior | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| nocturne | — | — | — | — | — | — | — |
| LangMem | — | — | — | — | — | — | — |
| mcp-memory-service | ✅ | ✅ | ✅ | — | ✅ | — | ✅ |
| deja-vu | ✅ | ✅ | — | — | — | ✅ | ✅ |
| opencode-mem | — | — | — | — | — | — | ✅ |
| memanto | — | ✅ | — | — | — | — | — |
| memsearch | — | — | — | — | — | — | — |
| MemMachine | — | — | — | — | — | — | ✅ |
| MIRIX | ✅ | ✅ | — | — | ✅ | — | — |
| Acontext | — | — | — | — | — | — | ✅ |
| MemoryBear | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ |
| memory-lancedb-pro | ✅ | — | — | — | — | — | — |
| OpenMemory | ✅ | — | — | — | — | — | ✅ |
| m_flow | — | — | — | — | — | — | — |
| ByteRover | ✅ | ✅ | — | — | — | — | — |
| obsidian-mind | — | — | — | — | — | — | — |
| Honcho | — | — | — | — | — | — | ✅ |
| engram | — | ✅ | ✅ | — | — | — | ✅ |
| MemOS | — | ✅ | — | — | — | — | ✅ |
| EverOS | — | — | — | — | — | — | ✅ |
| memU | — | — | — | — | — | — | ✅ |
| ai-memory | ✅ | ✅ | — | — | — | — | — |
| Memvid | — | — | — | — | — | — | — |
| Memori | — | — | — | — | — | — | — |
| Letta | — | — | — | — | — | — | ✅ |
| TencentDB-AM | — | — | — | — | — | — | — |
| agentmemory | ✅ | ✅ | — | — | — | — | ✅ |
| Supermemory | ✅ | ✅ | ✅ | — | ✅ | — | ✅ |
| Graphiti | — | ✅ | — | — | — | — | ✅ |
| Cognee | ✅ | ✅ | ✅ | — | — | — | ✅ |
| gbrain | — | ✅ | ✅ | — | — | — | ✅ |
| OpenViking | — | — | — | — | — | — | — |
| Nanobot | — | — | — | — | — | — | — |
| MemPalace | — | — | — | — | — | — | — |
| hindsight | — | — | — | — | — | — | — |
| Mem0 | — | — | — | — | — | — | ✅ |
| claude-mem | — | — | — | — | — | — | — |

---

## Extraction Pipeline

| System | Auto-extraction | Content-aware preproc | Deduplication | Quality refinement | Narrative generation | Clustering | Recurrence detection | Persona extraction |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Artesian | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| slowave | — | — | ✅ | — | — | ✅ | ✅ | — |
| context-keeper | — | — | ✅ | ✅ | ✅ | — | — | — |
| Hyperconsciousness | — | — | ✅ | — | — | — | — | — |
| Somnigraph | — | — | ✅ | ✅ | ✅ | ✅ | — | — |
| MarsNMe | — | — | ✅ | — | — | — | — | — |
| memspec | ✅ | ✅ | ✅ | — | ✅ | — | — | — |
| gitmem | — | — | — | — | — | — | — | — |
| Midas | — | — | ✅ | ✅ | ✅ | — | ✅ | — |
| mnemos | — | ✅ | — | — | — | — | — | — |
| Engram Alpha | — | — | ✅ | ✅ | — | — | — | — |
| Fullerenes | ✅ | — | — | — | — | — | — | — |
| VIR | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — |
| fidelis | — | — | — | — | — | — | — | — |
| Noosphere | ✅ | — | ✅ | ✅ | ✅ | ✅ | — | — |
| Kage | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — |
| Continuity v2 | ✅ | — | — | — | — | ✅ | — | — |
| YesMem | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| LWC | — | — | ✅ | ✅ | — | — | — | — |
| pond | ✅ | ✅ | ✅ | — | — | — | — | — |
| Origin | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ |
| CommonGround | — | — | — | — | — | — | — | — |
| Mengram | ✅ | — | ✅ | — | — | — | — | — |
| ClawMem | ✅ | — | ✅ | — | — | — | — | — |
| omega-memory | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| MoltBrain | ✅ | — | — | — | ✅ | — | — | — |
| ArcRift | ✅ | ✅ | ✅ | — | — | — | — | — |
| YourMemory | — | — | ✅ | — | — | — | — | — |
| Jumbo | — | ✅ | ✅ | ✅ | ✅ | ✅ | — | — |
| icarus | — | — | — | — | — | — | — | — |
| MemLayer | ✅ | — | ✅ | — | — | — | — | — |
| Memory Palace | — | — | ✅ | — | — | ✅ | — | — |
| Statewave | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | — |
| AIPass | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | ✅ |
| shodh-memory | ✅ | — | ✅ | — | — | — | — | — |
| ClickHouse Loom | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| memorix | — | — | — | — | — | — | — | — |
| TeleMem | ✅ | — | ✅ | — | — | — | — | — |
| Octopoda-OS | ✅ | — | ✅ | — | — | — | — | — |
| Caura | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| MemoMind | ✅ | — | ✅ | ✅ | — | — | — | — |
| memoir | ✅ | — | — | — | — | — | — | — |
| vestige | — | — | ✅ | ✅ | — | ✅ | — | — |
| second-brain | — | — | ✅ | ✅ | — | — | — | — |
| Memora | — | ✅ | ✅ | — | — | — | — | — |
| stash | ✅ | — | ✅ | ✅ | — | ✅ | ✅ | — |
| Wax | — | — | — | — | — | — | — | — |
| context-infra | ✅ | ✅ | — | ✅ | ✅ | — | ✅ | ✅ |
| mem9 | ✅ | — | — | — | — | — | — | — |
| LightMem | — | — | — | — | — | — | — | — |
| token-savior | ✅ | — | ✅ | — | — | — | — | ✅ |
| nocturne | — | — | — | — | — | — | — | — |
| LangMem | ✅ | — | — | — | — | — | — | — |
| mcp-memory-service | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| deja-vu | — | ✅ | ✅ | — | — | — | ✅ | — |
| opencode-mem | — | — | ✅ | — | — | — | — | ✅ |
| memanto | ✅ | — | — | — | — | — | — | — |
| memsearch | ✅ | — | ✅ | — | — | — | — | — |
| MemMachine | ✅ | ✅ | ✅ | — | — | — | — | ✅ |
| MIRIX | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Acontext | ✅ | — | ✅ | — | ✅ | — | — | ✅ |
| MemoryBear | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ |
| memory-lancedb-pro | ✅ | — | — | — | — | — | — | — |
| OpenMemory | — | — | — | — | — | — | — | — |
| m_flow | ✅ | — | ✅ | — | — | — | — | — |
| ByteRover | ✅ | ✅ | ✅ | — | — | — | — | — |
| obsidian-mind | — | — | — | — | — | — | — | — |
| Honcho | ✅ | — | — | — | ✅ | — | — | ✅ |
| engram | — | — | ✅ | — | — | — | — | — |
| MemOS | ✅ | ✅ | ✅ | ✅ | — | — | — | — |
| EverOS | ✅ | — | — | — | ✅ | ✅ | — | ✅ |
| memU | ✅ | ✅ | — | — | — | — | — | — |
| ai-memory | ✅ | — | — | — | ✅ | — | — | — |
| Memvid | — | — | — | — | — | — | — | — |
| Memori | ✅ | — | — | — | — | — | — | — |
| Letta | ✅ | — | — | — | — | — | — | ✅ |
| TencentDB-AM | ✅ | — | ✅ | — | — | — | — | ✅ |
| agentmemory | ✅ | — | ✅ | — | — | — | — | — |
| Supermemory | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | ✅ |
| Graphiti | ✅ | — | ✅ | — | ✅ | ✅ | — | — |
| Cognee | ✅ | — | ✅ | ✅ | ✅ | — | — | ✅ |
| gbrain | ✅ | — | ✅ | ✅ | — | — | — | — |
| OpenViking | ✅ | ✅ | ✅ | — | — | — | — | — |
| Nanobot | ✅ | — | — | — | ✅ | — | — | — |
| MemPalace | ✅ | — | — | — | — | — | — | — |
| hindsight | ✅ | — | — | — | — | — | — | — |
| Mem0 | ✅ | — | — | — | — | — | — | — |
| claude-mem | ✅ | — | — | — | — | — | — | — |

---

## Platform Support

| System | Claude Code | Codex | OpenCode | Gemini CLI | Copilot | Cursor | Windsurf | OpenClaw | Hermes | pi/omp | Antigravity |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Artesian | ✅ | ✅ | ✅ | ✅ | — | — | — | — | ✅ | — | — |
| slowave | ✅ | — | — | — | — | ✅ | ✅ | — | — | — | — |
| context-keeper | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Hyperconsciousness | ✅ | ✅ | — | — | — | — | — | — | — | — | — |
| Somnigraph | ✅ | — | — | — | — | — | — | — | — | — | — |
| MarsNMe | ✅ | — | — | — | — | ✅ | — | ✅ | ✅ | — | — |
| memspec | ✅ | ✅ | — | — | — | ✅ | — | — | — | — | — |
| gitmem | ✅ | ✅ | — | — | — | ✅ | ✅ | — | — | — | — |
| Midas | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | — | — | — | — |
| mnemos | ✅ | — | — | — | — | — | — | — | — | — | — |
| Engram Alpha | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | — | — | — | ✅ |
| Fullerenes | ✅ | ✅ | — | — | — | ✅ | — | — | — | — | — |
| VIR | ✅ | — | — | — | — | — | — | — | — | — | — |
| fidelis | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | ✅ | — | — | — |
| Noosphere | — | ✅ | ✅ | — | — | — | — | ✅ | ✅ | — | — |
| Kage | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | — | — | — | — |
| Continuity v2 | ✅ | — | — | — | — | — | — | — | — | — | — |
| YesMem | ✅ | ✅ | ✅ | — | — | — | — | — | — | ✅ | ✅ |
| LWC | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | ✅ | ✅ | ✅ |
| pond | ✅ | ✅ | ✅ | — | — | — | — | ✅ | ✅ | ✅ | — |
| Origin | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | — | — | — | — |
| CommonGround | — | — | — | — | — | — | — | — | — | — | — |
| Mengram | ✅ | ✅ | — | — | — | ✅ | ✅ | ✅ | — | — | — |
| ClawMem | ✅ | — | — | — | — | — | — | ✅ | ✅ | — | — |
| omega-memory | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | — | — | — | — |
| MoltBrain | ✅ | — | — | — | — | — | — | ✅ | — | — | — |
| ArcRift | ✅ | — | — | — | — | ✅ | ✅ | — | — | — | — |
| YourMemory | ✅ | — | ✅ | — | — | ✅ | ✅ | — | — | — | — |
| Jumbo | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — | — | — |
| icarus | ✅ | — | — | — | — | ✅ | — | — | — | — | — |
| MemLayer | — | — | — | — | — | — | — | — | — | — | — |
| Memory Palace | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | — | — | — | ✅ |
| Statewave | ✅ | — | — | — | ✅ | ✅ | — | — | — | — | — |
| AIPass | ✅ | ✅ | — | — | — | — | — | — | — | — | — |
| shodh-memory | ✅ | — | — | — | — | ✅ | — | — | — | — | — |
| ClickHouse Loom | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ |
| memorix | — | — | — | — | — | — | — | — | — | — | — |
| TeleMem | — | — | — | — | — | — | — | — | — | — | — |
| Octopoda-OS | ✅ | — | — | — | — | — | — | ✅ | — | — | — |
| Caura | ✅ | ✅ | — | ✅ | — | ✅ | ✅ | ✅ | — | — | — |
| MemoMind | ✅ | — | — | — | — | — | — | — | — | — | — |
| memoir | ✅ | ✅ | — | — | — | — | — | — | — | — | — |
| vestige | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | — | — | — | — |
| second-brain | ✅ | — | — | — | — | ✅ | — | — | — | — | — |
| Memora | ✅ | ✅ | — | — | — | — | — | — | — | — | — |
| stash | ✅ | — | ✅ | — | — | ✅ | ✅ | — | — | — | — |
| Wax | ✅ | — | — | — | — | ✅ | ✅ | — | — | — | — |
| context-infra | ✅ | — | ✅ | — | — | ✅ | — | — | — | — | — |
| mem9 | ✅ | ✅ | ✅ | — | — | — | — | ✅ | ✅ | — | — |
| LightMem | — | — | — | — | — | — | — | — | — | — | — |
| token-savior | ✅ | — | — | — | — | — | — | — | — | — | — |
| nocturne | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | ✅ |
| LangMem | — | — | — | — | — | — | — | — | — | — | — |
| mcp-memory-service | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — |
| deja-vu | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| opencode-mem | — | — | ✅ | — | — | — | — | — | — | — | — |
| memanto | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — |
| memsearch | ✅ | ✅ | ✅ | — | — | — | — | ✅ | — | — | — |
| MemMachine | ✅ | — | — | — | — | ✅ | — | ✅ | — | — | — |
| MIRIX | — | — | — | — | — | — | — | — | — | — | — |
| Acontext | ✅ | — | — | — | — | — | — | ✅ | — | — | — |
| MemoryBear | — | — | — | — | — | — | — | — | — | — | — |
| memory-lancedb-pro | ✅ | — | — | — | — | — | — | ✅ | — | — | — |
| OpenMemory | ✅ | ✅ | — | — | ✅ | ✅ | ✅ | — | — | — | ✅ |
| m_flow | ✅ | — | — | — | — | ✅ | — | ✅ | — | — | — |
| ByteRover | ✅ | ✅ | — | — | — | ✅ | ✅ | — | — | — | — |
| obsidian-mind | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | ✅ |
| Honcho | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| engram | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | — | — | ✅ | ✅ |
| MemOS | — | — | — | — | — | — | — | ✅ | ✅ | — | — |
| EverOS | ✅ | — | — | ✅ | — | ✅ | — | ✅ | — | — | — |
| memU | ✅ | — | — | — | — | — | — | ✅ | — | — | — |
| ai-memory | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | ✅ | — | ✅ | ✅ |
| Memvid | — | — | — | — | — | — | — | — | — | — | — |
| Memori | ✅ | — | — | — | — | ✅ | — | ✅ | ✅ | — | — |
| Letta | ✅ | — | — | — | — | — | — | — | — | — | — |
| TencentDB-AM | — | — | — | — | — | — | — | ✅ | ✅ | — | — |
| agentmemory | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | ✅ | ✅ | ✅ |
| Supermemory | ✅ | — | ✅ | — | — | ✅ | ✅ | ✅ | ✅ | — | — |
| Graphiti | ✅ | — | — | — | — | ✅ | — | — | — | — | — |
| Cognee | ✅ | ✅ | ✅ | — | — | ✅ | — | ✅ | ✅ | — | — |
| gbrain | ✅ | — | — | — | — | ✅ | — | ✅ | ✅ | — | — |
| OpenViking | ✅ | ✅ | — | — | — | — | — | ✅ | ✅ | — | — |
| Nanobot | — | — | — | — | — | — | — | — | — | — | — |
| MemPalace | ✅ | — | — | ✅ | — | — | — | — | — | — | — |
| hindsight | ✅ | — | — | — | — | — | — | — | — | — | — |
| Mem0 | ✅ | — | — | — | — | ✅ | — | — | — | — | — |
| claude-mem | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ | — | — | — |

---

## Benchmarks (published)

| System | LoCoMo | LongMemEval | PersonaMem | Token reduction | Methodology open |
| --- | --- | --- | --- | --- | --- |
| Artesian | 0.475 | 0.70 | — | 0.037–0.343 | ✅ |
| slowave | 76.0 | 87.8 | — | 86% | ✅ |
| context-keeper | — | — | — | 94–97% | ✅ |
| Hyperconsciousness | — | — | — | — | ✅ |
| Somnigraph | 85.1 | — | — | — | ✅ |
| MarsNMe | — | — | — | — | — |
| memspec | R@5=0.70 | R@5=1.0 | — | — | ✅ |
| gitmem | — | — | — | — | — |
| Midas | 73.0 | 92.0 | — | 30–40% | ✅ |
| mnemos | — | — | — | — | ✅ |
| Engram Alpha | — | — | — | — | — |
| Fullerenes | — | — | — | 64% | ✅ |
| VIR | — | — | — | — | — |
| fidelis | — | 83.2 (R@1) | — | — | ✅ |
| Noosphere | — | — | — | — | — |
| Kage | — | 96.17 (R@5) | — | — | ✅ |
| Continuity v2 | — | — | — | — | — |
| YesMem | 87.0 | — | — | ~30% proxy | ✅ |
| LWC | — | — | — | — | ✅ |
| pond | — | — | — | — | ✅ |
| Origin | 70.0 | 93.6 | — | — | ✅ |
| CommonGround | — | — | — | — | — |
| Mengram | — | — | — | — | — |
| ClawMem | — | — | — | — | — |
| omega-memory | — | 76.8 | — | — | ✅ |
| MoltBrain | — | — | — | — | — |
| ArcRift | — | — | — | — | ✅ |
| YourMemory | 59.0 | 89.4 | — | — | ✅ |
| Jumbo | — | — | — | — | — |
| icarus | — | — | — | — | — |
| MemLayer | — | — | — | — | — |
| Memory Palace | — | — | — | — | ✅ |
| Statewave | 0.905 | 0.967 | — | — | ✅ |
| AIPass | — | — | — | — | — |
| shodh-memory | — | — | — | — | — |
| ClickHouse Loom | 79.7 / 89.6 | 92.0 / 96.6 | — | 91% | ✅ |
| memorix | — | — | — | — | — |
| TeleMem | — | — | — | — | — |
| Octopoda-OS | — | — | — | — | — |
| Caura | 77.6 | 72.5 | — | 96.6% | ✅ |
| MemoMind | — | — | — | — | — |
| memoir | — | — | — | — | — |
| vestige | — | — | — | — | ✅ |
| second-brain | — | — | — | — | — |
| Memora | — | — | — | — | — |
| stash | — | — | — | — | — |
| Wax | — | — | — | — | — |
| context-infra | — | — | — | — | — |
| mem9 | 58.84 | — | — | — | ✅ |
| LightMem | — | — | — | — | ✅ |
| token-savior | — | — | — | -77% | — |
| nocturne | — | — | — | — | — |
| LangMem | — | — | — | — | — |
| mcp-memory-service | — | 86.0 (sess) / 80.4 (turn) | — | — | ✅ |
| deja-vu | h@1=0.74 | h@1=0.89 | — | ~250× vs grep | ✅ |
| opencode-mem | — | — | — | — | — |
| memanto | 87.1 | 89.8 | — | — | ✅ |
| memsearch | — | — | — | — | ✅ |
| MemMachine | — | — | — | — | ✅ |
| MIRIX | 85.38 | — | — | — | ✅ |
| Acontext | — | — | — | ~45% tool calls | — |
| MemoryBear | — | — | — | — | ✅ |
| memory-lancedb-pro | — | — | — | — | — |
| OpenMemory | — | — | — | — | — |
| m_flow | 81.8 | 89.0 | — | — | ✅ |
| ByteRover | 96.1 | 92.8 | — | — | ✅ |
| obsidian-mind | — | — | — | — | — |
| Honcho | 89.9 | 90.4 | — | 52% | ✅ |
| engram | — | — | — | — | — |
| MemOS | 75.80 | +40.43 (rel.) | +40.75 (rel.) | 35.24% | ✅ |
| EverOS | 93.05 | 83.00 | — | — | ✅ |
| memU | 92.09 | — | — | — | ✅ |
| ai-memory | — | — | — | — | — |
| Memvid | — | — | — | — | ✅ |
| Memori | 81.95 | — | — | 95% fewer | ✅ |
| Letta | — | — | — | — | ✅ |
| TencentDB-AM | — | — | 76.0 | 61% | — |
| agentmemory | — | 95.2 | — | 92% fewer | ✅ |
| Supermemory | — | 81.6 | — | — | — |
| Graphiti | — | — | — | — | — |
| Cognee | — | — | — | — | — |
| gbrain | — | — | — | — | — |
| OpenViking | 82.1 | — | — | 91% | ✅ |
| Nanobot | — | — | — | — | — |
| MemPalace | 88.9 | 96.6 | — | — | ✅ |
| hindsight | — | 91.4 | — | — | ✅ |
| Mem0 | 91.6 | 94.8 | — | — | ✅ |
| claude-mem | — | — | — | — | — |

*All benchmark scores are self-reported by the respective projects unless noted otherwise. Annotated values measure different metrics — (R@1)/(R@5) = retrieval recall, (sess)/(turn) = evaluation granularity, (rel.) = relative improvement over baseline — and are not directly comparable with plain accuracy scores.*

---

*Auto-generated from `data.js` via `build.js`. Do not edit this file directly.*
