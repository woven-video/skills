---
name: add-sfx
description: Use when a video edit, motion graphic, app demo, reel, short, animation, or interface needs sound effects, audio cues, whooshes, impacts, beeps, glitches, camera sounds, applause, custom AI SFX, or local .wav files.
license: MIT
compatibility: Works with the hosted Woven SFX MCP connector (https://mcp.woven.video/sfx) or the offline local stdio server (woven-sfx-mcp, requires Node.js).
metadata:
  author: woven-video
  version: "0.3"
  site: https://www.woven.video/sfx
---

# Add SFX

Find free CC0 sound effects or generate custom sound effects with Woven SFX for video edits, motion graphics, and app demos.

## When To Use

- A video edit, reel, short, animation, product demo, or UI needs a sound effect.
- The user asks for a whoosh, pop, beep, glitch, impact, camera sound, applause, ding, scratch, or a custom sound cue.
- An edit plan already names sound ids and the files must exist locally before assembly or render.

Do not use this skill for background music, voiceover, lip sync, audio cleanup, or generated songs.

## Prerequisites

**MCP server configured** — skill install alone does not enable tools. Direct the user to [references/mcp-setup.md](references/mcp-setup.md), then restart the agent:

1. **Hosted Woven SFX connector (recommended):** `https://mcp.woven.video/sfx` — provides `search_sfx` (free 35 CC0 sounds), `quote_sfx`, `generate_sfx` (custom AI sound effects paid from Woven balance, `$0.05` up to 5s / `+$0.01/s` up to 30s, no subscription required), and `list_my_sfx`.
2. **Local stdio fallback (free CC0 catalog only, no sign-in):** `npx -y woven-sfx-mcp` — provides `sfx_search`, `sfx_pull`, and `sfx_list_installed`.

## Workflow (Hosted Connector: `https://mcp.woven.video/sfx`)

### 1. Search Free CC0 Sounds First

Always search the 35 free CC0 sounds before generating a paid custom sound. Prefer concrete sound words over editing abstractions.

```js
search_sfx({ query: "fast whoosh", limit: 5 })
search_sfx({ query: "camera shutter", limit: 5 })
search_sfx({ query: "short beep", limit: 5 })
search_sfx({ query: "glitch", limit: 5 })
```

Pick the closest result by `id`, `tags`, `duration_ms`, and `default_volume`. Coding agents can save the returned `download_url` directly into `./sounds/sfx/<filename>` with `curl -fsSL`.

### 2. Reuse Previously Generated Sounds

Before generating a new custom sound, check if the user already has a matching generated sound:

```js
list_my_sfx({ limit: 20 })
```

### 3. Quote and Generate Custom SFX (When No Free Sound Fits)

If nothing in the free catalog fits, check the exact price and balance with `quote_sfx`, tell the user what it costs before generating the first sound in a session or a batch, then call `generate_sfx`:

```js
quote_sfx({ duration_seconds: 2 })
generate_sfx({ prompt: "crisp mechanical keyboard spacebar click", duration_seconds: 1 })
```

- Pricing: `$0.05` for Auto or any duration up to `5s`, plus `$0.01` per additional second (rounded up) up to `30s` (`$0.30` max). No Woven subscription is required — paid from Woven balance (top-ups from `$5` at `https://woven.video/account`).
- **Never blindly retry `generate_sfx` on timeout:** call `list_my_sfx` first to check whether the sound already settled so the user is never charged twice.
- Save the returned `download_url` to disk using the returned `filename`.

## Offline Fallback Workflow (Local stdio `woven-sfx-mcp`, Free CC0 Only)

If the user connected the local stdio server instead of the hosted connector (no sign-in, 35 free CC0 sounds only):

- Project-local sound library resolves in order: `WOVEN_SFX_LIBRARY` env -> `sfx-library` in `.claude/project.md` -> `./sounds/sfx/` under cwd.
- Search with `sfx_search({ query: "camera shutter", limit: 5 })`.
- Pull into the local library with `sfx_pull({ id: "<sound-id>" })` and use the returned `localPath`.
- Verify cached files before assembly or render with `sfx_list_installed({})`.

## Search Hints

| Need | Good queries |
|---|---|
| Transition movement | `whoosh`, `fast whoosh`, `deep whoosh` |
| UI feedback | `beep`, `click`, `ding`, `notification` |
| Camera moment | `camera`, `camera shutter`, `camera flash` |
| Digital break | `glitch`, `scratch`, `record scratch` |
| Impact or emphasis | `impact`, `drop`, `thud`, `pop` |
| Crowd reaction | `applause`, `cheers`, `gasp` |

## Recording Results

When writing an edit plan or handoff, include:

- `id` — catalog sound id or generated sound id
- `filename` / `file` — audio filename from the tool result
- `localPath` or `download_url` — local cached path (or signed download link)
- `duration_ms` — clip length for timing
- `default_volume` — starting gain; adjust only when the mix needs it

## Common Mistakes

- Do not generate a paid sound before checking `search_sfx` (free CC0) and `list_my_sfx`.
- Do not blindly retry `generate_sfx` after a network timeout; check `list_my_sfx` first.
- Do not start from transition labels like `pull-in` or `fade`; search for the concrete sound you want.
- Do not guess catalog ids or filenames. Search first, then use the returned id or URL.
- Do not use Woven SFX for background music beds or voice tracks.
