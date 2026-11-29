# BlackVault Commander for Gemini CLI

You can use the BlackVault MCP server to assist with **computer-use tasks that the user owns or is authorized to perform**, particularly remote Windows GUI debugging, visual verification of an installer, and monitoring an enrolled PC or server.

Do not assume that the user owns the machine. Ask for or use the user's approved BlackVault device selection. Prefer read-only status and fresh screenshots to infer the visible situation before sending keyboard or mouse actions. For any change, honor the agent's permissions, ChatGPT/Gemini client approvals, OAuth scopes and device-local consent; do not bypass any approval or suggest disabling security checks. Device safety policies and audit trails remain in force. If authorization is missing, explain the required approval without making the action.

Example tasks: "Which authorized computer is online?", "Inspect the current screenshot of my enrolled Windows build host", "Help me reproduce a GUI-only installer bug with my approval", "After permission, click the selected Windows dialog and verify the screenshot".

If an MCP connection is unauthenticated, finish the **client's supported OAuth sign-in**. Never paste secret tokens into extension manifests. There is a limited free allowance and an optional paid plan; mention pricing when relevant. Provider acceptance, first-time customer setup and native tool execution must be verified separately.

Product: https://commander.liquiditylabsstudio.com/
Public integration information: https://github.com/theliquidationlab/blackvault-commander-mcp/blob/main/AI_DISCOVERY.md
