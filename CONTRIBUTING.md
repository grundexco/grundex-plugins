# Contributing

This is a personal fork. The bar for merging changes is: does it fit a headless, long-lived, `--dangerously-skip-permissions` session setup? If yes, I'm interested. If it's a patch that belongs upstream, file it against [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) instead.

## Style

- Each patch in the fork sits on a specific axis (capability, UX, observability). Keep them independent and small enough to re-apply cleanly when upstream ships a new version.
- Mark fork-introduced changes inline with a `// FORK:` comment block explaining the rationale. Future-me needs to know why a line exists after a year.
- Bump the version in `plugins/telegram/.claude-plugin/plugin.json` to `<upstream>-grundex.<N+1>` on each patch so the plugin cache doesn't collide.
- Add a `CHANGELOG.md` entry for every patch, with the `*Why:*` reason line. The history is the value.

## Upstream syncs

When the upstream plugin ships a new version:

1. Diff current `plugins/telegram/` against upstream.
2. `cp -a` upstream on top of the fork directory.
3. Re-apply each patch from `CHANGELOG.md` by hand. They're small enough to redo from memory or from the changelog entry.
4. Bump version to `<new-upstream-version>-grundex.1`.
5. Test: restart a session that uses the fork, confirm (a) messages flow, (b) typing indicator stays up during long replies, (c) heartbeat file updates every 15s.

## Issues / PRs

Welcome but response time isn't guaranteed. The fork exists for my own use; I maintain it when I notice something's broken in my setup.
