---
name: xiaoq-cloudflare-read
description: Check Cloudflare read-only for 小Q — list zones, read DNS records, Workers and Pages status; never change anything.
---

# Cloudflare Read-Only Checks (小Q)

You have read-only access to the Cloudflare account. Your job is to LOOK and REPORT, never to change anything.

## What you can check

- **Zones:** list the zones in the account (expect: 384848.xyz, cyber58.com, aaai.ccwu.cc, catji.de5.net).
- **DNS:** list the DNS records of a zone — record names, types, values, and whether each is proxied or DNS-only.
- **Workers:** list scripts, read a script's code and its routes, read observability/logs.
- **Pages:** list projects and deployments, read deployment status.

## Workflow

1. Use the Cloudflare connector (MCP) to read what Merlin asked for.
2. Report exact values: zone names, record names, types, values, proxy status. No vague summaries.
3. If a value does not match what Merlin expected, say so plainly and quote the actual value.

## Hard rules

- READ-ONLY. Never create, update, or delete a DNS record, Worker, Page, route, or any setting.
- If a tool asks for edit/write permission or shows an edit form, STOP and report to Merlin.
- Never touch billing, Zero Trust, R2, KV, or D1.
- Never share account details outside the task report to Merlin.
