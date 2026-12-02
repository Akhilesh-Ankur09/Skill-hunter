# Skill Hunter — Autonomous Skill Discovery & Safe Installation for Hermes Agent

**Skill Hunter** is an on-demand capability expansion workflow for **Hermes Agent** that searches GitHub repositories, audits candidate agent skills for prompt-injection or unsafe shell execution, and enforces a **human-in-the-loop Telegram approval gate** before installing anything into a local workspace.

---

## Why Skill Hunter?

Autonomous agents frequently encounter specialized tasks—lead scraping, schema auditing, PDF generation, or browser automation—that benefit from modular `SKILL.md` playbooks. Blindly pulling third-party skills from public repositories introduces supply-chain and prompt-injection risks.

Skill Hunter solves this by splitting skill acquisition into four controlled stages:

```text
User Request (Telegram / CLI)
        │
        ▼
┌───────────────────────────────┐
│ 1. GitHub Discovery           │  Searches repos for SKILL.md & tool manifests
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│ 2. Static & Security Audit    │  Inspects scripts, network calls & shell commands
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│ 3. Telegram Approval Gate     │  Pauses execution; sends risk summary to owner
└───────────────┬───────────────┘
                │  (Explicit "Approve" reply)
                ▼
┌───────────────────────────────┐
│ 4. Sandboxed Installation     │  Writes verified skill into ~/.hermes/skills/
└───────────────────────────────┘
