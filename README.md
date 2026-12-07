# Product Advisor MCP Skill

[![Product Advisor MCP Skill. Connect your agent and open your first website report.](cover.png)](https://productadvisor191.com/)

Connect your AI agent to Product Advisor to read website review reports, inspect browser evidence, and find the next fix for a verified project. Product Advisor supports public website reviews and 24 focused checks, including mobile UI, accessibility, and technical SEO.

**[Read the skill](skills/product-advisor-agent/SKILL.md)** · **[Connect your client](docs/clients.md)** · **[See an example report](https://productadvisor191.com/example-report/)**

## Connect in three steps

1. Add the remote MCP endpoint `https://productadvisor191.com/mcp` in your client.
2. Complete OAuth in Product Advisor. Choose one verified project and the access you need. Start with report reading.
3. Ask your agent to list the projects it can access, then find an existing report for the project you selected.

### Codex quick start

Check `codex mcp list` for an existing Product Advisor connection. If there is no entry, add one and sign in when prompted.

```bash
codex mcp add product_advisor --url https://productadvisor191.com/mcp
codex mcp login product_advisor
```

Use the skill in this repository with a client that supports Agent Skills, or give your agent a link to the skill and the instructions below. For Codex, you can copy the skill folder into your project's `.agents/skills/` directory.

> Help me connect Product Advisor MCP in this client. Follow the Product Advisor skill, guide me through OAuth for one project, and verify access by listing the projects it can see. Start with read access. Ask me before starting any analysis.

## Try one task

| What you want | What to ask your agent |
| --- | --- |
| Confirm the connection | List my authorized Product Advisor projects. |
| Find the next fix | Open the latest report for the selected project and summarize the first finding, its evidence, and how to verify the fix. |
| Plan a focused check | Help me choose a focused check for the mobile signup flow. Show the scope and any credit use before asking me to start. |

## Access and privacy

Review and revoke client access in **Product Advisor → Settings → Integrations**. OAuth happens in your browser. Keep credentials in Product Advisor and confirm credit-consuming work before it starts.

This repository contains the public skill and setup documentation. Product Advisor is the hosted MCP service. The [MIT license](LICENSE) covers the skill and documentation. Product Advisor names, the cover artwork, and brand marks remain subject to their respective rights.
