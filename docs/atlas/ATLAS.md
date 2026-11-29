# Atlas: design and roadmap

Atlas is Romet's own voice assistant for his Mac: the one place he talks to, which works with all his agents. It starts from Eric Tech's Jarvis desktop app (the voice, orb, overlay and on-screen pointing/drawing) and brings in the strengths of Romet's reviewed local stack in `~/my-agent` (the memory vault, a fully local voice, reviewed-only updates, hardened local servers).

## The shape: Gemini is the voice, Claude is the brain (decided 2026-11-30)

```
 Romet ⇄ Gemini Live ─ real-time talk, interruptions, short replies
            │ tool calls
            ▼
         Atlas (this Mac) ── permission gates, cards, overlay, drawing
            │
            ├─ ask_claude ──► Claude with the full memory: answers in seconds
            ├─ send_agent ──► Claude background agents: research, organising, long tasks
            └─ code agents ─► Claude Code inside Romet's repos: coding work, reports back
```

- **Gemini Live gets a thin prompt:** Romet's name, Atlas's tone, how to use the tools. Not the vault, not memory, not agents' work. For anything personal or substantial it calls Claude.
- **Claude holds the memory** (the vault, profile, priorities, daily notes, Atlas's remembered facts) and does the work.
- **The data line:** what Gemini hears and says goes to Google (Romet's voice, the spoken answers). Memory, notes, code and agents' work go only to Anthropic, except what Claude puts into an answer Gemini speaks.

## Principles

1. **Two modes, one switch.** *Live* (default): Gemini Live speech-to-speech for the conversation, Claude behind it for memory and work. *Private*: nothing leaves the Mac except the brain call to Anthropic — on-device hearing, Claude as the brain, a local voice. Switching is one shortcut or one sentence, and the overlay always shows which mode is on.
2. **Data goes only where Romet chose.** Anthropic and Google, nothing else by default. Every other egress (web search fallbacks, photo cards, favicons, Codex probe, skills from the web) is off or asks first.
3. **Nothing new runs unread.** Updates come only from Romet's forks after he reads the diff; dependencies are pinned and installed without scripts.
4. **The agent asks before it acts.** Anything that persists (jobs, skills, MCP servers) or reaches outside (sending, fetching with data) needs a yes.

## What comes from where

| Feature | From | Notes |
|---|---|---|
| Desktop shell, overlay, orb, captions, panel | Eric's app (Tauri + Node sidecar) | Kept; rebranded; CSP and capabilities added (review H1) |
| Gemini Live voice (speech-to-speech) | Eric's app (`sidecar/live*.mjs`) | Live mode. Under-disclosed data flow documented in the panel (M7) |
| On-screen pointing, drawing, highlight-to-ask | Eric's app (`voice/ink.swift`, `draw.mjs`) | Kept; model-chosen image URLs need a yes (H2) |
| Screen awareness, app control ("hands") | Eric's app (`hands/main.swift`) | Off by default as now; click gate strengthened (M4) |
| Claude brain (Classic mode) | Eric's app (`claudecode.mjs`) | Already locked down; becomes the Private-mode brain |
| Hearing, on-device | Eric's app (Apple on-device speech) | Private mode requires on-device; refuse server fallback |
| Local speaking voice | Romet's stack (backtalk: Kokoro `bm_lewis`) | Wired in as a local TTS server behind Eric's VoiceStudio loopback slot, with a token (fixes L: unauthenticated 3900) |
| Memory | Romet's stack (`~/Jarvis Vault`, VAULT-INDEX structure) + Eric's second brain | Point the second brain at the vault; add an `AGENTS.md` there that defers to VAULT-INDEX.md; screen notes-folder instructions (M2) |
| Reviewed-only updates | Romet's stack (`check-upstream.sh` idea) | `upstream` fetch-only; updater crate removed (M11) |
| Server hardening pattern | Romet's stack (barehands/ai-visualizer Host checks) | Applied to any local listener Atlas adds |
| Hands board (webcam), browser faces | Romet's stack | Later, optional: as an extra window, if still wanted after Atlas's own UI |

## Roadmap

**Phase 0 — Trust the base** (before the first build)
- ~~Read the `@kenkaiiii/*` packages~~ Done 2026-11-29: keep pinned, patch P1–P3 in Phase 1.
- Build tools installed 2026-11-29: Node 24.22.3 (Homebrew node@24, keg-only), Rust 1.100.1 (rustup). Tauri CLI still to install, pinned.

**Phase 1 — Make it Atlas and make it safe** (first build) — done 2026-11-30 on `atlas-phase1`, see SECURITY-REVIEW.md "Phase 1 status"
- Rename to Atlas: product name, bundle id `com.rometpastak.atlas`, data folder `~/Atlas`, sign-in pages, voice helper names.
- Review fix list steps 2–6.
- Build from source, run, sign in to Claude and add a Gemini key.

**Phase 2 — Claude brain behind Live**
- Thin Live prompt: no memory, second brain or live state in what Gemini receives.
- `ask_claude` tool: Gemini asks, Claude answers with the full memory and Atlas's read tools; short spoken-length answer back.
- Background agents always on Claude (Claude Code route).

**Phase 3 — Romet's memory, through Claude**
- Second brain → `~/Jarvis Vault`; an `AGENTS.md` there that defers to VAULT-INDEX.md; daily notes and Active Priorities.
- Atlas's own remembered facts reachable by Claude, not put in Gemini's prompt.

**Phase 4 — Coding agents**
- An agent type that runs Claude Code inside a chosen repo with its own tools and permission mode, reports back by voice and card; Romet approves pushes.

**Phase 5 — Private mode**
- One switch: on-device hearing + Claude + local Kokoro voice (from backtalk), nothing to Google. For private conversations.

**Phase 6 — Own look**
- Replace third-party character looks and Ken Kai's art with Atlas's own; re-record or drop the Fish Audio beats; delete `slides/`.
- Required before Atlas is ever shared.

**Later ideas**
- Webcam hands board as an Atlas window.
- Idle hang-up for Live calls.
- Mark the Claude Agent SDK external so a public build is AGPL-clean.

## Coexistence with other installs

- Eric's Jarvis.app stays installed at `/Applications/Jarvis.app` with its data in `~/Jarvis`. Atlas never reads or writes there.
- Romet's original stack stays in `~/my-agent` until Atlas replaces it; the vault is shared by design.
- Atlas and Jarvis.app should not both run their talk chord at once (both default to Ctrl+Option): give Atlas its own chord.
