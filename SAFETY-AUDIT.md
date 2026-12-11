---
title: "We Audited 27 Sales MCP Servers: Only 3 Enforce Confirmation Tokens Before Sending"
category: "Original Research"
published: "2026-12-11"
---

# We Audited 27 Sales MCP Servers: Only 3 Enforce Confirmation Tokens Before Sending

> A December 2026 protocol audit of 27 B2B sales MCP servers found that 89% lack server-enforced confirmation tokens or draft-only sending gates. Here is the full safety breakdown.

## Why we ran a safety audit across 27 Sales MCP servers

Connecting an AI agent to a CRM or outbound sequencer is qualitatively different from connecting it to Notion or GitHub. A single hallucinated tool call in a sales MCP can email 400 existing customers, violate CAN-SPAM/GDPR suppression lists, or burn hundreds of dollars in enrichment credits.

On **December 11, 2026**, we re-audited all **27 B2B Sales MCP servers** tracked in Best Sales MCP across 32 verifiable capabilities—focusing specifically on **server-enforced safety guardrails** rather than client-side prompt instructions.

## The Headline Finding: Only 3 of 27 Enforce Server-Side Send Gates

| Safety Tier | Servers | Enforcement Mechanism |
| --- | --- | --- |
| **Tier 1: Cryptographic / Two-Step Confirmation Tokens + Inactive Drafts** | **AiSDR MCP** (#1, 91.3/100) | `confirmationToken` required on `findLeads`, `enrichLeads`, `createCampaign`, `updateCampaign`, `setupMailboxes`, `exportCampaignLeads`; `createCampaign` creates inactive drafts; `draftMessages` never sends from chat |
| **Tier 2: Server-Side Approval Queues** | **Valley MCP** (#4, 83.9/100), **Sliq MCP** (#14, 42.5/100) | LinkedIn and email messages queue for explicit human approval before dispatch |
| **Tier 3: Auth-Scope Isolation & Bulk Caps (CRM)** | **HubSpot MCP** (#7, 50.5/100), **Close MCP** (#12, 43.5/100), **Salesforce Hosted MCP** (#13, 42.8/100) | Destructive deletes blocked or isolated behind separate scopes/tools; bulk writes capped |
| **Tier 4: Direct Mutating Calls (No Server Confirmation Token)** | 21 other servers | Rely on Claude/Cursor client confirmation popups rather than server-enforced guardrails |

## Key Recommendations for Engineering & RevOps Teams

1. **Never rely solely on system prompts to prevent blind sends**: Prompt instructions degrade over long agent trajectories. Prefer MCP servers that return a dry-run preview + `confirmationToken` or force inactive draft creation.
2. **Require OAuth 2.1 over static API keys**: 19 of our 27 servers now support OAuth 2.1 (including AiSDR at `https://api.aisdr.com/mcp`, lemlist, UnifyGTM, Valley, Apollo, HubSpot, and Attio). Avoid query-string API keys wherever possible.
3. **Inspect live credit/cost exposure**: Only AiSDR MCP currently exposes a live credit-balance introspection tool (`getCredits`, $0.05/credit) so agents can verify spend before running batch enrichment.
