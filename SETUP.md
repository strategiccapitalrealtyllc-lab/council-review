# Setup and verification

## What you are installing

The installable folder is `skills/council-review/`. It contains instructions in
`SKILL.md` and no executable program, network client, credentials or package
dependency.

The host assistant must support skills to discover it automatically. Native
subagents are needed for genuinely independent reviews. Without subagents, the
skill requires the assistant to say that it is doing a single-assistant review.

## Project-level install

In a checkout of the project where the skill should be available, place the
`council-review` folder under `.agents/skills/`. Some agent runtimes (for example
Codex and Claude Code) discover skills from that convention; others use a
different directory or a manifest, so check the runtime's documentation.

```bash
# Set this to the chosen project's absolute path first.
project="/absolute/path/to/chosen-project"
test -d "$project" || exit 1
target="$project/.agents/skills/council-review"
test ! -e "$target" || { printf '%s\n' "Target exists; review it before updating."; exit 1; }
mkdir -p "$project/.agents/skills"
cp -R skills/council-review "$target"
```

Do not run the example with its placeholder path. Do not overwrite an existing
skill silently. If the target project has its own skill-management instructions,
follow those. Keep the installed skill out of that project's commits unless
including it there is intended.

## User-level install

If the runtime supports a user-wide skill directory, copy the folder there. The
two common conventions are `~/.codex/skills` and `~/.claude/skills`:

```bash
skills_root="${SKILLS_ROOT:-$HOME/.codex/skills}"
target="$skills_root/council-review"
test ! -e "$target" || { printf '%s\n' "Target exists; review it before updating."; exit 1; }
mkdir -p "$skills_root"
cp -R skills/council-review "$target"
```

Confirm the configured skill directory for your runtime if it differs. Reload or
start a new session if required for discovery. This makes the skill available to
that installation, not automatically to every cloud workspace.

## Other assistants

Use the product's supported custom-skill installation flow with
`skills/council-review/SKILL.md`. Tool names and subagent support differ. Do not
claim that installation succeeded merely because a Markdown file was uploaded.
Verify discovery and behaviour in that product before relying on it.

## Verify before using private material

1. Confirm the assistant can find `council-review`.
2. Use a non-sensitive test: "Use council-review to compare a weekly 15-minute
   team check-in with an asynchronous written update. The team has six people
   across three time zones. Reduce interruptions without losing decisions."
3. Check for separate initial assessments, a cross-check and a synthesis. If
   these were unavailable, the response should say so.
4. Check that the recommendation explains assumptions and tradeoffs rather than
   treating agreement as proof.
5. Check that nothing was sent, published or saved automatically.

Do not test with client files or private correspondence until the destination and
access are appropriate.

## Updating

Use a specific reviewed commit when you need consistent versions across projects.
Compare changes before replacing an installed copy. Test again after updates. Keep
per-project prompts, documents, outputs and transcripts outside this repository.
