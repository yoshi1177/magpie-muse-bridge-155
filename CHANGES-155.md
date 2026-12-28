# Changes in this clone (Muse Code 1.5.5 + Windows)

This is a public clone of [DylanLIiii/magpie-muse-bridge](https://github.com/DylanLIiii/magpie-muse-bridge)
(MIT, see `LICENSE`) with the changes below, developed and verified on
2026-12-28 against a real Muse Code **1.5.5** (1.5.5-R11585.1) host on
Windows 10. Upstream pins Muse / SDK 1.4.14.

## Changes

1. **Muse / SDK 1.5.5**
   - `package.json`: `@muse-code/sdk` pinned to `1.5.5`.
   - `sdk-runtime.mjs`: `SDK_VERSION` set to `1.5.5`.

2. **`--trust-workspace` for `muse serve` (the 1.5.5 tool fix)**
   - In 1.5.5, MCP servers start only for a trusted workspace
     (`muse serve --help`: `--trust-workspace` — "load its skills and rules
     and start MCP servers"). Without it, sessions had an empty tool list
     (`unknown tool mcp__magpie__echo. Session tool ids: (none)`), no matter
     whether the MCP server was configured in host settings or session
     config. The bridge host serves only its own per-conversation temp
     workspace, so the flag is added to the serve arguments in
     `sdk-runtime.mjs`.

3. **Windows support**
   - `.mjs` / `.js` host and fixture scripts are spawned through
     `process.execPath` (Windows cannot spawn a shebang script directly:
     `spawn EFTYPE`).
   - `findMuse()` recognizes Windows installs: `muse.exe` / `muse.cmd` on
     PATH and `%LOCALAPPDATA%\Programs\muse`, resolving a `.cmd` shim to the
     sibling `muse-bin-<version>.exe`.
   - `linkAuth()` falls back to a hard link, then a copy, when a file symlink
     is not permitted (Windows without Developer Mode).
   - MCP settings entry uses the canonical `required: true` (plus
     `framing: "line_delimited_json"`).
   - Test fixes: `test-auth.mjs` probes via Node; the runtime-review fixture
     uses `fileURLToPath` instead of `URL.pathname` (which is `/C:/...` on
     Windows).

## Verification

- `npm run check` and `npm test` pass (fake host).
- Real-host `test-sdk.mjs` against a local fake upstream passes on Windows,
  including the MCP tool round trips, and normal use in VS Code via Magpie
  was confirmed on 2026-12-28.

4. **User text beside a live tool_result is delivered, not rejected (v8)**
   - Upstream throws `400 text beside a live tool_result` when the client
     sends user text in the same request as a pending tool_result (for
     example a steering message typed while a tool runs). The client then
     retries and fails the request. Now such text is collected and appended
     to the last tool result, marked
     `[user message sent while tool results were being delivered]`, so the
     model receives it in the same turn. Protocol notices keep their
     existing system-reminder channel.
