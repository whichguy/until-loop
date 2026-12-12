# Host hooks journal

A running record of which host loads which Until Loop hook file, the probes
behind each claim, and the changes made from them. Edit entries later rather
than deleting them; mark a superseded claim with the date and the reason.

## 2026-12-12: Grok's gates move to a Grok-only file

**Question.** Until Loop 0.10.1–0.12.1 ship one `hooks/hooks.json` that both
Claude Code and Grok load. Besides Claude's `SessionStart` (and, from 0.11.0,
its `Stop`) entry, it registers Grok's recovery gates on `SessionStart`,
`PreCompact`, `PostCompact`, `PreToolUse` (no matcher, so every tool call) and
`Stop`. An audit of the owner's Claude setup (`~/.claude/journal/2026-12-12/setup-cleanup.md`)
recorded these as costing Claude about 40–50 ms per tool call. Can Claude stop
loading them while Grok keeps them?

**How each host picks the file (probed).**

| Host | Rule | Evidence |
| --- | --- | --- |
| Claude Code 2.1.346 | Always loads `hooks/hooks.json`, plus any file its `.claude-plugin/plugin.json` names. | `claude --debug hooks`: "Read hooks.json for plugin until-loop … hooks/hooks.json". |
| Grok 1.0.106 | Reads the first of `.grok-plugin/`, `.claude-plugin/`, `.cursor-plugin/` `plugin.json`; a `hooks` path there **replaces** the default `hooks/hooks.json`. | Two-file probe plugin (manifest → `hooks/grok.json`, plus a default `hooks/hooks.json`), `grok --no-leader --plugin-dir … -p`: only the manifest file's hooks ran (`grokfile session_start`, `grokfile-stop stop` ×5); the default file's never ran. Precedence order is in the binary's manifest loader strings. |
| Codex | `.codex-plugin/plugin.json` selects `hooks/codex.json` (unchanged). | Existing tests. |

**Measured cost before the change (status: firm).** The audit's 40–50 ms is
what the Grok adapter costs *if Python starts*: ten unguarded runs of
`until_loop_recover.py --host grok` took 0.52 s (≈52 ms each). It does not
start in Claude: each Grok command begins with `[ -n "$GROK_HOOK_EVENT" ] || exit 0;`,
and Claude never sets that variable. Fifty guarded runs through `sh -c` took
0.198 s (≈4 ms each). Claude's own debug log for a real `claude -p` session on the
installed 0.10.1 shows the Grok gate finishing in 5 ms on `PreToolUse:Bash` and
7 ms on `Stop`. So the real saving is one shell start (≈5 ms) per Claude tool
call and per turn end, not 40–50 ms. The audit figure is superseded by this
measurement.

**Change.**

- `hooks/hooks.json` now holds only Claude's two entries (`SessionStart`
  `--host claude`; guarded `Stop` `--host claude`).
- New `hooks/grok.json` holds Grok's five gates, unchanged, guards kept so the
  file stays inert if another host ever loads it.
- `scripts/sync_plugin_views.py` maps `hooks/grok.json` and generates
  `.grok-plugin/plugin.json` (the common manifest plus `"hooks": "./hooks/grok.json"`).
- Tests: `test_each_host_loads_only_its_own_recovery_hooks` in
  `tests/test_recovery_packaging.py` models both loaders and asserts Claude
  loads only `--host claude` commands on `SessionStart`/`Stop` (no
  `PreToolUse`, `PreCompact`, `PostCompact`), Grok resolves to `hooks/grok.json`
  with all five gates and no Claude command, and each guard keeps a stand-in
  `python3` from starting when the wrong host runs the command (with a positive
  control that the stand-in does start for each host's own events). The
  existing relocated Grok arm/deliver/Stop tests now read Grok's commands
  through its manifest; `tests/harness_e2e.py` reads `hooks/grok.json` for Grok.
- Docs: plugin README, `references/runtime-ephemeral.md`, `docs/PUBLISHING.md`,
  and the adapter comment in `scripts/until_loop_recover.py`.

**Negative controls (status: firm).** The new test fails on the old shared
`hooks.json` (Claude event set gains `PreToolUse`, `PreCompact`,
`PostCompact`); fails when the Grok guard is removed ("a guarded command started
python3", ×5 events); fails when Claude's `Stop` guard is removed. A first
version of the inert check used an unusable state directory instead of a
stand-in `python3`; the unguarded-Grok control passed it, because the adapter
returns silently without `GROK_HOOK_EVENT`. It was replaced before commit.

**Live probes of the generated plugin (status: firm, Grok 1.0.106, Claude Code on haiku).**
A logging `python3` first on `PATH` recorded each recovery start.

- Grok, `--plugin-dir` copy, one shell command: `session_start --host grok`,
  `pre_tool_use --host grok`, `stop --host grok` ×2; no `--host claude`.
- Claude, `--plugin-dir` copy (debug log: "Plugin until-loop from --plugin-dir
  overrides installed version"), one Bash call (`tool_dispatch … tool=Bash`):
  `SessionStart:startup … --host claude` (48 ms) and `Stop … --host claude`
  (37 ms) only; no `PreToolUse` hook ran at all.
- `grok plugin validate` still finds 1 skill dir and hooks; `claude plugin
  validate` passes (its README marketplace-line warning predates this change).

**Suite.** `PYTHONDONTWRITEBYTECODE=1 bash tests/until-loop.test.sh`: 171 tests
OK, `PASS=11 FAIL=0`.

**Unknowns.**

- Grok versions before 1.0.106 were not probed. A Grok that ignored a
  manifest `hooks` path would load only Claude's file and lose its recovery
  gates; it would not run Claude's `Stop` adapter (that guard exits under Grok).
- Cursor sees this plugin through Claude Code's imported copy; it now gets
  only Claude's entries. Not probed.
- ~~Not released.~~ Superseded 2026-12-12: the owner approved merging and
  pushing. Released as 0.12.2 (version bump in `SKILL.md`, `README.md`,
  `docs/PUBLISHING.md`, `scripts/sync_plugin_views.py`, and the generated
  manifests; tag `v0.12.2`). skill-craft's catalog entry now follows `main`
  with no pin (skill-craft `docs/external-plugins-journal.md`), so hosts take
  0.12.2 after a skill-craft release and a host refresh. Claude moves an
  installed copy only when this version changes.
