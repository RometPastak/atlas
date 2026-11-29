# Atlas base: security review

Reviewed: EricTechPro/jarvis at `af7465f`, 2026-11-29. Four read-only passes (network egress, agent actions and permissions, native layer, build and supply chain), headline findings re-checked by hand. Nothing was built or run. Severity is for Romet's use on his own Mac; "before sharing" items only matter if Atlas is ever distributed.

**Covered in Phase 0 (below):** the `@kenkaiiii/*` 5.108.0 npm packages that hold the provider clients, OAuth, web search, the MCP client and the Claude Code binary download. **Not covered:** how the overlay and panel render model text (XSS surface), and the Claude Code binary itself.

## Phase 0: the @kenkaiiii packages (2026-11-29)

Downloaded from registry.npmjs.org with no install scripts run; all six tarballs match the lockfile's sha512 (`agent-home-sdk` 0.3.8, `gg-agent`/`gg-ai`/`gg-core`/`ggcoder` 5.108.0, `ink` 6.8.0-gg.2); none declares an install script. Reviewed what Atlas imports: gg-core (auth, models, paths, Claude Code binary), gg-ai (providers, redaction), gg-agent (agent loop), and only the `ggcoder/web` and `ggcoder/mcp` entry points plus their import closure (36 files). The ggcoder terminal UI and `ink` are not imported.

**Verdict: keep all pinned at 5.108.0, with the patches P1–P3 in Atlas's own code.**

Clean: no telemetry, analytics, remote config, licence or version checks, or beacons to the author in the paths Atlas uses. No eval / `new Function` / obfuscation / blobs. Tokens in `~/.gg/auth.json` written atomically, mode 0600. The Claude Code binary comes from `registry.npmjs.org/@anthropic-ai/claude-agent-sdk-darwin-arm64-0.3.321.tgz`, pinned (Claude Code 2.1.321), with a hard-coded sha512 checked before use. Never reads `~/.claude`, `~/.codex`, `~/.gemini`, keychains or browser data. gg-agent is a neutral loop with no tools of its own; it runs host tools directly, so Atlas's gates must stay inside each tool's `execute`. web_fetch: ≤5 redirects re-checked per hop by Atlas's DNS-resolving `guardFetch`, 5 MB cap, local Markdown conversion. The Anthropic side search talks only to Anthropic.

| # | Finding | Where |
|---|---|---|
| P1 | Claude Code inside Atlas runs with its telemetry and error reporting on: `claudeCodeEnv()` passes `process.env` and sets only `CLAUDE_CONFIG_DIR` and `DISABLE_AUTOUPDATER`; Atlas adds nothing. **Fix:** add `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, `DISABLE_TELEMETRY=1`, `DISABLE_ERROR_REPORTING=1` in `claudeCodeRoute`. | gg-core `chunk-T367MVTP.js:385-397`; `sidecar/sidekick.mjs:963-966` |
| P2 | Web search falls back to DuckDuckGo → DuckDuckGo Lite → Brave → Bing → Google (spoofed browser user-agent) whenever the Anthropic side search is unavailable or throws; Atlas passes no network policy. **Fix:** pass a policy, or refuse instead of falling back (Private mode: always refuse). | ggcoder `dist/tools/web-search.js:25,362-391,896`; `sidecar/tools.mjs:1032` |
| P3 | Every stdio MCP server inherits the sidecar's whole environment. `npx`/`uvx` servers download and run code on connect; the pre-launch threat check sends the package name to osv.dev / npm / PyPI. **Fix:** pass a scrubbed env; refuse `npx -y` / `uvx` unless pinned and approved. | ggcoder `mcp/client.js:639`; `package-threats.js:26-31,1310`; `resolve-stdio.js:338` |
| P4 | MCP OAuth tokens in plaintext `~/.gg/mcp-auth.json` (0600 only on create), shared with GG Coder; callback on fixed 127.0.0.1:41999 (state + PKCE checked). Atlas's `~/.gg` state is outside its data folder. | gg-core `chunk-GXOFTHM5.js:16`; ggcoder `oauth-provider.js:4,31` |
| P5 | Unused exports that would phone out if ever imported: `createAutoUpdater` (npm registry hourly + `npm install -g`), `TelegramBot`, `transcribeVoice` (Hugging Face). **Fix:** CI grep that fails on these names. | gg-core `dist/index.js:1196,1497,1540-1600` |
| P6 | Low: optional `GGAI_DUMP_REQUEST` writes full prompts to `/tmp`; ChatGPT sign-in (opt-in) sends a persistent host id; MiniMax/Xiaomi keys probed against several regions incl. CN (only if chosen). | gg-ai `dist/index.js:2933-2941`; gg-core `chunk-T367MVTP.js:585-860,1358-1436` |

## What is good

- No telemetry, analytics or crash reporting anywhere in the repo's code.
- In-app updater is genuinely off (`src-tauri/src/main.rs:1698`, `:1704`; plugin not registered `:1926`; no feed or key). The 6-hourly "update check" is local IPC to that disabled function, not network.
- No remote scripts or CDN assets; fonts are bundled; images reach the overlay as data URLs. Speech model pinned to one Hugging Face commit and SHA-256 checked (`sidecar/voicemodel.mjs:11-18`).
- Claude Code brain is spawned locked down: `tools: []`, `settingSources: []`, `strictMcpConfig`, only bridge tools allowed (`sidecar/claudecode.mjs:347-356`). It does not load any CLAUDE.md or hooks from its folder.
- Defaults hold: `allowActions:false`, `skipAllow:false` (`sidecar/sidekick.mjs:131`); `skipAllow` only works when actions are on.
- Keys stored in the macOS Keychain, passed on stdin (`sidecar/secrets.mjs`).
- No global key-swallowing: no `CGEventTapCreate` in Rust or Swift; modifier keys are polled.
- npm lock: 404 entries, all registry.npmjs.org with integrity hashes. Cargo: all crates.io, exact pins, no git deps.

## Findings

### High

| # | Finding | Where |
|---|---|---|
| H1 | No Content Security Policy and no Tauri capability file: every webview can call all 20 app commands; `sidecar_send` forwards any JSON to the agent. An injection into the overlay/panel = full control of an agent that can type, click and screenshot. | `src-tauri/tauri.conf.json:10,14`; no `capabilities/`; `src/main.rs:326-329` |
| H2 | Prompt injection can exfiltrate with actions OFF: `read_file` + `web_fetch` / `open` / draw photo & favicon URLs reach any public host with no yes. Secret denylist misses `~/.claude/.credentials.json`, `~/.codex/auth.json`, `~/.gemini/`, Claude Desktop's config (MCP env keys). | `sidecar/safety.mjs:15-26`; `tools.mjs:1036-1063`; `draw.mjs:479-528` |
| H3 | Model can create recurring unattended jobs with no confirmation (dormant until actions are on), and can answer an agent's yes/no on its own say-so. | `sidecar/tools.mjs:1141-1151`; `agents.mjs:568-572`; `sidekick.mjs:3126-3136` |
| H4 | `npm ci` runs install scripts (opensrc, protobufjs, onnxruntime-node, koffi, node-pty …) and trusts a single publisher (`@kenkaiiii/*`) for most of the agent. | `sidecar/.npmrc`; `package-lock.json` |
| H5 | `get.sh` installs the latest unsigned release with no checksum/signature and strips quarantine. | `get.sh:76,150-165` |

### Medium

| # | Finding | Where |
|---|---|---|
| M1 | With `skipAllow` on, protected paths (LaunchAgents, `~/.zshrc`, `Data/jobs.json`, `mcp.json`) fall to `cp`/`mv`/`tee`/`ln` as ASK → auto-yes. | `sidecar/safety.mjs:285-393` |
| M2 | New-file writes need no yes and miss auto-run locations (`~/.config/git/config`, `~/.claude/settings.json`, `site-packages/*.pth`, oh-my-zsh custom, IPython startup). A new `AGENTS.md` / `skills/*/SKILL.md` in the notes folder is loaded as instructions with no screening. | `safety.mjs:34-44,147-148`; `secondbrain.mjs:13-355`; `skills.mjs:60-113` |
| M3 | Persistent injection: `save_skill` has no confirmation; the automatic skill-learn and memory passes read tool results (web, screen). | `tools.mjs:1211`; `sidekick.mjs:1267-1283`; `brain.mjs:80-81` |
| M4 | Risky-click gate is label-only: `click_at` by coordinates, `fill` + `key Return` send with no yes; HANDS_OFF misses IDE terminals and devtools. | `tools.mjs:878`; `hands/main.swift:1268-1276,1901` |
| M5 | `open -a <any app>` works with actions off. | `tools.mjs:1052-1054` |
| M6 | MCP trusts the server's `readOnlyHint`; saved local servers start at launch regardless of allowActions. | `safety.mjs:639`; `mcp.mjs:276-283`; `sidekick.mjs:3171` |
| M7 | Gemini Live sends live mic audio, the full system prompt (memory, second brain, live state), screenshots and tool results to Google, on the `v1alpha` API; call stays open until ended. Chosen deliberately, but under-disclosed in PRIVACY.md. | `sidecar/live.mjs:23-27,166-168`; `livebrain.mjs:58`; `livecall.mjs:178-234` |
| M8 | Silent fallbacks: web search to DuckDuckGo → Brave/Bing/Google with no off switch; Codex CLI model refresh hits OpenAI at every launch if Codex is installed. | `tools.mjs:232-237`; `sidekick.mjs:699-706,2978,3204` |
| M9 | Skill install fetches from any https host before asking (asks only before writing). | `skills.mjs:178-262`; `tools.mjs:1190-1202` |
| M10 | Esc grabbed system-wide while on screen; every Ctrl+Opt press opens the mic and mutes system audio. | `src/voice.rs:206-234`; `voice/main.swift:985-1006` |
| M11 | Updater crate still compiled in; hardened runtime loosened for the whole bundle (allow-jit, unsigned-executable-memory). | `src-tauri/Cargo.toml:18`; `Jarvis.entitlements:10,12` |
| M12 | CI actions not pinned by SHA; Tauri CLI version floats; `bundle.sh` prefers any `esbuild` on PATH. | `.github/workflows/*`; `release.yml:96`; `bundle.sh:7-11` |

### Low

`npm audit fix` / `go env -w` classed SAFE (`safety.mjs:243,247`); draw buttons send a hidden `value` as the user's words (`sidekick.mjs:1127`); `rawReadOnly` not enforced for act_in_app or MCP filesystem servers; VoiceStudio loopback on 127.0.0.1:3900 has no auth (`voicestudio.mjs:11,111`); Node can come from PATH / `JARVIS_NODE` (`src/sidecar.rs:7-21`); `JARVIS_FAKE_AGENT` imports any path (`agentrun.mjs:113`); fetch-node.sh checks SHA-256 but not the GPG signature.

### Before sharing Atlas publicly

- `@anthropic-ai/claude-agent-sdk` (proprietary) is bundled into `dist/sidekick.mjs` — fine for personal use, conflicts with AGPL redistribution. Mark it external.
- Character looks imitate third-party IP: JARVIS (Marvel), "GlayOS" = GLaDOS (Valve), "Ultren" = Ultron (`sidekick.mjs:188-192`). Replace with Atlas's own.
- Art and icons credited "Art by Ken Kai" carry no explicit licence — replace or get permission.
- `beats/*.pcm` were generated with Fish Audio voices (`beats/make.mjs:1-3`) — re-record or drop.
- `slides/` (third-party logos, personal photos, unlicensed fonts) is not used by the app — delete.
- THIRD_PARTY_NOTICES.md is stale (versions, still says Roamies, misses tauri-plugin-dialog).

## Fix list, in order

0. ~~Read the `@kenkaiiii/*` packages~~ Done 2026-11-29: keep pinned (see Phase 0).
1. **Own identity:** product name Atlas, bundle id `com.rometpastak.atlas`, data folder `~/Atlas` (not `~/Jarvis`, which Eric's installed app uses — sharing it would mix and overwrite both apps' data).
2. **H1:** strict CSP (`default-src 'self'`, no inline script where possible), a capabilities file granting each window only the commands it uses, validate `sidecar_send` message types in Rust.
3. **H2/H3/M3/M5:** confirmation for `schedule_job`, `save_skill`, `answer_agent`, `open -a`; require a yes (or an allowlist) for `web_fetch` and model-chosen image URLs; add the missing secret paths; skill-learn pass off by default.
4. **H4/M11/M12:** `ignore-scripts=true` in `.npmrc`, remove `tauri-plugin-updater`, pin esbuild/Tauri CLI, SHA-pin CI actions, delete `get.sh`/`get.ps1`.
5. **M8 / P1–P3:** Claude Code telemetry off (P1); web search refuses instead of falling back to keyless engines (P2); scrubbed env and no unpinned `npx`/`uvx` for MCP (P3); setting to turn off the Codex probe, off in Private mode. Add the P5 CI grep.
6. **M1/M2/M6:** route `cp`/`mv`/`tee`/`ln`/`install` through `checkWrite`; extend NO_WRITE; screen notes-folder `AGENTS.md`/skills like installed skills; don't auto-start MCP servers with actions off.

## Phase 1 status (2026-11-30, branch `atlas-phase1`)

| Step | Status |
|---|---|
| 1. Own identity | **Done.** Atlas, `com.rometpastak.atlas`, data in `~/Atlas`, no migrations from `~/Jarvis` / `~/Roamies` / `~/.gg/sidekick`; helpers `atlas-*`; own keychain service. |
| 2. H1 webviews | **Done.** Strict CSP; app manifest + per-window capabilities (overlay 7, panel 3, guide 13 of 20 commands); `sidecar_send` allows each window only its own message types, overlay menu only "stop". |
| 3. H2/H3/M3/M5/M9 | **Done.** Always-asked: web_fetch (per site per session), schedule_job, save_skill, install_skill (before download and before save), open with a named app, answer_agent yes. Model-picked picture URLs: Wikimedia only, DNS-checked. Missing secret paths added. Skill learning off by default. |
| 4. H4/H5/M11/M12 | **Mostly done.** `ignore-scripts=true`; updater crate removed (and with it the Rust HTTP/TLS stack); `get.sh`/`get.ps1` deleted; Tauri CLI pinned at 2.13.0 locally; bundle.sh prefers the locked esbuild. **Open:** CI actions not SHA-pinned (CI is not used for Atlas builds). |
| 5. M8 / P1–P3 | **Done.** Claude Code telemetry/error reporting/non-essential traffic off; web search never uses keyless engines; local MCP servers get Atlas's keys blanked; npx/uvx/pipx need an exact version; Codex probe only with `"codex": true`. |
| 6. M1/M2/M6 | **Partly.** NO_WRITE extended (M2). **Open:** `cp`/`mv`/`tee`/`ln` through `checkWrite` (M1); screening notes-folder `AGENTS.md`/skills (M2); MCP auto-start with actions off (M6). |

**Known limitations after Phase 1**
- Sign-ins are shared with Eric Tech's Jarvis and GG Coder in `~/.gg/auth.json` (gg-core hard-codes `~/.gg`; no override). Signing out in one signs out the others.
- The overlay can still answer yes/no cards: that is its job. A script injected there could say yes to a pending question; the CSP and the absence of model text in `innerHTML` are what stand in the way.
- With no Anthropic side search, web_search answers "No search results … add a search engine host to the networkAllow setting". Atlas has no such setting; the honest answer is "sign in to Claude".
- Hardened-runtime entitlements (allow-jit, unsigned executable memory) still cover the whole bundle (M11, second half).
- Builds are ad-hoc signed (no Developer ID on this Mac), so macOS may ask for permissions again after a rebuild.
- Low items from the first review are unchanged.
