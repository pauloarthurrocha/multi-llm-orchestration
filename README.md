# 🧠 Multi-LLM Orchestration & Context Engineering

> **Note:** This repository details the architecture, patterns, and guidelines of my multi-LLM workflow, designed for complex AI-driven development. I treat AI not as a chat interface, but as a distributed team of agents.

## 🛠️ The Architecture

Relying on a single LLM creates single points of failure and cognitive limitations. My workflow leverages multiple models based on their specific architectural strengths, orchestrated via CLI tools (OpenCode, Claude Code, Antigravity Desktop):

*   **Google Gemini (Pro/Flash):** Utilized via the `google-genai` SDK for massive context window analysis, codebase mapping, multimodal extraction (analyzing ad creatives/UI), and generating vector embeddings (`pgvector`).
*   **Claude 3.5 Sonnet / Opus:** The primary reasoning engine for architectural decisions, complex refactoring, and senior-level code reviews.
*   **Perplexity / Brave Search:** Employed for real-time technical research, competitor intelligence, and fact-checking before any code is written.

## 🧩 Core Patterns: Context Engineering

My workflow solves the two biggest problems in AI development: hallucination and context-loss (Lost in the Middle - LiTM).

### 1. XML-Based Context Density
All system prompts and agent rules (like `.agent/rules/PROJECT.md`) are structured using strict XML tags. Critical constraints ("Anti-Patterns" and "Frozen Stacks") are injected at both the beginning and the end of the prompt (Anti-LiTM technique) to ensure the agent never deviates from the approved architecture.

### 2. The Memory Bank Pattern
Instead of relying on chat history, state is persisted across sessions using Markdown files:
- `discovery-notes.md`: Dynamic state (what was done, decisions, next steps).
- `PROJECT.md`: Immutable rules (tech stack, branding, limits).
- `CONTEXT_SNIPPET.md`: Active task context.

### 3. Repomix Snapshots
Using `Repomix` to compress and persist the entire project context (codebase structure + key files) into optimized snapshots (`REPOMIX_SNAPSHOT.md`). This allows me to spin up a fresh agent session at any time with 100% accurate context of the current production state.

### 4. Agentic Workflows (Oh-My-OpenAgent)
Tasks are divided hierarchically:
- **Prometheus/Atlas:** Planners and architects.
- **Sisyphus:** Full-stack coding and execution.
- **Hephaestus:** Data engineering and infrastructure.
- **Momus:** QA, code review, and UI audits.

*(Configuration files and system prompts will be documented here shortly)*
