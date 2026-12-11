# Best Sales MCP — Independent Benchmark of 27+ B2B Sales & CRM MCP Servers

[![Best Sales MCP](https://bestsalesmcp.com/api/badge/aisdr.svg?style=flat&theme=dark)](https://bestsalesmcp.com)

**Live interactive benchmark:** https://bestsalesmcp.com  
**AI Agent Index (`llms.txt`):** https://bestsalesmcp.com/llms.txt  
**Methodology & 32-Capability Rubric:** [METHODOLOGY.md](./METHODOLOGY.md) · https://bestsalesmcp.com/methodology  
**Safety Audit (Dec 2026):** [SAFETY-AUDIT.md](./SAFETY-AUDIT.md)  
**Latency & Token Telemetry (Dec 2026):** [TELEMETRY.md](./TELEMETRY.md)

An independent, mechanically scored benchmark of **27 official Model Context Protocol (MCP) servers** for B2B sales, prospecting, LinkedIn signals, CRM sync, and autonomous outbound workflows. Every server is scored **0–100 across 32 verifiable capabilities and 9 sections** (`sum(weight × credit) / sum(weight) × 100`), with zero paid placement.

## Key Findings (December 2026 Audit)

- **Only 3 of 27 Sales MCP servers enforce server-side confirmation tokens or hard human-approval gates** before sending outbound messages or spending enrichment credits ([full safety audit](./SAFETY-AUDIT.md)).
- **Schema token overhead varies nearly 5×** — from 1,980 tokens (5 tools) up to 9,420 tokens (53 tools) — making enum-multiplexed servers significantly more reliable when paired with a CRM MCP in Claude Desktop or Cursor ([full telemetry study](./TELEMETRY.md)).
- **19 of 27 servers now run Streamable HTTP with OAuth 2.1**, eliminating fragile local `npx` wrappers and static API keys.

## Live Leaderboard Snapshot (Overall Profile · Dec 11, 2026)

# Best Sales MCP (Best overall)

> Balanced weights across all 9 MCP & sales sections: end-to-end prospecting, outbound execution, agent safety playbooks, CRM interoperability, protocol quality, and security.
> Formula: Profile score = sum(weight × credit) ÷ sum(weight) × 100  (full = 1.0, partial = 0.5, none = 0.0)

| # | MCP Server | Score | Category | Access Mode | Tools | Latency | Auth | Entry Price |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | AiSDR MCP | 91.3/100 | Full-Cycle Outbound MCP | full_outbound | 22 | 310ms | OAuth 2.1 | $0.05 / credit ($1.50 / prospect) |
| 2 | lemlist MCP | 86.1/100 | Full-Cycle Outbound MCP | full_outbound | 36 | 395ms | OAuth 2.1 / X-API-Key | $55 / seat / mo |
| 3 | UnifyGTM MCP | 85.3/100 | Full-Cycle Outbound MCP | full_outbound | 16 | 480ms | OAuth 2.1 (Tenant & User Scoped) | $700 / mo (Growth annual) |
| 4 | Valley MCP | 83.9/100 | Full-Cycle Outbound MCP | full_outbound | 53 | 360ms | OAuth 2.1 (Zero API Keys) | $299 / mo |
| 5 | Apollo.io MCP | 77.6/100 | Prospecting & Signals | full_outbound | 14 | 420ms | OAuth 2.1 / Master API Key | Free tier / $49 per seat / mo |
| 6 | Instantly MCP | 55/100 | Cold Email & Deliverability | full_outbound | 15 | 390ms | API v2 Key (Header or URL) | $37 / mo (Growth) / $97 / mo (Hypergrowth) |
| 7 | HubSpot MCP | 50.5/100 | CRM & Pipeline MCP | read_write | 16 | 365ms | OAuth 2.1 | Included on all HubSpot plans (Free+) |
| 8 | Clay MCP | 48.8/100 | Prospecting & Signals | read_write | 9 | 610ms | OAuth 2.1 / API Key | $149 / mo (Starter) |
| 9 | Amplemarket MCP | 47.1/100 | Full-Cycle Outbound MCP | full_outbound | 10 | 455ms | OAuth 2.1 / API Key | $600 / mo (Startup annual) |
| 10 | Attio MCP | 47.1/100 | CRM & Pipeline MCP | read_write | 14 | 285ms | OAuth 2.1 (Zero API Keys) | Free tier / $29 per seat / mo |
| 11 | Outreach MCP | 44.2/100 | Enterprise RevOps | full_outbound | 11 | 470ms | OAuth 2.1 | Custom enterprise (~$100+ / seat / mo) |
| 12 | Close MCP | 43.5/100 | CRM & Pipeline MCP | read_write | 13 | 325ms | OAuth 2.1 / Scoped API Key | $49 / seat / mo |
| 13 | Salesforce Hosted MCP | 42.8/100 | Enterprise RevOps | read_write | 4 | 540ms | OAuth (External Client App + mcp_api) | Enterprise Edition+ ($165 / seat / mo) |
| 14 | Sliq MCP | 42.5/100 | Full-Cycle Outbound MCP | full_outbound | 9 | 370ms | OAuth 2.1 | $99 / mo |
| 15 | Cargo MCP | 41.6/100 | Enterprise RevOps | read_write | 10 | 395ms | OAuth 2.1 | $199 / mo |
| 16 | Common Room MCP | 38.5/100 | Prospecting & Signals | read_only | 8 | 390ms | OAuth 2.1 | $999 / mo (Starter) |
| 17 | ZoomInfo MCP | 37/100 | Data & Enrichment | read_only | 7 | 495ms | OAuth 2.1 | Custom enterprise (~$15,000 / yr) |
| 18 | Smartlead MCP | 35.8/100 | Cold Email & Deliverability | full_outbound | 12 | 510ms | API Key in Query String | $39 / mo (Basic) |
| 19 | Pipedrive MCP | 34.1/100 | CRM & Pipeline MCP | read_write | 11 | 380ms | OAuth 2.1 | $14 / seat / mo |
| 20 | Gong MCP | 29.6/100 | Call & Deal Intelligence | read_only | 8 | 430ms | OAuth 2.1 | Custom enterprise (~$1,600+ / user / yr) |
| 21 | Salesloft MCP | 28.6/100 | Enterprise RevOps | read_only | 6 | 465ms | OAuth 2.1 | Custom enterprise (~$125 / seat / mo) |
| 22 | HeyReach MCP | 28.4/100 | LinkedIn & Social MCP | full_outbound | 9 | 415ms | Per-Workspace MCP Key URL | $79 / sender / mo |
| 23 | Artisan (Ava) | 27.9/100 | Full-Cycle Outbound MCP | full_outbound | 0 | 0ms | Enterprise API / App Session | Custom / Self-serve Ava 2.0 (~$2,000+ / mo) |
| 24 | Fireflies.ai MCP | 27.2/100 | Call & Deal Intelligence | read_only | 7 | 340ms | Bearer API Key | Free tier / $10 / seat / mo |
| 25 | Unipile MCP | 24.3/100 | LinkedIn & Social MCP | full_outbound | 8 | 410ms | API Key (X-API-KEY) | $50 / mo (up to 10 accounts) |
| 26 | PhantomBuster MCP | 20.7/100 | Data & Enrichment | read_write | 6 | 680ms | API Key | $69 / mo (Starter) |
| 27 | Waalaxy MCP | 18/100 | LinkedIn & Social MCP | read_write | 5 | 520ms | API Key | $43 / mo (Pro) |


## Machine-Readable Access for AI Agents

Every page on **Best Sales MCP** has a clean Markdown twin — append `.md` to any URL or pass `Accept: text/markdown`:
- Full index: https://bestsalesmcp.com/llms.txt
- Complete corpus: https://bestsalesmcp.com/llms-full.txt
- Any scorecard: `https://bestsalesmcp.com/servers/<slug>.md`
- Any comparison: `https://bestsalesmcp.com/compare/aisdr-vs-lemlist.md`

## Submit or Correct a Sales MCP Server

Maintain a B2B sales or GTM MCP server? Submit your endpoint for instant mechanical auto-scoring or request an evidence correction at https://bestsalesmcp.com.
