# BlackVault Commander for Devin Local and Devin CLI

Use this setup for the current Devin Local/CLI client. Team-managed registry policy may limit which servers can be used.

Add by CLI in the workspace:
    devin mcp add blackvault-commander https://commander.liquiditylabsstudio.com/mcp
    devin mcp login blackvault-commander

Alternatively, add the blackvault-commander entry from devin-mcp.json to the workspace MCP configuration; preserve your existing server entries. For Devin Local, check Customize > MCPs for connection status.

Sign in to your own BlackVault account in the browser. Leave tool approvals enabled. Start with a read-only test: list authorized devices and report the status of your test device. Nothing in the shared example contains tokens or automatically approves operations.

Status: public configuration based on the official Devin docs. Native signed-in tests and inclusion in a provider-managed directory are not yet verified.

Official Devin documentation: https://docs.devin.ai/cli/extensibility/mcp/configuration
