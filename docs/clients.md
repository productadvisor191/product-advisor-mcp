# Connect Product Advisor MCP

Use this endpoint in an agent client that supports remote MCP over HTTPS with OAuth.

```text
https://productadvisor191.com/mcp
```

Each client has its own setup and availability. Open **Settings → Integrations** in Product Advisor for the setup controls provided by your installation.

| Client | Start here |
| --- | --- |
| Codex | Check `codex mcp list`. Add the remote endpoint with `codex mcp add product_advisor --url https://productadvisor191.com/mcp`. If prompted, run `codex mcp login product_advisor`. [Codex MCP guide](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) |
| ChatGPT | In a workspace that allows custom MCP servers, add the endpoint as a custom connector and select OAuth. [ChatGPT setup guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) |
| Claude | Open **Customize → Connectors → Add custom connector**, enter the endpoint and choose automatic OAuth registration when offered. [Claude remote connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) |
| VS Code | Use **MCP: Add Server** from the Command Palette and select an HTTP server and your intended configuration scope. [VS Code MCP setup](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) |
| Grok web | Add a custom connector, enter the endpoint and complete OAuth sign-in. [Grok connectors](https://docs.grok.com/grok/connectors#custom-mcp-connectors) |

Complete OAuth in Product Advisor and check the client name, project and requested permissions. For a first connection, select one verified project and request report reading.

## First read-only check

Ask your agent to call `list_projects`. Choose the project you expect to see. Then ask it to list existing reports or open the latest one. The browser approval determines what the agent can see and do.

## When a connection needs attention

- **The client does not offer custom MCP servers.** Check the client's plan, application version and workspace policy.
- **The project is missing.** Check project ownership and the OAuth scope before asking for wider access.
- **Sign-in expired or permissions changed.** Open **Settings → Integrations** to review or revoke the old connection, then authorize again if needed.
- **The agent is ready to start an analysis.** Review the scope, price and access first, then confirm the run when ready.
