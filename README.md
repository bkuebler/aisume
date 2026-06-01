# AISUME (AI Super Memory)

A tool-agnostic, 4-level multi-stage memory architecture for AI assistants.

**AISUME** allows your AI tools to continuously build, share, and retrieve
knowledge across all your environments without context pollution or ecosystem
lock-in.

## 🛑 The Problems AISUME Solves

Current AI workflows suffer from severe limitations when used extensively
across different tools. AISUME was built to solve four critical problems:

1. **AI Amnesia & Siloed Knowledge (The Fragmentation Problem)**
   * **Problem:** If you use Claude Code in your terminal, Copilot in VS Code,
     and Gemini in your browser, they don't share a brain.
     You have to constantly repeat your preferences, project contexts, and
     past decisions.
   * **Solution:** A centralized, tool-agnostic memory backbone via the
     Model Context Protocol (MCP). All AI clients connect to AISUME as their
     single source of truth.

2. **Context Pollution & Token Waste**
   * **Problem:** Dumping your entire personal knowledge base or workspace into
     an AI prompt leads to "context pollution" (hallucinations, lost focus) and
     massive token costs.
   * **Solution:** AISUME's **4-Level Multi-Stage System** acts as a funnel.
     The AI reads a tiny, always-on index (Level 1) which points to domain
     files (Level 2). Heavy context is only pulled on-demand via semantic
     search (Level 3) or direct Obsidian Vault reads (Level 4).

3. **Domain Leakage & Security**
   * **Problem:** You want your AI to know your global coding style, but you
     *cannot* risk it mixing highly confidential corporate architecture (Main
     Job) with your personal projects (Side Hustle).
   * **Solution:** Strict domain partitioning. Global metadata is shared, but
     deep memory retrieval happens in isolated vaults. Corporate data never
     physically crosses into personal context windows unless explicitly requested.

4. **Ecosystem Lock-in**
   * **Problem:** Features like ChatGPT's "Memory" or Claude's "Projects" lock
     your valuable data into their proprietary web UIs.
   * **Solution:** AISUME is entirely Git-backed (Markdown) and self-hosted via
     Docker. Your memory belongs to you, is fully version-controlled, and
     seamlessly integrates with local Obsidian vaults.

## 🧠 The 4-Level Architecture of AISUME

* **Level 1 (Hot Memory):** Always-on Markdown index (max 200 lines).
  Acts as the global router.
* **Level 2 (Warm Memory):** Domain-specific files loaded on demand.
* **Level 3 (Semantic Memory):** Ogham MCP / pgvector for deep search across
  all past sessions.
* **Level 4 (Structured Truth):** Custom Obsidian Vault MCP for long-term
  storage, research, and architecture decisions.

## License & Commercial Use

AISUME is licensed under the **GNU AGPLv3**.

This ensures that the project remains genuinely open-source and free for
personal, academic, and internal use. However, if you intend to offer AISUME as
a managed service, SaaS product, or integrate it into a commercial proprietary
product where it is accessed over a network, you must comply with the AGPLv3
terms (open-sourcing your entire stack).

For commercial exceptions, enterprise integrations, or dual-licensing
inquiries, please contact me directly.
