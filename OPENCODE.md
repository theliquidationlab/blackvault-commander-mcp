# BlackVault Remote Commander for OpenCode

Use BlackVault when a coding task depends on an actual enrolled Windows PC: check whether it is online, inspect its screen, or verify that an approved change took effect. Linux devices support device health monitoring, not desktop control.

## Connect a workspace
1. Enroll a computer you own or are authorized to manage in your BlackVault account.
2. For OpenCode 1.x, merge the `mcp` entry from `opencode-mcp-v1.json` into your workspace's `opencode.json`. Keep existing configuration. For newer installations, follow the OpenCode MCP guide for the correct configuration layout.
3. Run `opencode mcp list`. An initial `needs authentication` result is expected. Run `opencode mcp auth blackvault-commander` and sign in to BlackVault. Use your own account, or the dedicated account and VM for a review.
4. Start read-only: ask OpenCode to list your enrolled BlackVault devices and tell you whether the intended device is online. Do not approve a desktop action until you have checked the device and request.

**Validation:** OpenCode 1.19.6 found the production endpoint and requested OAuth on a clean Windows workspace. This check did not complete an authenticated tool call. No tokens or passwords are included in the sample.

**Docs:** https://opencode.ai/docs/mcp-servers/  
**Support:** https://commander.liquiditylabsstudio.com/support  
**Publisher:** Liquidity Labs Studio | liquiditystudio2@gmail.com
