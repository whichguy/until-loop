# Publishing Until Loop

```mermaid
flowchart LR
    Source[Edit authoritative card and runtime] --> Build[Generate plugin view]
    Build --> Test[Check parity and relocated execution]
    Test --> Push[Publish source commit]
    Push --> CI[Verify repository checks]
    CI --> Tag[Create release tag]
    Tag --> Catalog[Pin Until Loop marketplace entry]
```

This standalone repository owns Until Loop. [skill-craft](https://github.com/whichguy/skill-craft) carries its marketplace
entry (`catalog/external-plugins.json`, merged into the Claude and Codex catalogs) without copying the skill body. Improve is
owned and released by [skill-craft](https://github.com/whichguy/skill-craft),
which vendors this repository's callback runtime byte-for-byte under
`skills/improve/runtime/until-loop/`. A runtime change here therefore needs a
matching re-vendor there.

## One runtime

Version `0.12.2` uses one private JSON stack file per ordinary host session.
Nested invocations push frames in that file; they do not create per-child state
files. `scripts/until_loop_ephemeral.py` validates contracts, reports and transitions,
`scripts/until_loop_verify.py` builds/parses verification scripts and tree snapshots,
`scripts/until_loop_packets.py` renders action/terminal/error packets,
`scripts/until_loop_session.py` owns stack storage, and
`scripts/until_loop_recover.py` implements the host recovery and bounded `Stop` hooks.
`references/runtime-ephemeral.md` documents the contract. Explicit
`--receipt`, `--directory`, `--isolated`, and Python `start()` integrations
remain isolated legacy modes. Every contract carries `context` and every report
carries `handoff`; saved state or reports without them are refused. A workspace
`.until-loop` directory from an earlier release is never read, continued or
migrated.

A source commit/merge does not update an immutable release, marketplace pin,
Skill Craft's vendored copy, or local installed-skill links. Publish those under
their own release scope.

## Source and distribution layout

```text
SKILL.md, agents/, scripts/, references/, hooks/ authoritative Until Loop resources
plugins/
  until-loop/
    .claude-plugin/plugin.json
    .codex-plugin/plugin.json
    .grok-plugin/plugin.json            selects hooks/grok.json for Grok
    hooks/                              generated Codex, Claude and Grok recovery hooks
    skills/until-loop/                  generated card and runtime resources
```

The view contains real generated files rather than escaping symlinks. This follows
[Claude's self-contained plugin/cache boundary](https://code.claude.com/docs/en/plugins-reference)
and supplies the [Codex plugin manifest](https://developers.openai.com/plugins/build/plugins).
Deterministic generation and the parity check keep the copy aligned with the
single maintained source. The package contains runtime resources, not the
development test suite. Claude loads the default `hooks/hooks.json`, which
holds only its SessionStart and Stop adapters; Codex's manifest selects
`hooks/codex.json`; Grok reads `.grok-plugin/plugin.json` first, and its `hooks`
path selects `hooks/grok.json` in place of the default file (probed on Grok
1.0.106), so Claude starts no process for Grok's per-tool gate. Grok 1.0.62 arms a marker on
SessionStart `new`/`load` and PreCompact/PostCompact `manual`/`auto`, then
delivers the current top frame at its next PreToolUse or normal Stop
(`end_turn`) gate. Its SessionStart and compaction hooks do not inject model
context. Codex and Claude continue to inject during SessionStart.

### Local Codex checkout link

When exposing a checkout through `~/.codex/skills`, link the Until Loop entry to
`plugins/until-loop/skills/until-loop`, not the repository or plugin root. Codex
recursively finds cards beneath that entry, so the generated card directory keeps
the local installation to one card and its colocated runtime. Regenerate the view
first, then update only that link:

```sh
python3 scripts/sync_plugin_views.py
mkdir -p "$HOME/.codex/skills"
codex_skill_link="$HOME/.codex/skills/until-loop"
if [ ! -e "$codex_skill_link" ] || [ -L "$codex_skill_link" ]; then
  ln -sfn "$PWD/plugins/until-loop/skills/until-loop" "$codex_skill_link"
else
  printf '%s\n' "Refusing to replace non-symlink: $codex_skill_link" >&2
  false
fi
```

If the guard refuses the existing Until Loop path, inspect and resolve that
user-owned file or directory manually. This local skill link does not register
the generated plugin's SessionStart hook. Automatic recovery requires the
plugin-installed hook; Codex also requires trust of the current hook definition.

## Build and verify

```sh
python3 scripts/sync_plugin_views.py
python3 scripts/sync_plugin_views.py --check
PYTHONDONTWRITEBYTECODE=1 bash tests/until-loop.test.sh
claude plugin validate plugins/until-loop
grok plugin validate plugins/until-loop
```

The packaging tests copy the package alone to a fresh location and execute its
callback runtime there. This verifies the path that marketplace consumers
actually use and checks manifest wiring and hook payload behavior. It does not
prove that an installed host enabled or trusted the hook. Validate live hook
delivery separately for the relevant host and version, and keep the manual
`next` fallback documented. It also does not prove that every model will interpret
every request correctly.

### Invocation policy and the Codex validator boundary

Since 0.8.0 the canonical card sets `disable-model-invocation: false`, so a parent
skill's packet (ShipLoop's inner stages) can invoke the card by name and hand it a
contract file. Its `agents/openai.yaml` keeps Codex's native
`policy.allow_implicit_invocation: false`, so Codex still uses Until Loop only on an
explicit request. Both files are copied unchanged into the plugin.

Edit source resources, then regenerate the view; do not patch generated copies.
Repository CI checks view parity and the deterministic suite on macOS and Linux
with Python 3.9 and 3.14. Only a completed green run establishes their result
for a particular commit.

## Release and catalog update

1. Validate changed source and the plugin view, commit them, and push `main`.
2. Check CI on the producing commit before tagging it. Keep the plugin version
   and the source skill version consistent.
3. Create and push an unused release tag; never move an existing published tag.
4. In skill-craft, update only the Until Loop entry in `catalog/external-plugins.json`: `source: git-subdir`,
   repository `https://github.com/whichguy/until-loop.git`, path
   `plugins/until-loop`, the release tag, and the manifest description.
5. Read the Claude and Codex manifests back from the published tag, verify their
   versions, validate the catalog, and verify host discovery after publishing.
6. Re-vendor the changed runtime files into Skill Craft's Improve package.

The Until Loop entry uses `AVAILABLE` installation and `ON_INSTALL` authentication
policy with the `Productivity` category. It adds Codex and Claude SessionStart
hooks plus Grok recovery gates, but no app connectors, MCP servers or credential
configuration.
