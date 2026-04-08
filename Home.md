# A.I.M. — Claude Code Edition

**"Treat your AI like a bot, not an oracle. Built by a gamer, for the trenches."**

☕ **Support the project:** [Buy Me a Coffee](https://buymeacoffee.com/brianv1981)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/Version-1.7.0-blue.svg)](https://github.com/BrianV1981/aim-claude/blob/main)
[![Platform](https://img.shields.io/badge/Platform-Claude%20Code-7C3AED.svg)](https://github.com/BrianV1981/aim-claude)

**A.I.M.** is an open-source engineering OS designed to cure the "Amnesia Problem" of autonomous AI agents.

---

> ⚠️ **ALPHA STATUS & THE [VIBE CODING](Benchmark-Vibe-Coding) ORIGIN**
>
>A.I.M. wasn't built by a machine learning researcher in Silicon Valley. It was built by a gamer who spent years writing macros and automation bots for MMOs. Asheron's Call, Star Wars Galaxies, SWTOR, and anything else with repetitive clicking or a second account that needed a buff bot.
>
> When you automate an MMO character, you learn quickly that you can't rely on "magic." You need rigid guardrails (GitOps/TDD), clearly defined scopes (roadmaps/plans/issue tickets), inventory management (context), and watchdog timers (context size) to reset the bot when it inevitably wanders off path. A.I.M. applies this exact philosophy to LLMs. Instead of trying to build a smarter brain, A.I.M. provides the operating system.
>
> **This project is radically transparent.** It is an Alpha Proof-of-Concept built entirely via "[vibe coding](Benchmark-Vibe-Coding)" — using the very exoskeleton it provides. The commit/issue history shows the iterations, the bug storms, the live patches against real API outputs. There is no VC-funded black box here. The plumbing is being battle-tested in public, and the architecture proves that a structured AI workflow can turn a non-coder into a systems architect.

📖 **Full Documentation:** [Read the Official GitHub Wiki](https://github.com/BrianV1981/aim-claude/wiki)
🚀 **Getting Started:** [Read the Step-by-Step User Guide](https://github.com/BrianV1981/aim-claude/wiki/User-Guide)
🎓 **Day 1 Tutorial:** [Build Your First Feature (Quickstart)](https://github.com/BrianV1981/aim-claude/wiki/Quickstart-Tutorial)
🛠️ **Engineers:** Hate biological metaphors? [Read the metaphor-free Technical Spec here](https://github.com/BrianV1981/aim-claude/wiki/Technical-Specification).

---

## 🛑 The Problem: The 50-Turn Spaghetti Code

If you let an AI agent code autonomously, it is brilliant for the first 10 turns. By turn 50, its context window is overflowing, it forgets your architectural rules, it hallucinates answers, and your repository degrades into unmaintainable spaghetti code.

The industry's answer is to build a bigger context window. That's giving a distractible worker a bigger desk.

A.I.M.'s answer is a strict Standard Operating Procedure, a memory sieve, and a leash.

---

## 🚀 The Solution: A Sovereign Exoskeleton

A.I.M. wraps around your CLI agent (Claude Code) and forces it to act like a disciplined Principal Engineer. It externalizes the agent's memory into a local SQLite database, automates its Git lifecycle, and prunes its thoughts while you sleep.

---

## 🧠 The Architecture (v1.7)

A.I.M. does not use a standard RAG pipeline. Its core insight is separating **what requires an LLM** from **what doesn't** — and ruthlessly offloading everything that doesn't.

### 1. The Zero-Token Python Engine (The Autonomic Layer)

This is A.I.M.'s primary architectural breakthrough, and it's what most memory frameworks miss entirely.

**The AI industry assumes memory management requires an LLM.** A.I.M. doesn't. The Tier 1 Harvester uses pure, deterministic Python — no LLM, no API calls, zero tokens — to strip raw terminal JSON noise down to a clean "Signal Skeleton," reducing token weight by up to 85% before an LLM ever touches the data.

Background scripts (`failsafe_context_snapshot.py`) silently index data, capture checkpoints, and scrub secrets. The AI doesn't think about any of this, just like you don't think about breathing.

**The Universal Hook Router:** A.I.M. employs a context-aware global router dispatch. This means you can run 5 different agents in 5 different project directories simultaneously. The router automatically detects the active terminal and routes the memory pipeline to that specific local `engram.db`, ensuring **zero cross-contamination** between concurrent workspaces.

**The Executive Guardrails (Anti-Drift):** A.I.M. actively monitors the agent's behavior via the `cognitive_mantra` hook. It tracks autonomous tool calls. At 25 actions, it injects a silent "Subconscious Whisper" to remind the agent of its mandates. At 50 actions, it forcefully halts execution and requires the agent to output a `<MANTRA>` block reciting its GitOps rules, completely washing away "Lost in the Middle" context degradation.

### 2. The Single-Shot Memory Compiler (The Conscious Mind)

The legacy 4-tier cascading memory has been completely demolished. Memory distillation is now strictly event-driven via the **Single-Shot Memory Compiler**. 

When a coding session concludes, a specialized LLM hook ([`hooks/session_summarizer.py`](https://github.com/BrianV1981/aim-claude/blob/main/hooks/session_summarizer.py)) wakes up, analyzes the raw transcript against your absolute guardrails (`CLAUDE.md`), and surgically edits the central `MEMORY.md` file in a single pass. No more intermediate logs. No more bloated pipelines. Just instant, distilled Epistemic Certainty.

**The Federated Brain (The Archipelago Model):** 
To eliminate the scaling bottleneck of a single monolithic database, A.I.M. now segregates memory across a federated fleet of purpose-built SQLite databases:
*   `project_core.db`: The live, hyper-local context of your active repository.
*   `global_skills.db`: Universal, cross-project scripts and tool definitions.
*   `datajack_library.db`: Massive, read-only documentation cartridges (e.g., the entire Django framework).
*   `subagent_ephemeral.db`: Isolated scratchpads for disposable subagents.

**The Obsidian Bridge & Remote Fleet:** 
Because the ultimate source of truth is just a physical Markdown file (`MEMORY.md`), A.I.M. allows you to offload the heavy LLM memory jobs to a secondary server. You simply sync the project folder to an Obsidian Vault, and a headless A.I.M. daemon on your local GPU rig watches for new session logs, compiles the memory, and syncs the updated `MEMORY.md` back to your primary laptop—giving you an infinitely scalable, cross-machine brain.

### 3. The Subconscious (Modular Hybrid RAG)

The permanent memory lives in the **[Engram DB](Layered-Engram-Architecture)** — a local SQLite database with two key properties:

**Hyper-Modular Infrastructure:** The Engram system is not locked to any specific embedding model. It defaults to free local `nomic-embed-text` for zero-cost offline usage, but the architecture is designed to be instantly swappable. The system is a fluid data stream, not a stone tablet.

**The Disposable Database:** The SQLite file is not the source of truth — it's a high-speed cache. If the database ever corrupts, `aim-claude sync` rebuilds it from scratch. The database is disposable; the text files are eternal.

**The "Photograph" Effect:** A.I.M. uses Hybrid Retrieval — dense vector embeddings for abstract "vibe" searches, paired with FTS5 lexical matching for exact variable names and error codes. When you hit the database with a specific string, the full context floods back.

---

## 🔥 Killer Features

### 🔀 Modular Cognitive Routing (The "A La Carte" Brain)

This is A.I.M.'s primary economic advantage over generic IDE wrappers.

Cursor and other tools force every background task through an expensive flagship model. A.I.M. decouples the "subconscious" from the "conscious mind":

- **The Frontal Lobe:** Keep a flagship model (**Claude Opus** or **Claude Sonnet**) as your active coding agent for complex reasoning.
- **The Subconscious:** Offload the heavy, repetitive background tasks to fast, inexpensive models like **Claude Haiku**.
- **The Free Offline Brain:** Route the entire background memory pipeline to a **Local Ollama (Llama-3)** instance on your GPU. A.I.M. automatically injects explicit guardrails into local models to prevent hallucination, enabling background memory management without incurring API costs.

The result: flagship intelligence at the terminal, fraction-of-a-cent models doing the filing.

### 🎯 The Matrix Agent (Plug-and-Play Specialists)

The ultimate goal of A.I.M. is not a generalist IDE. It is a **Matrix Agent**.

By combining a specific knowledge cartridge (`django_master.engram`) with a surgically constrained `CLAUDE.md` and a mandated workflow (forced `pytest` execution), you don't need the smartest model in the world. You need a model that can follow directions.

### 🔌 The DataJack Protocol ("I Know Kung Fu")

Package 10,000 pages of documentation into a single `.engram` cartridge. When another developer runs `aim-claude jack-in python.engram`, it executes a secure, parameterized SQLite insertion directly into their database. The agent wakes up with pre-calculated semantic recall of the entire library. Zero embedding calls. One person pays the compute tax once — the community inherits it.

```
> aim-claude jack-in python314.engram
[1/2] Unpacking cartridge...
[2/2] Downloading Math (Nomic Embeddings) into Subconscious...
[SUCCESS] I know Kung Fu. (503 knowledge sessions injected in 3.1s)
```

### 🐙 The GitOps Bridge

A.I.M. forces [atomic](Atomic-Architecture), traceable deployments:

- **`aim-claude bug "desc"`** — Creates a structured GitHub Issue with Commander's Intent and crash logs.
- **`aim-claude fix <id>`** — Spawns an isolated Git Worktree (`workspace/issue-x`) for concurrency and TDD.
- **`aim-claude push "msg"`** — Parses Conventional Commits, calculates SemVer bumps, auto-generates `CHANGELOG.md`.
- **`aim-claude promote`** — Merges the isolated feature into `main` and automatically deletes the Worktree.

AI agents are forbidden from raw `git commit` or `git push`. Every change is tied to an issue. Every regression is instantly revertible.

### 🛡️ The Context Collapse Shield

When Claude Code's context grows large, A.I.M. intercepts the lifecycle via hooks (`context_injector.py`, `cognitive_mantra.py`, `failsafe_context_snapshot.py`). The Signal Skeleton reduces token weight by up to 85%, ensuring the agent retains critical architectural context even after compression. The "Bouncer" script detects `[EPHEMERAL]` tags on temporary subagents and bans their noise from the long-term database.

### 🛑 Predictable Restraint (Anti-Rogue Execution)
A massive danger with modern, highly capable LLMs is their tendency to "auto-execute." A.I.M.'s rigid GitOps and behavioral hierarchy physically suppresses this instinct. The agent treats the operator as the explicit trigger, ensuring it never touches your codebase until you give the exact execution order.

### 🌐 Universal IDE Support (MCP)

The built-in MCP Server exposes the [Engram DB](Layered-Engram-Architecture) to any connected IDE — **Cursor**, **VS Code**, or **Claude Desktop** — without any platform-specific adapter code.

---

## 🛠️ The Command Suite

- `aim-claude init` — Setup wizard. Clean Sweep & Cognitive Guardrails.
- `aim-claude tui` — The Cockpit. Configure multi-provider LLM routing & Swarm integration.
- `aim-claude bug` — Creates a structured GitHub Issue with explicit Action Items.
- `aim-claude fix` — Spawns an isolated Git Worktree (`workspace/issue-<id>`) for concurrency.
- `aim-claude push` — Deploys changes atomically with Semantic Versioning.
- `aim-claude promote` — Merges code to main and dissolves the temporary Worktree.
- `aim-claude merge-batch` — Sequentially pulls and merges multiple remote GitOps branches.
- `aim-claude search` — Sub-millisecond Hybrid semantic/lexical search across project history.
- `aim-claude bake` — Compiles a directory of markdown files into an `.engram` cartridge.
- `aim-claude export` — Seeds a local `.engram` cartridge to the P2P [Sovereign Swarm](The-Sovereign-Swarm).
- `aim-claude jack-in` — Downloads and securely ingests an `.engram` magnet link.
- `aim-claude ingest` — Pulls human edits from your Obsidian Vault back into the AI's Brain.
- `aim-claude memory` — Run the memory distillation pipeline.
- `aim-claude commit` — Apply the latest memory proposal to the active architecture.
- `aim-claude reincarnate` — Triggers the automated Context Handoff protocol for bloated agents.
- `aim-claude crash` — Interactive Crash Recovery Protocol to salvage an interrupted session.
- `aim-claude update` — Safe one-command update without losing local memory.

---

## 🏗️ Installation (Linux / WSL)

> **Note:** A.I.M. currently requires Linux or WSL (Ubuntu). macOS support is on the roadmap.

### 1. Prerequisites

```bash
# Remove restricted snap utilities
sudo snap remove curl
sudo apt update && sudo apt install -y curl git python3-venv libfuse2t64 xdg-utils

# Install NVM and Node 20+
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
nvm install 20 && nvm use 20

# Install Claude Code and authenticate
npm install -g @anthropic-ai/claude-code
claude  # CRITICAL: Authenticate before proceeding

# Install Ollama for local embeddings
curl -fsSL https://ollama.com/install.sh | sh
ollama pull nomic-embed-text
```

### 2. Install A.I.M.

```bash
git clone https://github.com/BrianV1981/aim-claude.git
cd aim-claude
./setup.sh
source ~/.bashrc
aim-claude init
```

### 3. Configure

```bash
aim-claude tui  # Set your LLM providers, routing, and guardrails
```

For the complete deployment manual including Obsidian Vault setup, see the [Installation Guide](https://github.com/BrianV1981/aim-claude/wiki/Installation-Guide).

---

## 📖 Core Documentation

- [The Master Schema](https://github.com/BrianV1981/aim-claude/wiki/The-Master-Schema) — Full architectural map
- [Technical Specification](https://github.com/BrianV1981/aim-claude/wiki/Technical-Specification) — Metaphor-free engineering specs
- [Benchmarks](https://github.com/BrianV1981/aim-claude/wiki/Benchmark-Render) — Repeatable, raw-data-backed comparisons

---

### 🧬 The A.I.M. Ecosystem

- **[aim](https://github.com/BrianV1981/aim):** The Core Engine (Built for Gemini CLI).
- **[aim-claude](https://github.com/BrianV1981/aim-claude):** Adaptation for Anthropic's Claude Code. *(You are here)*
- **[aim-codex](https://github.com/BrianV1981/aim-codex):** Adaptation for OpenAI's GPT Codex (planned).
- **[aim-antigravity](https://github.com/BrianV1981/aim-antigravity):** The experimental GUI/MCP Desktop adaptation.

---

> *"Alcmaeon of Croton, Praxagoras of Kos, and Herophilus of Chalcedon were three Ancient Greek philosophers interested in the relation between the head and the body. Alcmaeon argued that the brain is the seat of intelligence, connected to the extremities of the body by poroi. Praxagoras suggested that the brain controls movement in the body, and posed the existence of neurons responsible for sending brain signals through the body. Herophilus used dissection to demonstrate the existence of a nervous system distinct from the vascular system, discovered nerves connected to inner organs and muscles, and distinguished between sensory and motor nerves."*
