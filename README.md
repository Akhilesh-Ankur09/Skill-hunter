# Skill Hunter

The ultimate tool for discovering, vetting, and managing agent-ready skills from GitHub.

## Overview
Skill Hunter is an AI-powered agentic tool designed to scan GitHub for high-quality agent skill repositories, verify their compatibility with Hermes Agent standards (SKILL.md compliance), and track emerging automation trends.

## Features
- **Trend Scanning:** Scans GitHub for specific agent-skill keywords.
- **Auto-Vetting:** Automatically checks repositories for valid `SKILL.md` manifests.
- **Hermes Integration:** Exports discovered skills directly into your local `.hermes/skills/` directory.

## Getting Started
```bash
python3 scripts/setup.py
python3 skill_hunter.py --query "agent-skills"
```

## License
MIT
