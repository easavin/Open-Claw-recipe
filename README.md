# OpenClaw Personal Telegram Bot — One-Shot Setup Recipe

A complete, battle-tested recipe for setting up a hardened, self-healing personal AI Telegram bot using [OpenClaw](https://openclaw.ai) on macOS.

This isn't a quick-start guide — it's the **distilled output of a full day of trial-and-error debugging**, including every gotcha that costs hours to discover the first time. Hand the recipe to Claude Code (or any LLM with shell access) and it will run end-to-end.

## What you get after running the recipe

**Core (Phase 1–8):**
- A Telegram bot that responds in 4–10 seconds via Google Gemini 2.5 Flash
- Hardened config (`fs=workspace-only`, loopback bind, token auth, pairing-only DMs)
- An external supervisor that auto-recovers from stuck sessions, watchdog timeouts, and dead Telegram polling
- A pre-written `AGENTS.md` with safety rules, anti-bootstrap-chatter, and self-recovery rules
- Weekly automated security audit (template included)

**Optional add-ons (Section 9):**
- 🗣 **Voice transcription** via local Whisper (`brew install openai-whisper`) — send Telegram voice notes, bot auto-transcribes
- 📅 **Full Google Workspace** via Steipete's `gogcli` — Gmail, Calendar, Drive, Docs, Sheets, no third-party broker
- 📝 **Apple Notes** read access via `memo` CLI
- 🔎 **Web search** via Brave free tier
- 💬 **Slack** channel (bot token)
- ☀️ **Morning briefing** — Claude Code scheduled task, Mon-Fri, weather + calendar + email + curated news (HN, TechCrunch, Bloomberg, BBC, Guardian, NYT) with HTML formatting
- 🔌 **Mac always-on** via `pmset` — required for reliable scheduled tasks

Cost in practice: **~$1–5/month** for moderate personal use on Gemini Flash.

## Quick start

### Option A — Run with Claude Code (recommended)

In a fresh Claude Code session, paste:

> *"Set up an OpenClaw personal Telegram bot using the recipe at `path/to/RECIPE.md`. I'll provide the credentials it asks for."*

Claude Code will read the recipe, ask you for the 5 inputs (Telegram bot token, Gemini key, your Telegram user ID, your first name, machine specs), and execute the phases.

### Option B — Run manually

Open [RECIPE.md](RECIPE.md), substitute the placeholders (`<USER_GEMINI_KEY>`, `<USER_TELEGRAM_BOT_TOKEN>`, `<USER_TELEGRAM_ID>`, `<USER_PROJECT_DIR>`, `<USER_FIRST_NAME>`), and run the commands in order.

## What you need before starting

1. **macOS** with Homebrew installed (the recipe currently assumes macOS-specific tooling: `launchctl`, `pmset`, `stat -f`)
2. **Node.js 22.16+** (recipe will install via `brew` if missing)
3. **A Telegram bot token** — created via [@BotFather](https://t.me/BotFather)
4. **A Gemini API key** — from [Google AI Studio](https://aistudio.google.com/app/apikey), free, no card
5. **Your numeric Telegram user ID** — DM [@userinfobot](https://t.me/userinfobot) to get it

## The 20 anti-patterns the recipe encodes

Every one of these cost real debugging time. The recipe pre-empts all of them:

1. `sandbox.mode: "all"` silently requires Docker — gateway refuses every model call without it
2. `gemini-2.5-pro` hits OpenClaw's idle watchdog even on simple chat
3. `gemini-flash-latest` and `gemini-3-flash-preview` hallucinate tool args (`session: "current"`, `target: "agent:main"`)
4. `thinkingDefault: medium` (default!) makes Flash exceed the 30-second watchdog on meta queries
5. Inventing config keys — OpenClaw's schema is strict; `idleTimeoutSeconds` lives under a non-obvious path
6. AGENTS.md silently truncates past **12,000 characters** — rules you thought were live get dropped
7. `openclaw message broadcast` returns "ok" while Telegram silently drops the actual send
8. Telegram bots can only use a fixed allowlist of reaction emojis; most fail with `REACTION_INVALID`
9. Models promise async follow-up (*"I'll get back to you"*) — there is no async; the turn ends
10. ClawHub had ~12% of its skill registry compromised at one point — never install untrusted maintainers
11. Telegram channel streams intermediate scratchpad as visible messages unless you set `streaming.mode: "off"` — and `streaming` must be an object, not a scalar
12. Setting `BRAVE_API_KEY` enables web search **only** if `web_search` is also in `tools.alsoAllow` — same pattern for most provider-keyed tools
13. For a **single-user personal bot, `exec.security=full` (YOLO) is the intended default**, not "dangerous" — OpenClaw's own docs say so; the strict mode is for enterprise/shared
14. Use **`gogcli` for Google Workspace**, not Maton — Maton stores OAuth tokens on their servers; gogcli stores them locally in macOS Keychain
15. Google OAuth consent screen: pick **Internal** if you have a Workspace domain (no unverified-app warning); External + test users only if using a personal `@gmail.com`
16. **macOS sleep kills Claude Code scheduled tasks** — for a Mac mini used as a personal server, `sudo pmset -a sleep 0 disksleep 0 displaysleep 0 hibernatemode 0 standby 0` to never sleep (~$1/mo extra electricity)
17. **`openclaw skills` has no `uninstall` subcommand** — manual `rm -rf` + edit `~/.openclaw/openclaw.json`; the bot will hallucinate the command
18. **Two scheduling systems exist: Claude Code routines and OpenClaw cron** — the morning briefing lives in Claude Code, not ClawHub; don't confuse them
19. **`openclaw message broadcast` doesn't support `parse_mode`** — for HTML/bold formatting use direct Telegram API; read bot token from `~/.openclaw/openclaw.json` at runtime
20. **Bot will install wrong "morning-briefing" skills from ClawHub** — most are paid-license or weather-only; AGENTS.md must tell bot the brief is a Claude Code routine, not a skill

## What's in this repo

```
RECIPE.md       — the full recipe (run this top-to-bottom)
README.md       — this file
LICENSE         — MIT
.gitignore      — sensible defaults
```

The recipe inlines all the templates (config snippets, AGENTS.md text, supervisor script, launchd plist) as heredocs. There are no separate template files to keep in sync.

## What this repo does NOT contain

- Your bot's identity / memory / API keys (those live elsewhere, never here)
- An OpenClaw fork or vendored code (OpenClaw is installed via `npm install -g openclaw`)
- Platform support beyond macOS (Linux/WSL adaptations welcome via PR)

## Contributing

This recipe will keep improving as people use it and find new gotchas. PRs welcome — especially:

- Linux/WSL adaptations
- Updated model recommendations as OpenClaw and Gemini evolve
- New anti-patterns and the workarounds
- Better managed-OAuth setup paths for Google services

If you hit a problem the recipe doesn't predict, open an issue with the log excerpt and what you were doing. That's how the recipe got useful in the first place.

## License

MIT — see [LICENSE](LICENSE). Use, fork, share freely.
