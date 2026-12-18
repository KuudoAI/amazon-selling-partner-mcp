# Amazon Selling Partner MCP install notes for AI agents

This repository lists the Amazon Selling Partner MCP tools for inspection. The local stub refuses calls. Use a live connection to execute operations.

## Connect

### Managed MCP

Add `https://sp.kuudo.com/mcp` as a remote HTTP server in your AI client. Approve Kuudo sign-in in the browser and choose the intended organization.
Seller Central and Vendor Central share this URL. Authorize the intended Seller Central account separately and verify the account and marketplace with a read-only request.

[Connection steps](https://www.kuudo.com/docs/managed-mcp/selling-partner/) · [Choose a workflow](https://www.kuudo.com/agents.md)


### Private Cloud

Use the deployment hostname and credentials from the operator's secure client settings.

```json
{
  "mcpServers": {
    "amazon-selling-partner-mcp": {
      "url": "https://<your-host>/mcp",
      "headers": { "Authorization": "Bearer <your Kuudo API key>" }
    }
  }
}
```

Canonical product page: https://www.kuudo.com/features/amazon-selling-partner-mcp/
Docs: https://www.kuudo.com/docs/mcp-reference/amazon-sp-tools/
Client quick starts: https://www.kuudo.com/docs/

## Local: inspect the catalog only

```bash
npm ci
node src/index.mjs
```

`tools/list` returns 341 catalog entries. Every `tools/call` returns `isError: true` with setup guidance.
