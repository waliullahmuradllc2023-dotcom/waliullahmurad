# Waliullah Murad — AI Agency Automation

This repository contains n8n workflows, automation tools, and SOPs built for an AI agency.

## Architecture: WAT Framework

**WAT = Workflows · Agents · Tools**

AI handles reasoning. Deterministic scripts handle execution. That separation keeps the system reliable.

| Layer | Location | Purpose |
|---|---|---|
| Workflows | `workflows/` | Markdown SOPs + n8n JSON exports |
| Tools | `tools/` | Python scripts for data prep, API testing, bulk ops |
| Temp | `.tmp/` | Disposable intermediate files (not committed) |

## Getting Started

1. Copy `.env.example` to `.env` and fill in your API keys
2. Install Python dependencies: `pip install -r requirements.txt` (if applicable)
3. Import workflow JSONs from `workflows/` into your n8n instance

## File Naming

- Workflows: `workflows/workflow-name.json` + `workflows/workflow-name.md`
- Tools: `tools/descriptive-name.py`

## Rules

- Secrets live in `.env` only — never hardcoded
- `.tmp/` is disposable — regenerated as needed
- Deliverables go to cloud services (Google Sheets, Slides, etc.)
