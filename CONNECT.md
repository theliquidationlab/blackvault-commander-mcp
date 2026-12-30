# Connect BlackVault Remote Commander to an AI client

BlackVault Remote Commander connects an AI client to computers you have enrolled and authorized. On Windows, check device status, inspect a screen with permission, or verify an approved change. Linux devices support health monitoring, not desktop control.

## Connect through the published ChatGPT app

Follow the [phone and Windows setup guide](https://commander.liquiditylabsstudio.com/how-it-works) to verify your account and pair your PC. The Windows installer is self-signed. Stop if Windows cannot verify the publisher or shows a trust warning. Keep security protections on.

Once paired, [open BlackVault Remote Commander in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b073fae84148191ada8e700937d790a). Connect the same account if prompted, review the requested permissions and ask “Which of my enrolled Windows PCs are online?” You can check status without requesting screen access.

For manual MCP setup in other compatible clients, continue below.

## Discover the connector

- [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.theliquidationlab%2Fblackvault-commander/versions/0.3.3)
- [Glama](https://glama.ai/mcp/connectors/io.github.theliquidationlab/blackvault-commander)
- [M8ven Verified Publisher profile](https://m8ven.ai/mcp/theliquidationlab/blackvault-commander-mcp)
- [MCPTry](https://mcptry.com/servers/io.github.theliquidationlab/blackvault-commander)

A directory listing is not a sign-in test or a guarantee of compatibility with a particular AI app.

## First connection

1. Enroll a device at https://commander.liquiditylabsstudio.com/ and confirm it is online.
2. In a client that supports OAuth over Streamable HTTP, add [the Commander endpoint](https://commander.liquiditylabsstudio.com/mcp).
3. Sign in to your BlackVault account through OAuth. Don't paste a token or password into the client config.
4. Start with a read-only task: "List my enrolled BlackVault devices and tell me whether the Windows PC I selected is online."
5. Before changing anything, confirm the device and task. Do not enable automatic approval of writes just to make setup work.

## Remote client setup

Use [Streamable HTTP](https://commander.liquiditylabsstudio.com/mcp) with OAuth authorization code and PKCE (S256). Copy the URL into your client. Merge one example into your existing configuration and keep credentials out of shared files.

### Claude Desktop and Claude Code

In [Claude Desktop](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp), open Connectors → Add custom connector, enter BlackVault Commander and the endpoint, then connect and sign in. Your workspace administrator may need to enable connectors. The remote connector does not require a local process entry in `claude_desktop_config.json`.

For [Claude Code](https://code.claude.com/docs/en/mcp), run the command below. Open `/mcp` in Claude Code, select the server and authenticate.

    claude mcp add --transport http blackvault-commander https://commander.liquiditylabsstudio.com/mcp

### VS Code and GitHub Copilot

For the [Copilot harness](https://code.visualstudio.com/docs/agents/reference/mcp-configuration), use workspace-root `.mcp.json` or user-level `~/.copilot/mcp-config.json`. This portable example selects two read-only tools.

```json
{
  "mcpServers": {
    "blackvault-commander": {
      "type": "http",
      "url": "https://commander.liquiditylabsstudio.com/mcp",
      "tools": [
        "list_authorized_devices",
        "get_device_status"
      ]
    }
  }
}
```

For an existing VS Code Local harness workspace only, the editor-managed `.vscode/mcp.json` uses a different top-level key. The Local harness is deprecated.

```json
{
  "servers": {
    "blackvault-commander": {
      "type": "http",
      "url": "https://commander.liquiditylabsstudio.com/mcp"
    }
  }
}
```

Review the server definition before trusting it. Start the server and follow the browser authorization prompt.

### Cline and Kilo

In the [Cline extension](https://docs.cline.bot/mcp/mcp-overview), open MCP Servers → Remote Servers, enter the name and endpoint, select Streamable HTTP if prompted, and authorize in the browser.

For [Kilo](https://kilo.ai/docs/automate/mcp/using-in-kilo-code), merge this entry into your project's `kilo.jsonc`. Follow the OAuth notification when the server requests authentication.

```json
{
  "mcp": {
    "blackvault-commander": {
      "type": "remote",
      "url": "https://commander.liquiditylabsstudio.com/mcp"
    }
  }
}
```

### OpenAI Codex

Use the [Codex CLI](https://developers.openai.com/codex/mcp/) to add the server and confirm its configuration. Skip the login command if setup already completed browser authorization.

    codex mcp add blackvault-commander --url https://commander.liquiditylabsstudio.com/mcp
    codex mcp login blackvault-commander
    codex mcp list

### Verify the connection

1. [Create an account](https://commander.liquiditylabsstudio.com/signup), verify your email and sign in. Download the Windows installer from the account dashboard. Install it on your authorized PC, return to the dashboard and approve only the enrollment you recognize.
2. Review the [available scopes](https://commander.liquiditylabsstudio.com/.well-known/oauth-authorization-server). Start with `blackvault:status` for device discovery and status. Predefined diagnostics require `blackvault:diagnostics`.
3. Ask the client to list authorized devices. Confirm the expected computer and request its status. A visible tool list alone does not confirm account access or device pairing.

Free includes 10,000 completed calls. Pro costs USD 14.99 per month, subject to fair-use and session limits. Check [current plan details](https://commander.liquiditylabsstudio.com/pricing).

## Other clients

- **OpenCode:** [Guide and version-matched client config](OPENCODE.md). OpenCode 1.19.6 detected the endpoint and requested OAuth in isolated Windows QA.
- **Goose:** Use Settings → Extensions → Add custom extension → Streamable HTTP, or merge the entry from [goose-mcp.yaml](goose-mcp.yaml) under `extensions` without overwriting existing entries. Initial tools in this sample are device list and status only. Goose 1.61.1 loaded the config in isolated Windows QA; an authenticated tool call has not been verified.
- **Kiro and LM Studio:** See the existing install links in the [README](README.md). An install link is not marketplace approval.

## Troubleshooting

- An unauthenticated request is supposed to be rejected. Complete the client's OAuth flow rather than disabling authentication.
- If a device is not listed, check that it is online and belongs to the signed-in BlackVault account. Do not guess device IDs.
- Available actions depend on the client, granted scopes, device permissions, and any local approval requirements.

[Help and support](https://commander.liquiditylabsstudio.com/support) · [Privacy](https://commander.liquiditylabsstudio.com/privacy) · Liquidity Labs Studio
