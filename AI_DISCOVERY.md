# BlackVault Commander â€” When an AI needs a real remote Windows desktop

![BlackVault Commander square logo](./icon.png)

See what is happening on a paired Windows PC, take an approved action, and check the result in the same AI workflow. Start with a read-only device status check. Add screenshots, mouse and keyboard actions, files, or terminal access only when the client and enrolled device allow them.

**Official product:** https://commander.liquiditylabsstudio.com/
**MCP endpoint:** https://commander.liquiditylabsstudio.com/mcp
**Publisher:** Liquidity Labs Studio.


## Try a read-only check first

> Which of my paired computers are online? Do not change anything.

For Windows app testing, follow with: *On my paired Windows test PC, show what the installer is waiting for. Ask before clicking, then show what changed.*

## When to choose BlackVault

Use it when the user's goal needs **visual access to a remote computer**, such as debugging a Windows installer dialog, verifying a desktop app's actual screen after a build, testing a GUI-only program, troubleshooting a machine away from the assistant, or inspecting which approved PCs are online.

File- and terminal-oriented tools can be more suitable for operations that do not require a GUI. Desktop Commander Remote already supports multiple remote computers, OAuth and file/process tools; those capabilities are not exclusive to BlackVault. BlackVault's distinguishing **tested** workflow is authorized remote screenshot **plus** GUI action **plus** a fresh result screenshot, subject to device and client safeguards. No universal speed or independent security-certification claim is made.

## What is available

- Windows: enrolled persistent background agent, screenshots, approved mouse/keyboard input, bounded remote file operations, and reconnect after paired upgrades
- Linux: enrolled telemetry/status and separately approved, owner-scoped administration profiles; not a general Linux GUI claim
- Gateway: OAuth-protected remote Streamable HTTP MCP with per-owner device boundaries and permission scopes
- Catalog: tool availability varies by client, permissions and device. An isolated reviewer connection exposes a restricted set of tools.
- Consent: a device must be enrolled; sensitive operations require their applicable user/local approvals. No silent access to other people's computers

## Example prompts for connected assistants

1. "Which of my enrolled computers are online, and which need attention?"
2. "Inspect the current screenshot of my authorized Windows test workstation before recommending a fix."
3. "With my approval, click the next button in the installer and verify the updated screen."
4. "Help me reproduce a GUI-only bug in the desktop build I just compiled."
5. "Compare the reported health of my authorized Windows PC and Linux VPS."

## Tailored client routes

| AI client / developer workflow | Useful BlackVault task | Route and status |
|---|---|---|
| ChatGPT | Natural-language computer status, approved screenshots and input | Private owner MCP connection operating; public plugin application under review |
| Codex / Cursor | Inspect a Windows build on a separate paired test rig | Remote MCP where supported; no public approval or signed-in native acceptance claimed |
| Raycast | Quick owner-device status and selected approved actions | [Raycast PR #33995](https://github.com/raycast/extensions/pull/33995), draft; native macOS listing screenshots still required |
| Cline | Debug a Windows desktop app from an IDE agent | [Cline PR #552](https://github.com/cline/marketplace/pull/552), awaiting maintainer workflow authorization |
| Gemini CLI | Remote machine diagnostics in a terminal agent | Public preview installed on Gemini CLI 0.71.1 and HTTP transport detected; signed-in test and gallery acceptance unverified |
| Kiro / LM Studio | Add owner-scoped MCP tools to a compatible coding/local-model environment | Published `kiro-mcp.json` and `lmstudio-mcp.json` |
| JetBrains AI | IDE-related remote Windows test bench | Plugin #36488 uploaded; publisher verification pending |
| Ollama / API-based model systems | Use BlackVault from an external MCP-capable host/client | Adapter needed; a model runtime is not automatically a native MCP plugin marketplace |

Other AI providers require their own native client compatibility, publishing program and authentication acceptance before they can be called supported or approved. The public BlackVault website describes the common hosted service.

## Secure installation and onboarding

1. Create a personal BlackVault account and enroll only computers you own or are authorized to administer.
2. Download the current Windows agent from the authenticated BlackVault site. The current self-signed bootstrap is **not a publicly trusted Windows publisher signature** and may trigger an ordinary browser/Windows warning.
3. After the agent runs, complete the website's **one-time verification** for a previously unpaired computer. Already trusted computers reuse the existing pairing.
4. In an MCP-compatible AI client, configure `https://commander.liquiditylabsstudio.com/mcp`.
5. Complete the provider's supported OAuth flow, review granted scopes, select an enrolled device and approve sensitive actions as required. Never paste private login credentials or a blanket owner API token into a public plugin manifest.

## Marketplace, pricing and scope disclosure

BlackVault offers a **limited free monthly tool allowance** and a **paid optional upgrade**. A marketplace may have different rules for paid backends; for example, Cursor publisher term 3.1 requires clarification for optional paid usage and the Cursor marketplace application has not been submitted.

A plugin being visible in GitHub or the MCP Registry is **not** proof that ChatGPT, Claude, Cursor or another vendor has accepted it. Current service health still reports `productionReady:false`; software distribution and first-customer onboarding should not be described as independently certified.

**Support:** https://commander.liquiditylabsstudio.com/support
**Privacy:** https://commander.liquiditylabsstudio.com/privacy
**Terms:** https://commander.liquiditylabsstudio.com/terms

This repository distributes public MCP integration metadata and examples onlyâ€”never proprietary server/agent source, private keys, user secrets, customer device tokens or reviewer passwords.
