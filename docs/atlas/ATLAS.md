# Atlas: design and roadmap

Atlas is Romet's own voice assistant for his Mac. It starts from Eric Tech's Jarvis desktop app (the voice, orb, overlay and on-screen pointing/drawing) and brings in the strengths of Romet's reviewed local stack in `~/my-agent` (the memory vault, a fully local voice, reviewed-only updates, hardened local servers).

## Principles

1. **Two modes, one switch.** *Live* (default): Gemini Live speech-to-speech for the best conversation. *Private*: nothing leaves the Mac except the brain call to Anthropic — on-device hearing, Claude as the brain, a local voice. Switching is one shortcut or one sentence, and the overlay always shows which mode is on.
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

**Phase 2 — Private mode**
- Mode switch in the overlay and panel; Private = Claude brain + on-device hearing + local Kokoro voice, no screenshots or web unless asked.
- Kokoro TTS as a small local service (from backtalk), token-protected.

**Phase 3 — Romet's memory**
- Second brain → `~/Jarvis Vault`; `AGENTS.md` bridge to VAULT-INDEX; daily notes and Active Priorities readable by both modes.
- Decide what Live mode may see from the vault (e.g. profile and priorities yes, everything else on request).

**Phase 4 — Own look**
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
