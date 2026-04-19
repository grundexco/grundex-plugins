# Changelog

Fork patch history for `plugins/telegram/`. Versions track upstream version + `grundex.N` suffix, bumped once per patch so the plugin cache directory doesn't collide with upstream.

Unreleased work lives at the top.

## 0.0.5-grundex.3 — 2026-04-18

**Heartbeat file for external supervision.**

Added a 15-second `setInterval` in `server.ts` that writes the current epoch seconds to `$TELEGRAM_STATE_DIR/plugin_heartbeat`. The timer is `.unref()`-guarded so it doesn't hold the event loop open during shutdown, and one immediate write at startup gives a watchdog a baseline before the first interval fires.

*Why:* process-alive checks like `kill -0` can't distinguish a healthy bun from a frozen one (hung event loop, stuck grammy handler, deadlock). Observing a stale heartbeat file catches that failure mode. Pairs with the session-level supervisors shown in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#running-under-supervision).

## 0.0.5-grundex.2 — 2026-04-18

**Typing indicator pumped until reply sends.**

Extended the reply path in `server.ts` so `sendChatAction('typing')` fires every ~4 seconds while Claude is producing a response, rather than once on message receive.

*Why:* Telegram's `sendChatAction` only keeps the indicator visible for ~5 seconds. On any non-trivial task, Claude's response takes longer than that, so the indicator vanishes and the user sees nothing. Pumping until the `reply` tool actually sends gives honest visual feedback for the whole turn.

## 0.0.5-grundex.1 — 2026-04-18

**Initial fork: drop `claude/channel/permission` capability.**

Removed the experimental `claude/channel/permission` key from the `experimental` capabilities block in `server.ts`. Replaced with an inline comment explaining the rationale.

*Why:* Upstream declares this capability so Claude Code can relay tool-permission prompts ("Permission: Write / Allowed?") into Telegram. Sessions that run with `--dangerously-skip-permissions` never generate those prompts in the first place, so the relay has nothing to relay — the code path produces no signal either way for those sessions. Dropping the capability also stops the plugin from receiving `permission_request` notifications at all, which removes a class of noise from logs.

Version bumped to `0.0.5-grundex.1` so the plugin cache at `~/.claude/plugins/cache/grundex-plugins/telegram/0.0.5-grundex.1/` never collides with the upstream `0.0.5` cache.
