# BlackVault Commander MCP

**Using ChatGPT?**

Follow the [phone and Windows setup guide](https://commander.liquiditylabsstudio.com/how-it-works) to verify your account and pair your PC. The Windows installer is self-signed. Stop if Windows cannot verify the publisher or shows a trust warning. Keep security protections on.

Once paired, [open BlackVault Remote Commander in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b073fae84148191ada8e700937d790a). Connect the same account if prompted, review the requested permissions and ask “Which of my enrolled Windows PCs are online?” You can check status without requesting screen access.

**[Create a free account](https://commander.liquiditylabsstudio.com/signup?utm_source=github&utm_medium=referral&utm_campaign=setup_033) · [Sign in for the Windows agent](https://commander.liquiditylabsstudio.com/app) · [Download the AI setup kit 0.3.3](https://github.com/theliquidationlab/blackvault-commander-mcp/releases/download/setup-v0.3.3/BlackVault-Commander-Setup-Kit-0.3.3.zip)**

Verify your email, then select **Connect a computer** in your dashboard to download the Windows agent. Confirm your computer’s fingerprint before pairing. The [setup kit and checksum](https://github.com/theliquidationlab/blackvault-commander-mcp/releases/tag/setup-v0.3.3) include client configuration examples and instructions only. Open `START-HERE.txt` and choose one client. [Read the connection guide](CONNECT.md).

[![M8ven Score](https://m8ven.ai/badge/mcp/theliquidationlab-blackvault-commander-mcp-f4dya2?v=db37724559dc21269c9bd36260e1de0a)](https://m8ven.ai/mcp/theliquidationlab-blackvault-commander-mcp-f4dya2?s=readme)

**Remote desktop control for paired Windows PCs.** Use a compatible AI client to check device status, see the Windows screen, take an approved action, and verify what changed. OAuth sign-in and device pairing are required.

Official client integration documentation for the hosted BlackVault Commander service by Liquidity Labs Studio. This repository contains public configuration examples and usage guidance, not proprietary server source code.

## Connect
1. Sign up at https://commander.liquiditylabsstudio.com/ and enroll a computer you own or are authorized to manage.
2. In a client supporting remote Streamable HTTP MCP and OAuth, add https://commander.liquiditylabsstudio.com/mcp.
3. Complete OAuth and grant only the access you need. Approve operations locally where required.
4. Start with 'List my authorized devices' or 'Check device status'.

## Client setup guides

- [Continue](./CONTINUE.md): workspace configuration for Streamable HTTP.
- [OpenCode](./OPENCODE.md): setup and authentication checks for the native client.
- [Goose](./CONNECT.md): remote setup with read-only tools in the sample.
- [Qwen Code preview](./QWEN.md): public Git installation tested on Windows; authenticated tool execution is not yet verified.

These are installation paths, not claims of marketplace approval.

## Kiro and LM Studio

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=blackvault-commander&config=%7B%22url%22%3A%22https%3A%2F%2Fcommander.liquiditylabsstudio.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)
Use the remote configuration example in kiro-mcp.json for Kiro. LM Studio users can use the official one-click installer link below, or add the example in lmstudio-mcp.json.

[Add to LM Studio](https://lmstudio.ai/install-mcp?config=eyJ1cmwiOiJodHRwczovL2NvbW1hbmRlci5saXF1aWRpdHlsYWJzc3R1ZGlvLmNvbS9tY3AifQ%3D%3D&name=blackvault-commander)

## Security and support
Device discovery and diagnostics are scoped to the authenticated account. Further operations require the relevant scopes and device-local approval where applicable. Client support determines tool availability. No credentials are included in the examples.

Public MCP Registry ID: io.github.theliquidationlab/blackvault-commander

- Website: https://commander.liquiditylabsstudio.com/
- Support: https://commander.liquiditylabsstudio.com/support
- Privacy: https://commander.liquiditylabsstudio.com/privacy
- Terms: https://commander.liquiditylabsstudio.com/terms

Publisher: Liquidity Labs Studio. Contact: blackvault@liquiditylabsstudio.com.


## AI agents that need a real remote Windows GUI

![BlackVault Commander](./icon.png)

Explore [when to choose BlackVault for AI computer use](./AI_DISCOVERY.md), with examples, OAuth boundaries, provider routes and honest pricing disclosures.
