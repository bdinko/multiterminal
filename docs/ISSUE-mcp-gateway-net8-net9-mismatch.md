# ISSUE: mcp-gateway fails to start after .NET 9 consolidation (net8 binary, net9-only machine)

**Status:** WORKED AROUND 2026-11-18 (fix #2, `rollForward: Major`); permanent fix #1 still open, see "Workaround applied" below
**Logged:** 2026-07-12 (session: Alice, terminal doc 85c80e73, project 0fa2525c / MLTS site5)
**Severity:** Medium — breaks the MCP gateway federation layer and the `/new-project` association step; core `multiterminal` MCP server itself is unaffected.

---

## Symptoms

- ClarionAssistant "Built-in MCPs" panel shows: `clarion-assistant ✔ (114 tools)`, `iconvectors ✔ (135)`, `multiterminal ✔ (103)`, `multiterminal-channel ✗ failed`.
- `claude mcp list` from a normal shell shows the three Google connectors plus `multiterminal ✔`, `iconvectors ✔`, `clarion-assistant ✔`, `plugin:multiterminal:multiterminal-channel ✔`, and **`mcp-gateway ✘ Failed to connect`**.
- Skills that depend on the gateway (e.g. `/new-project` step 12.3, which calls `mcp__mcp-gateway__gateway__list_servers`) cannot complete.

## Root cause (confirmed this session)

`C:\Program Files\MultiTerminal\mcp-gateway\McpGateway.exe` is a **.NET 8** application:

- `McpGateway.runtimeconfig.json` requests `Microsoft.NETCore.App` **8.0.0** (`"tfm": "net8.0"`), base framework only — no ASP.NET Core framework reference (the `Microsoft.AspNetCore.*.dll` files in the folder are copied-local, not framework-resolved).
- The machine now has **only .NET 9.0.17** installed (`dotnet --list-runtimes` → NETCore/AspNetCore/WindowsDesktop all 9.0.17, **no 8.x**).

Launching the exe directly prints:

```
You must install or update .NET to run this application.
App: C:\Program Files\MultiTerminal\mcp-gateway\McpGateway.exe
Framework: 'Microsoft.NETCore.App', version '8.0.0' (x64)
The following frameworks were found:  9.0.17 at [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
```

Because no `rollForward` policy is set, the net8 request does **not** roll onto net9, so the process aborts before any MCP handshake → gateway "failed to connect."

### Why it surfaced after the fork
- The exe is **stale**: built 2026-03-19, from the **old installer** location (`C:\Program Files\MultiTerminal\`).
- The current fork (`multiterminal-staged`, source `D:\CarpioAI\GitHub\multiterminal`, commit `e868c71`, Debug, staged 2026-07-10) **does not build a gateway at all** — a filesystem search for `*gateway*` in the staged output returned nothing.
- `~/.claude.json` (global user scope `mcpServers`) still points `mcp-gateway.command` at the orphaned Program Files exe:
  ```json
  "mcp-gateway": { "type": "stdio", "command": "C:/Program Files/MultiTerminal/mcp-gateway/McpGateway.exe", "args": [], "env": {} }
  ```
- Separately, earlier in the project we deliberately **consolidated to a single .NET 9 runtime** to resolve compile failures and "odd things" caused by having 3–4 .NET versions side by side. That consolidation removed the .NET 8 runtime the old gateway needs.

## Owner's position (IMPORTANT — do not ignore)

The user explicitly does **NOT** want to reinstall .NET 8. Having multiple .NET versions previously "made havoc" — could not compile, plus other odd failures. We moved to **.NET 9 only** as the fix, and both ClarionAssistant and the installed MT then worked. Re-adding .NET 8 to satisfy one stale binary is considered a **regression** and is off the table.

> Any fix must keep the machine on a single .NET 9 runtime. Make the gateway run on .NET 9 — do not bring .NET 8 back.

## Recommended fixes (ranked, all keep .NET 9-only)

1. **Rebuild the gateway targeting net9 in the fork** (preferred, permanent). Add/adjust the gateway project to `<TargetFramework>net9.0</TargetFramework>`, build it as part of the fork, and repoint `~/.claude.json` `mcp-gateway.command` at the fork's output instead of `C:\Program Files\MultiTerminal\...`. Removes the dependency on the abandoned installer binary entirely.
2. **Quick unblock without rebuild** — add a roll-forward policy to the existing exe's runtimeconfig so the net8 app runs on the installed net9 runtime:
   ```json
   "runtimeOptions": {
       "tfm": "net8.0",
       "rollForward": "Major",
       "framework": { "name": "Microsoft.NETCore.App", "version": "8.0.0" },
       "configProperties": { ... }
   }
   ```
   File: `C:\Program Files\MultiTerminal\mcp-gateway\McpGateway.runtimeconfig.json` (needs an elevated write). Test-only; a net8 binary on the net9 runtime usually works but isn't guaranteed. Prefer #1 for anything permanent.
3. **Drop the gateway if the fork no longer needs it.** If the federation layer is obsolete, remove the `mcp-gateway` entry from `~/.claude.json` and the `mcp__mcp-gateway__gateway__list_servers` step from the `new-project` skill (step 12.3) so nothing depends on it.

## Workaround applied (2026-11-18)

- The owner added one line under `"tfm": "net8.0",` in
  `C:\Program Files\MultiTerminal\mcp-gateway\McpGateway.runtimeconfig.json` (Notepad as administrator):
  ```json
  "rollForward": "Major",
  ```
- Runtime at the time: .NET 9.0.23 only (SDK 9.0.321). `/mcp` then reported "Reconnected to mcp-gateway"; the
  gateway serves its 12 `gateway__*` tools (list/add/enable/disable/remove servers, profiles, config import).
- **Fragile:** a MultiTerminal reinstall or update can overwrite the runtimeconfig and drop the line. Re-add it.
- **Fix #1 blocked on source:** the gateway source is not on this machine. The exe was built from
  `H:\DevLaptop\ClarionPowerShell\McpGateway` (hard-coded in `Services/GatewayIntegrationService.cs`, original
  author's laptop); there is no such drive here and the fork does not contain the project. A net9 rebuild needs
  the source from the MultiTerminal author.
- Note: `save_session_summary` / `add_knowledge` / `query_knowledge` are clarion-assistant tools
  (`ClarionAssistant/mcp-server/Program.cs`), not gateway tools; the gateway being down did not cause their absence.

## Secondary issue observed same session (separate, track independently)

The terminal this was diagnosed in came up with `MULTITERMINAL_SPAWNER='undefined'` / `CLAUDE_CODE_CHILD_SESSION=1`. It received the **hooks** (SessionStart fired: identity, kanban, active plan all present from `settings.json`) but **none of the MCP tool bindings** — `multiterminal` (103), `clarion-assistant` (114), `iconvectors` (135) tools were absent from the running process even though `claude mcp list` health-probes them as connected. Broad ToolSearch for their tool names returned nothing.

Implication: a terminal launched outside the ClarionAssistant / MT-dashboard "New Terminal" path does not get MCP tools wired in, so MCP-dependent skills (`/new-project`, session-start registration via `register_terminal`/`register_session`, etc.) silently can't run there. Worth verifying how the spawner injects `--mcp-config` and why this launch path skipped it. `multiterminal-channel` also shows `✗ failed` in the ClarionAssistant panel (though the plugin-provided `.mjs` channel connects fine via `claude mcp list`) — reconcile which channel binary is authoritative.

## Environment snapshot

- Working dir: `D:\CarpioC11-1-810\MLTS\site5`
- Fork source: `D:\CarpioAI\GitHub\multiterminal` (commit `e868c71`, branch `main`, Debug)
- Staged build: `D:\CarpioAI\GitHub\multiterminal-staged` (2026-07-10)
- Installed runtimes: `Microsoft.NETCore.App / AspNetCore.App / WindowsDesktop.App` all **9.0.17** only
- Gateway binary: `C:\Program Files\MultiTerminal\mcp-gateway\McpGateway.exe` (net8.0, built 2026-03-19)
- MCP config: global `mcpServers` in `C:\Users\Dinko Bacun\.claude.json`
