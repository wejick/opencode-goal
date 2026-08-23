# opencode-goal

Goal mode for OpenCode 2. Based on from [pi-goal](https://github.com/code-yeongyu/pi-goal);

A goal stays active across turns. When a turn ends cleanly and the goal is
still active, the plugin queues a hidden synthetic continuation prompt
through the native session inbox — inbox delivery starts the next turn, and
the loop drives itself until the goal is verifiably achieved or genuinely
blocked.

## Install

Requires OpenCode 2 (`0.0.0-beta-17898` or newer).

**Option 1 — GitHub reference** (after this repo is on GitHub), add to
`~/.config/opencode/opencode.json` (global) or your project's `opencode.json`:

```json
{
  "plugin": ["wejick/opencode-goal"]
}
```

OpenCode clones the repo, installs dependencies with Bun, and loads the
plugin at startup. Restart opencode after changing the config.

**Option 2 — local clone by path:**

```bash
git clone https://github.com/wejick/opencode-goal ~/opencode-goal
```

```json
{
  "plugin": ["file:///Users/<you>/opencode-goal"]
}
```

**Option 3 — copy the files:**

```bash
mkdir -p ~/.config/opencode/plugins ~/.config/opencode/command
curl -o ~/.config/opencode/plugins/goal.ts \
  https://raw.githubusercontent.com/wejick/opencode-goal/main/goal.ts
curl -o ~/.config/opencode/command/goal.md \
  https://raw.githubusercontent.com/wejick/opencode-goal/main/goal-command.md
```

All options self-register the `/goal` command on first run.

## Usage

```
/goal <objective>    set a goal and start pursuing it autonomously
/goal                show current goal status + usage
/goal pause          pause (agent will not resume on its own)
/goal resume         resume a paused/blocked goal
/goal clear          remove the goal entirely
```

The agent-facing tools (`goal_create`, `goal_update`, `goal_get`,
`goal_control`) are registered by the plugin and can also be invoked
directly.

## Semantics (ported from pi-goal / Codex goal mode)

- **Statuses**: `active` → `paused` / `blocked` / `complete`
- **Model transitions**: only `complete` (after a completion audit mapping
  every requirement to real evidence) or `blocked` (only after the same
  blocker recurs 3+ consecutive turns, with a reason)
- **User transitions**: pause / resume / clear
- **User interrupt** (Esc) blocks the goal with reason "user interrupted
  the turn"; it auto-resumes on the next real user message
- **Completion audit**: the continuation prompt forbids accepting proxy
  signals (tests passing, effort spent) as completion; every requirement
  must map to inspected evidence
- **Accounting**: per-goal elapsed time + token usage (session-cumulative
  minus baseline), reported on completion
- **Objective limit**: 4,000 chars (put longer specs in a file and refer to it)
- **Max iterations**: 200 continuations (override with
  `OPENCODE_GOAL_MAX_ITERATIONS`)
