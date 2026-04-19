# Architecture

A walkthrough of where this fork lands in Claude Code's plugin architecture, for anyone wanting the background before diving into `server.ts`.

## The three-layer picture

```
┌──────────────────────────────────────────────────────────────┐
│  Telegram (phone)                                            │
│  User sends: "what's the status"                             │
└────────────────────────────┬─────────────────────────────────┘
                             │ Bot API (HTTPS long-polling)
                             ▼
┌──────────────────────────────────────────────────────────────┐
│  bun server.ts  (this fork)                                  │
│  - polls getUpdates                                          │
│  - enforces access allowlist                                 │
│  - writes plugin_heartbeat every 15s            (patch 3)    │
│  - pumps sendChatAction every 4s                (patch 2)    │
│  - drops 'claude/channel/permission' capability (patch 1)    │
└────────────────────────────┬─────────────────────────────────┘
                             │ MCP over stdio
                             ▼
┌──────────────────────────────────────────────────────────────┐
│  Claude Code session (claude binary)                         │
│  - receives inbound messages as channel-source events        │
│  - exposes outbound tools: reply, react, edit_message, ...   │
│  - runs the LLM conversation                                 │
└──────────────────────────────────────────────────────────────┘
```

The plugin is the bridge. It holds two connections at once: one to Telegram's Bot API (outbound) and one to Claude Code (via MCP over stdio, bidirectional). Everything it does is shuffling data and control between those two sides.

## Claude Code plugins in 60 seconds

Claude Code has a plugin system loosely modeled on VS Code extensions:

- **Marketplaces** are collections of plugins. The default one is `claude-plugins-official` (Anthropic's). You can register additional marketplaces by pointing at a GitHub repo or a local directory in `~/.claude/settings.json → extraKnownMarketplaces`.
- **Plugins** live inside marketplaces. Each plugin has a `plugin.json` manifest and an implementation (usually TypeScript + Bun, sometimes just a skill definition).
- **Channels** are a specific kind of plugin that can push *inbound* messages into a session. The telegram plugin, imessage plugin, and a couple of others are channels. Regular plugins only expose tools.
- **Enablement** is per-user via `~/.claude/settings.json → enabledPlugins`. Flipping a plugin on here makes Claude Code pick it up for future sessions.
- **Activation** per session happens via `--channels plugin:NAME@MARKETPLACE` on the claude CLI invocation.

There's also a **channel allowlist** layer on top of enablement: by default only `claude-plugins-official` plugins are trusted to push inbound messages. Loading a fork (like this one) requires either `allowedChannelPlugins` (Teams/Enterprise setting) or `--dangerously-load-development-channels` on the CLI.

## What the plugin does — in code terms

The telegram plugin is a single Bun file (`plugins/telegram/server.ts`, ~1100 lines). Broadly:

**Initialization (lines 25-95)**
Reads the bot token from `$TELEGRAM_STATE_DIR/.env`, reclaims the `bot.pid` from any stale poller, registers safety nets for unhandled rejections.

**MCP server setup (lines 400-500)**
Declares capabilities — this is the block patch 1 touches. The `claude/channel` capability says "I produce inbound messages." Upstream also declares `claude/channel/permission` which opts in to permission-prompt relay; the fork drops it.

**Tool registration (lines 500-900)**
Registers `reply`, `react`, `edit_message`, `download_attachment`, etc. Each tool has a JSON-schema-validated input, maps to a grammy Bot API call, and returns structured output.

**Inbound handlers (lines 760-910)**
`bot.on('message:text')` and friends. Each one:
1. Validates the sender is on the allowlist
2. Builds a `<channel source="telegram" ...>` event
3. Pushes it into the MCP stream for Claude Code to consume

**Polling loop (lines 1020-1070)**
Grammy's `bot.start()` with a 409-retry wrapper that handles the case of a stale poller still holding the token slot.

**Fork patches** sit at specific points:
- **Patch 1** removes one key from the capabilities block (line 417 area)
- **Patch 2** wraps `reply`-path code with a `setInterval` that re-calls `sendChatAction` until the reply promise resolves
- **Patch 3** adds a top-level `setInterval` right after `writeFileSync(PID_FILE, ...)` (around line 70) that writes `plugin_heartbeat` every 15s

## Running under supervision

A headless Claude Code session serving a Telegram bot needs three layers of restart/health logic:

### Layer 1: a session wrapper script

A shell script that launches `claude` in a `while true` loop so it auto-restarts on exit. Something like:

```bash
#!/bin/bash
set -euo pipefail

HEALTH_FILE="$HOME/.claude/channels/health"

# Background heartbeat so the supervisor (layer 2) knows we're alive.
( while kill -0 $$ 2>/dev/null; do
    date +%s > "$HEALTH_FILE"
    sleep 30
  done ) &

# Auto-confirm the dev-channels warning prompt on every launch.
# --dangerously-load-development-channels shows an interactive menu; there's
# no env var to skip it on Max accounts. Enter selects "I am using this for
# local development".
( sleep 4 && tmux send-keys -t my-session Enter 2>/dev/null ) &

while true; do
  claude \
    --dangerously-skip-permissions \
    --dangerously-load-development-channels "plugin:telegram@grundex-plugins" \
    -n my-agent \
    || true
  sleep 3
done
```

### Layer 2: a tmux-session supervisor

A launchd-managed shell script that checks the tmux session exists, the pane has a live process, and the health file is fresh. If any of those fails, it kills the session and re-runs the launcher. This catches claude process crashes and long hangs.

### Layer 3: a plugin watchdog

The session supervisor can't see inside the bun subprocess. If the plugin freezes (hung event loop, stuck grammy handler), claude stays alive and reports healthy, but messages silently drop. That's what patch 3 (the heartbeat) is for — a separate watchdog reads `plugin_heartbeat`, and if it goes stale past ~90 seconds, kicks the session. Process-alive (`kill -0`) is not enough.

Reference implementation of all three layers lives outside this repo in a personal infrastructure project; happy to share privately if asked.

## Why not contribute these upstream?

- **Patch 1** is opinionated — the right default for most users is to keep permission relay on. Only users running `--dangerously-skip-permissions` benefit from dropping it. That's a policy call, not a bug fix.
- **Patch 2** probably belongs upstream. I'll open an issue eventually.
- **Patch 3** couples plugin observability to a specific external watchdog pattern. Upstream probably prefers generic observability (OpenTelemetry, structured logging) that works in any environment. The heartbeat file is the laziest possible signal — right call for a personal fork, wrong call for the official plugin.

Carrying them in a fork keeps the scope clean and avoids upstreaming-debate overhead for patches that are small enough to replay on each upstream version.
