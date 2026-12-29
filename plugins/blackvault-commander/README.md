# Windows health triage for GitHub Copilot CLI

Is an unavailable build machine offline, inaccessible to this account or reporting stale status? This skill separates those cases before asking for a fixed diagnostic. It returns one manual next step and does not attempt remediation.

## Set up once

Use GitHub Copilot CLI with an eligible sign-in, a [Commander account](https://commander.liquiditylabsstudio.com/signup?plan=free) and a Windows PC already paired to that account with permission from its owner. This workflow is specific to the CLI. It does not configure VS Code or GitHub cloud agents.

Use a trusted checkout pinned to a reviewed commit. The CLI loads this marketplace directly from disk, so later edits will affect subsequent sessions. If liquidity-labs-studio is already registered, inspect its source first and do not replace it. From the repository root, inspect this directory and run the following in a clean profile. If commander-health already exists, inspect its origin and permissions before continuing. Do not overwrite another connection.

```sh
copilot plugin marketplace add .
copilot plugin install blackvault-commander@liquidity-labs-studio
copilot plugin list
copilot mcp add --transport http --tools list_authorized_devices,get_device_status,run_powershell_diagnostics commander-health https://commander.liquiditylabsstudio.com/mcp
copilot mcp list
```

The plugin contains one skill. Configure the server separately because the Agent Plugins v1 HTTP descriptor cannot express this tool filter. The filter limits client discovery. OAuth and Commander continue to enforce access. Direct local installs work in CLI 1.0.129 but are deprecated. Use this path only for evaluation. No marketplace listing is claimed. Start a fresh interactive Copilot session, inspect /skills list and use /mcp to authenticate commander-health through the normal browser flow. Accept only status and diagnostics. Stop if prompted for broader permissions. Review individual calls and keep approval prompts enabled.

## Try it

> /blackvault-commander:windows-health check whether my authorized Windows PC named Build PC is online. Status only.

> /blackvault-commander:windows-health investigate slow builds on Build PC. Ask before running the fixed diagnostic. Recommend one manual check.

Replace Build PC with your own dashboard alias. If two devices share it, provide the exact device ID privately. Never share a password, pairing code or access token. An offline result should skip diagnostics. A permissions failure should stop without guessing at device state. High utilization is a clue that needs corroboration.

## Remove

Revoke this connection in Commander, remove the dedicated server with `copilot mcp remove commander-health` and run `copilot plugin uninstall blackvault-commander@liquidity-labs-studio`, then `copilot plugin marketplace remove liquidity-labs-studio` only if you added that marketplace for this setup and no other plugin uses it. Verify with both list commands. Removing local files alone does not revoke a server grant.

[Copilot CLI plugins](https://docs.github.com/copilot/concepts/agents/copilot-cli/about-cli-plugins) · [Commander MCP guide](https://commander.liquiditylabsstudio.com/docs/mcp)
