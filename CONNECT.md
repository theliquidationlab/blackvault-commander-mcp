# Connect BlackVault Remote Commander to an AI client

BlackVault Remote Commander connects an AI client to computers you have enrolled and authorized. On Windows, check device status, inspect a screen with permission, or verify an approved change. Linux devices support health monitoring, not desktop control.

## Discover the connector

- [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.theliquidationlab%2Fblackvault-commander/versions/0.3.2)
- [Glama](https://glama.ai/mcp/connectors/io.github.theliquidationlab/blackvault-commander)
- [M8ven Verified Publisher profile](https://m8ven.ai/mcp/theliquidationlab/blackvault-commander-mcp)
- [MCPTry](https://mcptry.com/servers/io.github.theliquidationlab/blackvault-commander)

A directory listing is not a sign-in test or a guarantee of compatibility with a particular AI app.

## First connection

1. Enroll a device at https://commander.liquiditylabsstudio.com/ and confirm it is online.
2. In a client that supports OAuth over Streamable HTTP, add https://commander.liquiditylabsstudio.com/mcp.
3. Sign in to your BlackVault account through OAuth. Don't paste a token or password into the client config.
4. Start with a read-only task: "List my enrolled BlackVault devices and tell me whether the Windows PC I selected is online."
5. Before changing anything, confirm the device and task. Do not enable automatic approval of writes just to make setup work.

## Client setup

- **OpenCode:** [Guide and version-matched client config](OPENCODE.md). OpenCode 1.19.6 detected the endpoint and requested OAuth in isolated Windows QA.
- **Goose:** Use Settings → Extensions → Add custom extension → Streamable HTTP, or merge the entry from [goose-mcp.yaml](goose-mcp.yaml) under `extensions` without overwriting existing entries. Initial tools in this sample are device list and status only. Goose 1.61.1 loaded the config in isolated Windows QA; an authenticated tool call has not been verified.
- **Kiro and LM Studio:** See the existing install links in the [README](README.md). An install link is not marketplace approval.

## Troubleshooting

- An unauthenticated request is supposed to be rejected. Complete the client's OAuth flow rather than disabling authentication.
- If a device is not listed, check that it is online and belongs to the signed-in BlackVault account. Do not guess device IDs.
- Available actions depend on the client, granted scopes, device permissions, and any local approval requirements.

[Help and support](https://commander.liquiditylabsstudio.com/support) · [Privacy](https://commander.liquiditylabsstudio.com/privacy) · Liquidity Labs Studio
