# grundex-plugins

A small fork of [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) with targeted patches for running Claude Code in long-lived, headless, supervised sessions.

Published as a directory-source marketplace so it can be loaded from a local checkout without going through the public marketplace.

## What's in here

One plugin today: **telegram**, a fork of `claude-plugins-official/telegram` v0.0.5 with three patches. Each patch addresses a specific failure mode I hit running Claude Code inside a persistent `tmux` session with a launchd supervisor. The patches are small and independent — this isn't a rewrite, it's a reskin of the upstream plugin's behavior on three points:

| # | Patch | Why |
|---|-------|-----|
| 1 | Drop the experimental `claude/channel/permission` capability declaration | Sessions running `--dangerously-skip-permissions` receive no permission prompts from Claude Code, so the upstream's permission-relay path only generates noise ("Permission: Write / Allowed?" messages in Telegram) |
| 2 | Pump the typing indicator every 4s until a reply sends | Telegram's `sendChatAction` expires after ~5 seconds, so the indicator vanishes mid-response on any non-trivial task. The pump keeps it alive until the reply actually ships |
| 3 | Write a `plugin_heartbeat` file every 15s while the event loop is responsive | Process-alive checks (`kill -0`) can't tell a healthy bun from a frozen one. The heartbeat file lets an external watchdog detect hangs and restart the session before messages silently drop |

See [CHANGELOG.md](CHANGELOG.md) for the patch history with dates.

## Why a fork and not upstream contributions

The three patches sit on different axes:

- **Patch 1** is a policy decision that only makes sense for `--dangerously-skip-permissions` users. The default capability is right for most people — I don't want it for my setup.
- **Patch 2** is probably upstream-worthy and I'll open an issue at some point.
- **Patch 3** writes out-of-band state for an external watchdog. Upstream probably doesn't want opinionated observability baked into the plugin core.

Carrying them locally avoids upstreaming debates for patches that are opinionated enough that the right answer is "fork it." The tradeoff is maintenance burden when upstream ships a new version — see [Syncing with upstream](#syncing-with-upstream) below.

## Installation

Clone to a local directory:

```bash
git clone https://github.com/grundexco/grundex-plugins ~/Documents/Projects/grundex-plugins
```

Register the marketplace in `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "grundex-plugins": {
      "source": {
        "source": "directory",
        "path": "/Users/YOU/Documents/Projects/grundex-plugins"
      }
    }
  },
  "enabledPlugins": {
    "telegram@grundex-plugins": true,
    "telegram@claude-plugins-official": false
  }
}
```

## Usage

Launch Claude Code with the fork as a channel source. Because it's not on the default channel allowlist, use `--dangerously-load-development-channels`:

```bash
claude \
  --dangerously-skip-permissions \
  --dangerously-load-development-channels "plugin:telegram@grundex-plugins" \
  -n my-agent
```

The flag prompts once on every launch ("I am using this for local development / Exit"). For a headless wrapper that auto-confirms, see the session-wrapper example in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#running-under-supervision).

Everything else — `/telegram:access` skill for managing the allowlist, bot token in `~/.claude/channels/telegram/.env`, tool surface (`reply`, `react`, `edit_message`, `download_attachment`) — is unchanged from upstream.

## How it fits together

Claude Code plugins are MCP servers loaded with special capabilities. The telegram plugin specifically:

1. Polls Telegram's Bot API for inbound messages
2. Announces them to Claude Code via the `claude/channel` MCP capability
3. Exposes outbound tools (`reply`, `react`, etc.) back to Claude

The bun subprocess is what actually holds the Telegram connection; Claude's conversation talks to it over stdio. The three patches in this fork land at different layers of that stack — the permission capability in MCP handshake, the typing pump in the reply path, the heartbeat on a timer independent of polling.

More detail in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Syncing with upstream

```bash
UPSTREAM=~/.claude/plugins/marketplaces/claude-plugins-official/external_plugins/telegram
FORK=~/Documents/Projects/grundex-plugins/plugins/telegram

# Diff first to review what upstream changed
diff -ruN "$FORK" "$UPSTREAM" | less

# Replay the fork onto a fresh copy of upstream
rm -rf "$FORK"
cp -a "$UPSTREAM" "$FORK"

# Re-apply each patch (see CHANGELOG.md for the exact locations)
# 1. Remove 'claude/channel/permission': {} from the experimental block in server.ts
# 2. Add the 4s setInterval sendChatAction loop around reply sends
# 3. Add the 15s heartbeat setInterval writing $STATE_DIR/plugin_heartbeat

# Bump the version in plugins/telegram/.claude-plugin/plugin.json
# Format: <upstream-version>-grundex.<N>
```

Then restart any session that was running it.

## License

Apache 2.0, inheriting from upstream. See [LICENSE](LICENSE). Original work is copyright Anthropic, PBC; fork patches are copyright Mikey Grund. Third-party notices in [NOTICE](NOTICE).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). This is a personal fork, not a community-driven project — issues and PRs are welcome but response time isn't guaranteed.
