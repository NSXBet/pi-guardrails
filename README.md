![banner](https://github.com/yurifrl/pi-guardrails/raw/main/banner.png)

# Guardrails

> [!WARNING]
> I am not responsible for any issues, damage, or data loss caused by agents, even when using Guardrails. Guardrails is not a sandbox and does not guarantee safety. You are responsible for adding and maintaining rules that prevent dangerous operations in your environment; do not rely on the defaults alone.

Guardrails adds safety checks to Pi so agents are less likely to read secrets, write protected files, access paths outside the workspace, or run dangerous shell commands by accident.

The package installs four Pi extensions:

- **guardrails** — file protection policies, settings, onboarding, and examples.
- **path-access** — controlling access outside the current workspace.
- **permission-gate** — confirming or blocking risky shell commands.
- **herdr** — reporting Guardrails approval prompts to Herdr.

---

## Fork additions (yurifrl)

This is a fork of [`yurifrl/pi-guardrails`](https://github.com/yurifrl/pi-guardrails). Everything below this section is unchanged upstream behaviour. The additions live entirely inside `permission-gate`.

### Guidance

Soft-block dangerous commands with an educational message instead of immediately prompting the user. Add a `guidance` field to any entry in `permissionGate.customPatterns`, or add entries to the top-level `guidanceOnlyPatterns` array:

```json
{
  "permissionGate": {
    "customPatterns": [
      {
        "pattern": "git push.*(--force|-f)",
        "description": "force push",
        "guidance": "Force push is gated — your rules say NEVER force push. STOP and ask the user.",
        "regex": true
      }
    ]
  },
  "guidanceOnlyPatterns": [
    {
      "pattern": "(^|[^a-zA-Z0-9_])op\\s",
      "guidance": "op (1Password CLI) reads secrets — route THROUGH 1Password, never copy raw secrets to disk.",
      "regex": true
    }
  ]
}
```

When a guidance pattern matches, the agent receives the guidance message and is told to call the `guardrails_run_anyway` tool if it still wants to proceed. The command then runs through the full normal gate — auto-deny still blocks, and dangerous commands still show the user a confirmation prompt.

The approval id is single-use and expires after 5 minutes. The system prompt is automatically extended with instructions explaining this flow whenever guidance patterns are configured.

### YOLO mode

Skip all confirmation prompts and auto-deny blocks for the session:

```text
/guardrails:yolo on
/guardrails:yolo off
/guardrails:yolo status
/guardrails:yolo:on
/guardrails:yolo:off
```

`/guardrails:yolo:on` and `/guardrails:yolo:off` are fixed-outcome aliases for scripting (no args to parse). Yolo mode can also be set at launch:

```bash
pi --guardrails-yolo=on
GUARDRAILS_YOLO=on pi
```

Precedence: `--guardrails-yolo` flag > `GUARDRAILS_YOLO` env > `permissionGate.yolo` config. YOLO bypasses guidance, auto-deny blocks, and confirmation prompts. To keep auto-deny patterns active in YOLO mode, set `permissionGate.yoloRespectAutoDeny: true` in your config.

### `guardrails_run_anyway` tool

Registered automatically by `permission-gate`. The agent calls this tool after reading a guidance message and deciding to proceed. It accepts the single-use id from the block message and a required `reason` explaining why it's proceeding, resolves the stored command, and runs it through the full gate (auto-deny + user confirmation if dangerous). The reason is displayed above the command in the tool call UI.

### Config example

```json
{
  "permissionGate": {
    "yolo": false,
    "yoloRespectAutoDeny": false,
    "customPatterns": [
      {
        "pattern": "\\brm\\s",
        "description": "delete files",
        "guidance": "rm is gated — for source under version control, move to trash path instead. rm is fine only for .agents/tmp, build outputs, or already-committed files.",
        "regex": true
      },
      {
        "pattern": "git stash",
        "description": "stash uncommitted work",
        "guidance": "git stash is gated — it hides uncommitted work and is easy to lose track of. Prefer committing instead."
      }
    ]
  },
  "guidanceOnlyPatterns": [
    {
      "pattern": "(^|[^a-zA-Z0-9_])op\\s",
      "guidance": "op (1Password CLI) will ask for user input — avoid using it or do all you can before requesting user attention.",
      "regex": true
    }
  ]
}
```

---

## Install

```bash
pi install git@github.com:yurifrl/pi-guardrails.git
```

## First run

After installing, run the onboarding command to choose a starting setup: `/guardrails:onboarding`. You can change everything later with `/guardrails:settings`.

<<<<<<< HEAD
[![Guardrails onboarding walkthrough](https://assets.aliou.me/github/aliou/pi-guardrails/v0.22.0/onboarding.gif)](https://assets.aliou.me/github/aliou/pi-guardrails/v0.22.0/onboarding.mp4)
||||||| parent of 87d4b78 (chore: brand Guardrails fork)
```text
/guardrails:onboarding
```

[![Guardrails onboarding walkthrough](https://assets.aliou.me/github/aliou/pi-guardrails/v0.12.0/onboarding.gif)](https://assets.aliou.me/github/aliou/pi-guardrails/v0.12.0/onboarding.mp4)

You can change everything later with:

```text
/guardrails:settings
```
=======
```text
/guardrails:onboarding
```

[Guardrails onboarding walkthrough](https://github.com/yurifrl/pi-guardrails)

You can change everything later with:

```text
/guardrails:settings
```
>>>>>>> 87d4b78 (chore: brand Guardrails fork)

## Included extensions

### guardrails

Protects files like `.env`, private keys, local credentials, database dumps, or any project-specific path you do not want Pi to read or modify without clear intent. Rules respect the current working directory by default and are configurable in the settings UI.

[![Guardrails policies and settings walkthrough](https://assets.aliou.me/github/aliou/pi-guardrails/v0.22.0/policies.gif)](https://assets.aliou.me/github/aliou/pi-guardrails/v0.22.0/policies.mp4)

<<<<<<< HEAD
Use `/guardrails:examples` to add common policy and command presets without replacing your existing config.
||||||| parent of 87d4b78 (chore: brand Guardrails fork)
[![Guardrails policies and settings walkthrough](https://assets.aliou.me/github/aliou/pi-guardrails/v0.12.0/policies.gif)](https://assets.aliou.me/github/aliou/pi-guardrails/v0.12.0/policies.mp4)
=======
[Guardrails policies and settings walkthrough](https://github.com/yurifrl/pi-guardrails)
>>>>>>> 87d4b78 (chore: brand Guardrails fork)

[![Guardrails examples command walkthrough](https://assets.aliou.me/github/aliou/pi-guardrails/v0.22.0/examples.gif)](https://assets.aliou.me/github/aliou/pi-guardrails/v0.22.0/examples.mp4)

### path-access

Checks tool calls that target paths outside the current working directory. It can allow, block, or ask before Pi accesses files elsewhere on your machine; in ask mode, you can allow a file or a directory once, for the session, or always. By default, checks apply to both reads and writes outside the workspace, and "always" grants are saved to the project config — both are configurable through `/guardrails:settings`.

<<<<<<< HEAD
[![Guardrails path access prompt walkthrough](https://assets.aliou.me/github/aliou/pi-guardrails/v0.22.0/path-access.gif)](https://assets.aliou.me/github/aliou/pi-guardrails/v0.22.0/path-access.mp4)
||||||| parent of 87d4b78 (chore: brand Guardrails fork)
It can allow, block, or ask before Pi accesses files elsewhere on your machine. In ask mode, you can allow one file or a directory once, for the session, or always.

Granted paths are stored in `pathAccess.allowedPaths` as explicit `{ kind, path }` entries: `file` matches the exact path, `directory` matches the directory and its descendants. Edit them through `/guardrails:settings` (Path Access → Allowed paths, Tab toggles file/directory) or directly in the settings file. Paths support `~/` for home. Existing configs using the legacy string form (trailing `/` for directories) are migrated automatically.

[![Guardrails path access prompt walkthrough](https://assets.aliou.me/github/aliou/pi-guardrails/v0.12.0/path-access.gif)](https://assets.aliou.me/github/aliou/pi-guardrails/v0.12.0/path-access.mp4)
=======
It can allow, block, or ask before Pi accesses files elsewhere on your machine. In ask mode, you can allow one file or a directory once, for the session, or always.

Granted paths are stored in `pathAccess.allowedPaths` as explicit `{ kind, path }` entries: `file` matches the exact path, `directory` matches the directory and its descendants. Edit them through `/guardrails:settings` (Path Access → Allowed paths, Tab toggles file/directory) or directly in the settings file. Paths support `~/` for home. Existing configs using the legacy string form (trailing `/` for directories) are migrated automatically.

[Guardrails path access prompt walkthrough](https://github.com/yurifrl/pi-guardrails)
>>>>>>> 87d4b78 (chore: brand Guardrails fork)

### permission-gate

Detects dangerous bash commands before they run — recursive deletes, privileged commands, disk formatting, broad permission changes, and any custom patterns you configure. You can allow once, allow for the session, deny, or decline and stop, which also aborts the current turn. Auto-deny patterns can set `terminate: true` to end the agent's turn after blocking, so it does not retry the blocked command.

Command, policy, and path checks also look inside command and process substitutions, so a risky call wrapped in `$(...)` is still caught.

<<<<<<< HEAD
[![Guardrails permission gate walkthrough](https://assets.aliou.me/github/aliou/pi-guardrails/v0.22.0/permission-gate.gif)](https://assets.aliou.me/github/aliou/pi-guardrails/v0.22.0/permission-gate.mp4)

### herdr

The included Herdr adapter reports active Guardrails approval prompts through Herdr's `herdr:blocked` event, so Herdr can show the Pi pane as blocked while a prompt waits for a decision. It has no configuration and no effect unless Herdr's Pi integration is active.

Approval prompts also report `blocked` program status (OSC 7501) natively through the `blocked` option of `ctx.ui.custom()`, so terminals such as Rex show Pi as blocked while a prompt waits; no extension is needed for that anymore.

## Decision delegation

Before permission-gate or path-access prompts you, other extensions can decide for you. If every registered delegate allows the action, it runs without a prompt; if any blocks it, it is blocked; anything else, including a timeout, falls back to the usual prompt. Each decision shows up under the tool call as a `[guardrails]` line.

See [docs/decision-delegation.md](docs/decision-delegation.md) for the rules and how to write a delegate, with runnable examples in `examples/delegates/` — including a classifier-model delegate you can copy and tune for your own policies.
||||||| parent of 87d4b78 (chore: brand Guardrails fork)
[![Guardrails permission gate walkthrough](https://assets.aliou.me/github/aliou/pi-guardrails/v0.12.0/permission-gate.gif)](https://assets.aliou.me/github/aliou/pi-guardrails/v0.12.0/permission-gate.mp4)
=======
[Guardrails permission gate walkthrough](https://github.com/yurifrl/pi-guardrails)
>>>>>>> 87d4b78 (chore: brand Guardrails fork)

## Extension events

Guardrails emits paired events on Pi's shared event bus: `guardrails:prompt:opened` when an interactive prompt starts waiting for input and `guardrails:prompt:closed` when it stops. Both carry the same `prompt.id` for correlation.

Decision delegation events are listed in [docs/decision-delegation.md](docs/decision-delegation.md#events).

## Configuration

Most configuration happens through the interactive settings UI (`/guardrails:settings`). Advanced users can edit the settings file directly:

- Global: `~/.pi/agent/extensions/guardrails.json`
- Project: `.pi/extensions/guardrails.json`

Project settings apply only after Pi trusts the folder (`/trust`, then restart Pi). Until then, untrusted project files are ignored and left unchanged, while global settings and built-in protections still apply. Set `pathAccess.alwaysScope` to `"global"` to save "always" path grants without trusting the project.

Approval prompts wait for `prompts.inputGuardMs` milliseconds of input inactivity before accepting an answer (default `1000`). Each keypress restarts the delay, preventing keystrokes intended for the editor from answering a prompt that just opened. Set it to `0` to disable the guard.

<<<<<<< HEAD
Saved files include a `$schema` field for editor autocomplete and validation; the schema is committed at [`schema.json`](schema.json).
||||||| parent of 87d4b78 (chore: brand Guardrails fork)
Use the examples command to add common policy and command presets without replacing your existing config:

```text
/guardrails:examples
```

[![Guardrails examples command walkthrough](https://assets.aliou.me/github/aliou/pi-guardrails/v0.12.0/examples.gif)](https://assets.aliou.me/github/aliou/pi-guardrails/v0.12.0/examples.mp4)

The available presets live in [`extensions/guardrails/commands/settings/examples.ts`](extensions/guardrails/commands/settings/examples.ts).
=======
Use the examples command to add common policy and command presets without replacing your existing config:

```text
/guardrails:examples
```

[Guardrails examples command walkthrough](https://github.com/yurifrl/pi-guardrails)

The available presets live in [`extensions/guardrails/commands/settings/examples.ts`](extensions/guardrails/commands/settings/examples.ts).
>>>>>>> 87d4b78 (chore: brand Guardrails fork)

## Similar but different

Pi is designed to make agent safety extensible. Guardrails focuses on deterministic, configurable file policies, path access control, and dangerous-command prompts. See [pi.dev/packages](https://pi.dev/packages) for the full registry.

Closest alternatives:

- [@gotgenes/pi-permission-system](https://pi.dev/packages/%40gotgenes/pi-permission-system): broad permission enforcement for Pi tool calls.
- [@vtstech/pi-security](https://pi.dev/packages/%40vtstech/pi-security): command, path, network, mode, and audit controls.
- [@casualjim/pi-heimdall](https://pi.dev/packages/%40casualjim/pi-heimdall): secret exposure guards, command policies, protected `.env` files, and a sandbox guard.
- [pi-sandbox](https://pi.dev/packages/pi-sandbox): OS-level sandboxing for bash, with allow/deny checks and prompts for file tools.
- [pi-container-sandbox](https://pi.dev/packages/pi-container-sandbox): runs read, write, edit, bash, and user bash operations inside a container session.

You can also make your own: start from the [Pi permission gate example](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/extensions/permission-gate.ts) and ask Pi to customize it for your workflow.

## Development

```bash
pnpm test         # Run tests
pnpm test:watch   # Run tests in watch mode
pnpm typecheck    # Type check
pnpm lint         # Lint
pnpm format       # Format
pnpm gen:schema   # Regenerate schema.json
pnpm check:schema # Verify schema.json is current
```
