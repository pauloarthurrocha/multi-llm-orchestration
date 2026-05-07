# 🧠 Multi-LLM Orchestration

> **Note:** This repository details the architecture, patterns, and guidelines of my multi-LLM workflow, designed for complex AI-driven development.

## 🛠️ The Architecture

Relying on a single LLM creates single points of failure and vendor lock-in. My workflow leverages multiple models based on their specific strengths:

*   **Google Gemini (Pro/Flash):** Used for large context window analysis, codebase mapping, and multimodal extraction.
*   **Claude 3.5 Sonnet / Opus:** The primary reasoning engine for architectural decisions, complex refactoring, and code review.
*   **Perplexity / Brave Search:** Employed for real-time technical research, competitor intelligence, and fact-checking.

## 🧩 Core Patterns

### 1. Context Engineering
Using tools like `Repomix` and `NotebookLM` to compress and persist project context across sessions, ensuring the LLMs never lose the "big picture".

### 2. Batch-Based Prompting
Coordinating changes in production code by dispatching atomic, batch-based instructions to agents.

*(More documentation on the implementation of these patterns will be added soon)*
