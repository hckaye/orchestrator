# orchestrator

> [!WARNING]
> This tool runs Agent CLIs with permission checks bypassed by default. Use it in a safely isolated environment, or run it at your own risk.

[English](README.md) | [日本語](README.ja.md)

Multi-CLI worker orchestration.

The invoking agent or session acts as **commander**: it classifies each implementation unit by risk, dispatches it to a suitable worker CLI in its own git worktree, **pipelines** completions (reviews each worker as soon as it finishes while others still run instead of barrier-waiting for the whole cohort), sends feedback via `revise`, and merges into one integration branch. The default selection policy is described below.

This tool spawns each worker CLI directly (`devin -p`, `claude -p`, `codex exec`, `cursor-agent -p`, `grok -p`, `opencode run`). It does not use a daemon, so there is no daemon hang.

## Install

```bash
git clone git@github.com:hckaye/orchestrator.git
cd orchestrator
# macOS / Linux
./install.sh
# Windows PowerShell: .\\install.ps1
```

`install.sh` is idempotent and safe to re-run. It:

- copies `orchestrator/` to `~/.orchestrator/` (preserves your existing `config.json`)
- runs `npm install` for `node-pty`
- installs an `orchestrator` command shim in `~/.local/bin/` (or `%USERPROFILE%\\.local\\bin\\` on Windows)
- installs both skills globally with `npx skills add`, only for worker CLIs found in `PATH`

If you only need the skills, install them directly:

```bash
npx skills add hckaye/orchestrator --skill orchestrator --skill orchestrator-handoff --global --copy --full-depth --yes
```

Requires Node.js (developed on v25) and the worker CLIs you want to use (`devin`, `claude`, `codex`, `cursor-agent`, `grok`, `opencode`) installed and authenticated. The `opencode-go` and `zen` worker types also use the `opencode` binary.

## Config

Defaults in `~/.orchestrator/config.json`:

| worker  | CLI            | default model       | effort                | permission          |
|---------|----------------|---------------------|-----------------------|---------------------|
| devin   | `devin`        | `swe-2-flash`       | `high`                | `dangerous` (auto)  |
| codex   | `codex`        | `gpt-6-luna`        | `max`                 | bypass approvals    |
| cursor  | `cursor-agent` | `grok-4.7`          | `medium`              | `--yolo`            |
| claude  | `claude`       | `claude-opus-5-5`   | `high`                | `bypassPermissions` |
| grok    | `grok`         | `grok-4.7`          | `medium`              | `always-approve`    |
| opencode | `opencode`    | `opencode/deepseek-v4.1-flash-free` | —          | `--auto`            |
| opencode-go | `opencode` | `beam-free` (→ `opencode-go/beam-free`) | — | `--auto`            |
| zen     | `opencode`     | `deepseek-v4.1-flash-free` (→ `opencode/deepseek-v4.1-flash-free`) | —  | `--auto`            |

Commander default model: `claude-fable-5-2[1m]` at high effort. `gpt-6.2-astra` at medium is the alternative Commander choice. Integration branch template: `integrate/${task}`, base: `main`. Devin defaults to free `swe-2-flash` (with paid `swe-2` / `swe-2-1` as fallbacks), and OpenCode workers default to free models (with paid DeepSeek/GLM/Kimi as fallbacks). See [OpenCode free models](#opencode-free-models-routine-tier).

Override a worker's model per-spawn with `--model` and its effort with `--effort`.

### Default model-selection policy

Classify each unit before dispatching it. For routine (low-tier) units, actively prioritize free models on **Devin** and **OpenCode** first; **Claude**, **Codex**, and **Cursor** (as well as **Grok**) use paid models directly. These are selection defaults, not a requirement to use every listed provider:

| Unit | Default worker choices |
|---|---|
| Routine (low tier) | **Free first:** Devin SWE-2 Flash at `high` (Free) and OpenCode free models (`opencode` / `zen`: DeepSeek V4.1 Flash Free or Hy4 Flash Free, `opencode-go`: Beam Free). **Paid secondary/fallback:** Cursor Composer 2.5 (`composer-2.5`, low tier only); Cursor Grok 4.7 at `medium`; Cursor Gemini 4 Argon (`gemini-4-argon`) / Hydrogen (`gemini-4-hydrogen`) at `medium`; Grok CLI Grok 4.7 at `medium`; paid Devin SWE-2 / SWE-2.1 or paid OpenCode DeepSeek / GLM; Codex GPT-6 Luna at `xhigh` as the lowest-priority choice |
| Wide-impact, important, or difficult | Cursor Grok 4.7 at `xhigh`; Cursor Gemini 4 Neon (`gemini-4-neon`) at `high` / `xhigh`; Grok CLI Grok 4.7 at `xhigh`; Codex GPT-6.2 Sol at `medium` |
| Irreversible if wrong | Codex GPT-6.2 Astra at `xhigh`; Claude Fable 5.2 at `xhigh`; Cursor Gemini 4 Carbon (`gemini-4-carbon`) at `xhigh` |

The irreversible tier is only for units whose failure cannot be recovered normally, such as frozen formats, ABI schemas, generated-contract changes, core soundness, or public ABI changes. Ordinary difficult work stays in the middle tier.

Also use this tier for new general-purpose modules, libraries the rest of the codebase will reuse widely, codebase architecture design, and architecture ADRs (writing or review). Split design from implementation with this rule:

- If a settled design determines the implementation mechanically, this tier does design and review only. Dispatch implementation to a lower tier.
- If the performance of the code itself matters (inner loops, allocations, hot-path algorithms), keep implementation on this tier. Do not choose this tier just because the work sits in a given architectural layer.

When multiple versions of the same named model are available, use the numerically newest version by default. The model name is a strict boundary: choose Opus 5.5 over Opus 4.8, Fable 5.2 over Fable 5.1, GPT-6.2 Sol over GPT-6.1 Sol, and GPT-6.2 Astra over GPT-6 Astra, but do not replace GPT-6 Luna with GPT-6.2 Sol or GPT-6.2 Astra, Claude Opus 5.5 with Claude Fable 5.2, or Gemini 4 Hydrogen/Argon/Neon/Carbon with each other.

Codex lists `ultra`, a reasoning level that delegates tasks to other agents. Do not use it for a worker.

Cursor workers may use only Grok, Composer (`composer-2.5`), Fable (`claude-fable-5-2`), or Gemini (`gemini-4-*`) model families. Do not select any other model family for Cursor, even if `cursor-agent --list-models` lists it. Use `composer-2.5` on Cursor **only for routine (low-tier) units** — never for wide-impact/difficult middle-tier or irreversible-tier work (Composer 2.5 has no effort levels, so the adapter omits `--effort` for it). For Gemini on Cursor, match the tier: `gemini-4-argon` / `gemini-4-hydrogen` for routine fallback, `gemini-4-neon` (`high` / `xhigh`) for middle tier, and `gemini-4-carbon` (`xhigh`) for irreversible tier.

Use Claude Opus primarily as a reviewer, not as an implementation worker. It may implement only when Claude is the only usable worker provider.

Both `cursor` (`cursor-agent`) and `grok` (`grok`) worker types are supported. Both use `grok-4.7` at `medium` in the routine tier and `xhigh` in the middle tier, with no orchestrator-wide parallel limit. Note that Grok Build 2.0 unified `cursor-agent` and `grok` into one `agent-host` binary: on unified installs, both worker types share the same underlying account/provider and capacity, whereas environments still running separate legacy `cursor-agent` and `grok` binaries have independent capacity. Normally keep Devin implementation workers at five or fewer across the entire orchestrator, including workers belonging to other projects on the same machine. Reviewer use is unlimited, and brief overlap above five is allowed while work is finishing, being reviewed, or handed off; five is an operating target rather than a CLI-enforced hard cap. Devin workers default to free `SWE-2 Flash` (`swe-2-flash`) at `high` effort (no plan quota consumed in Devin CLI); paid `SWE-2` (`swe-2`) and `SWE-2.1` (`swe-2-1`) remain available as explicit fallbacks when stronger reasoning is needed. OpenCode contributes three worker types over the single `opencode` binary: `opencode` takes a full `provider/model` id, while `opencode-go` and `zen` pin the OpenCode Go (`opencode-go/…`) and OpenCode Zen (`opencode/…`) providers and take a bare model id. All three default to the free tier: `opencode` and `zen` use DeepSeek V4.1 Flash Free (with Hy4 Flash Free as the second zero-retention option), and `opencode-go` uses Beam Free. Paid DeepSeek V4.1 Flash / GLM-5.3-Flash / Kimi K3.1 Pro remain fallbacks when free capacity is unavailable.

#### OpenCode free models (routine tier)

For routine (low-tier) units, actively use free models on **OpenCode** (`opencode` / `opencode-go` / `zen`) and **Devin** (`swe-2-flash` at `high`) before spending paid quota, while **Claude**, **Codex**, and **Cursor** stay on paid models. On OpenCode, free models are model choices on the existing `opencode` / `opencode-go` / `zen` worker types, not separate worker types. Free capacity is best-effort: expect queueing, rate limits, and model rotation or behavior changes on alpha/stealth models. Never use a free model for wide-impact or irreversible work. Watch data-retention differences: `deepseek-v4.1-flash-free` and `hy4-flash-free` advertise zero data retention, whereas several rotating/alpha/stealth free models collect prompts and feedback for model improvement — avoid those on confidential or private repositories. If free capacity stalls, resume once (or switch between free Devin and OpenCode routes), then fall back to paid Devin `swe-2` / `swe-2-1`, paid DeepSeek/GLM, or paid Cursor/Grok. The characteristics below are selection guidance from catalog positioning and family behavior, not benchmark scores.

Use `zen --model <id>` (or `opencode --model opencode/<id>`) for Zen free models, and `opencode-go --model <id>` (or `opencode --model opencode-go/<id>`) for Go free models. `orchestrator models --free` lists the free catalog (Devin SWE-2 Flash plus the OpenCode free models) with the same notes. Re-running `./install.sh` migrates old defaults to the current defaults; custom config values are left alone.

| Free model | Invocation | Characteristics |
|---|---|---|
| DeepSeek V4.1 Flash Free | `zen --model deepseek-v4.1-flash-free` (default) | Best free default (zero data retention). Code-oriented flash; strongest routine edit/test reliability in the free set. |
| Hy4 Flash Free | `zen --model hy4-flash-free` | Second zero-retention option. 1M context, multimodal, fast; solid fallback when DeepSeek Free is rate-limited. |
| Beam Free | `opencode-go --model beam-free` (default) or `zen --model beam-free` | Fast general-purpose reasoning/coding all-rounder (1M context); good for mixed routine units. The Go route has separate capacity. |
| Nemotron 3.5 Super VL Free | `zen --model nemotron-3.5-super-vl-free` | Vision-language; good for UI, screenshot, and image-log analysis; not a first choice for pure backend logic. |
| Nemotron 3.5 Lightning Free | `zen --model nemotron-3.5-lightning-free` | Fast lightweight free model for quick, simple routine edits and checks. |
| MiMo V2.6 Flash Free | `zen --model mimo-v2.6-flash-free` | Multimodal flash (200K context). Provider may collect prompts/feedback — avoid on confidential repos. |
| Flint 40B Free | `zen --model flint-40b-free` | Lightweight 40B coding model (262K context). Provider may collect prompts/feedback — avoid on confidential repos. |
| Iceman Free / Contributor Free | `zen --model iceman-free` or `opencode-go --model iceman-contributor-free` | Stealth free model (262K context). Provider may collect prompts/feedback — exploratory/non-confidential routine units only. |
| Seaglass Alpha Free | `zen --model seaglass-alpha-free` | Stealth alpha reasoning model (1M context). Provider may collect prompts/feedback — exploratory/prototyping only, never merge-critical or confidential. |
| Tidepool Alpha Free | `zen --model tidepool-alpha-free` | Stealth alpha reasoning model (1M context). Provider may collect prompts/feedback — exploratory/prototyping only, never merge-critical or confidential. |

Workers must complete their assigned unit directly. The supervisor adds this restriction to every initial, resumed, revised, and handed-off prompt. A worker process also cannot run `orchestrator spawn` or `orchestrator handoff-spawn`, so only the Commander can create workers.

Use either Claude Fable 5.2 1M at `high` or GPT-6.2 Astra at `medium` for the Commander; Fable/high is the config default and Astra/medium is its alternative. The `commander` config entry is advisory because orchestrator does not launch or replace the invoking session, so select one of these models when starting the session when the host supports it. The three tiers above apply to dispatched workers, not to the Commander.

### Model and effort flags

At the orchestrator level, always keep these separate:

```bash
orchestrator spawn <type> --model <base-model> --effort <level> -- "<task>"
```

Do not append `-xhigh` (or another effort name) to the model passed to `orchestrator`. The adapter translates the separate `--effort` option for each underlying CLI:

| Worker | Underlying form |
|---|---|
| Devin | `--model <resolved-model-id>`; effort resolves to a listed `<base>-<level>` variant (e.g. `swe-2-flash-high`, `swe-2-1-high`), unchanged when no variant exists |
| Codex | `--model <m> -c 'model_reasoning_effort="<level>"'`; Codex CLI has no `--effort` flag |
| Cursor | `--model <m> --effort <level>` on unified Grok Build 2.0, or resolves to a listed `<base>-<level>` / `[effort=<level>]` variant on legacy `cursor-agent` |
| Claude | `--model <m> --effort <level>` |
| Grok | `--model <m> --effort <level>` (`--effort` aliases `--reasoning-effort`) |
| OpenCode | `opencode run -m <provider>/<model> [--variant <level>]`; `opencode-go`/`zen` prepend their provider to a bare model id |

For example, the correct Codex command is:

```bash
orchestrator spawn codex --model gpt-6-luna --effort max -- "implement an important cross-cutting change"
```

This passes `gpt-6-luna` and `model_reasoning_effort="max"` separately to Codex. It does not pass a model named `gpt-6-luna-max`.

## Usage (commander)

The skill (`skill/SKILL.md`) is the full reference. Quick form:

```bash
orchestrator spawn devin  --model swe-2-flash -- "implement /api/orders in src/api/orders.ts"
orchestrator spawn codex  --model gpt-6-luna --effort max -- "implement an important cross-cutting change"
orchestrator spawn codex  --model gpt-6.2-sol --effort medium -- "implement a difficult cross-cutting refactor"
orchestrator spawn codex  --model gpt-6.2-astra --effort xhigh -- "implement an irreversible ABI or schema change"
orchestrator spawn claude --model claude-fable-5-2[1m] --effort xhigh -- "write an ADR for a new shared cache module; design the public API; DO NOT implement"
orchestrator spawn claude --model claude-fable-5-2[1m] --effort xhigh -- "review the ADR for the shared cache module; report findings only, do not implement"
orchestrator spawn codex  --model gpt-6.2-astra --effort xhigh -- "implement the hot-path lookup in the shared cache; the performance of this code matters"
orchestrator spawn cursor --model composer-2.5 -- "build a routine OrdersForm in src/ui/OrdersForm.tsx"
orchestrator spawn cursor --model grok-4.7 --effort medium -- "build OrdersForm in src/ui/OrdersForm.tsx"
orchestrator spawn cursor --model grok-4.7 --effort xhigh -- "implement a difficult architecture change"
orchestrator spawn cursor --model gemini-4-neon --effort high -- "implement a difficult cross-module refactor"
orchestrator spawn cursor --model gemini-4-carbon --effort xhigh -- "design and verify an irreversible protocol schema"
orchestrator spawn claude --model claude-opus-5-5 --effort high -- "review a difficult architecture change; report findings only, do not edit files"
orchestrator spawn grok   --model grok-4.7 --effort medium -- "review the integration tests and fix failures"
orchestrator spawn grok   --model grok-4.7 --effort xhigh -- "implement a difficult architecture change"
orchestrator spawn opencode    -- "fix a routine lint failure"                   # default: free DeepSeek V4.1 Flash Free
orchestrator spawn opencode-go -- "implement a routine isolated unit"         # default: free Beam Free
orchestrator spawn zen    -- "implement a routine isolated unit"                 # default: free DeepSeek V4.1 Flash Free
orchestrator spawn zen    --model hy4-flash-free -- "apply a small routine fix"
orchestrator spawn zen    --model deepseek-v4.1-flash -- "fall back to paid capacity"

orchestrator models --free                # free models and their tradeoffs
orchestrator ls
orchestrator wait <id> --timeout 120      # short wait in reconcile loop (prefer over barrier)
orchestrator wait <id> --timeout 1800     # longer OK only with per-id background notify
orchestrator pending                      # workers awaiting a response (interactive mode)
orchestrator respond <id> "y"             # answer a permission/question prompt

orchestrator review <id>                  # as soon as THIS worker finishes
orchestrator diff   <id>                  # full diff vs base
orchestrator revise <id> -- "fix X in src/foo.ts: handle empty list"  # resume + feedback
orchestrator resume <id>                              # continue after rate limit / transient failure
orchestrator resume <id> -- "wait 2m then continue"   # optional custom continuation message
orchestrator resumable                                # list workers that can be resumed
orchestrator handoff <id>                             # print cross-agent handoff briefing
orchestrator handoff-spawn cursor --from <id> -- "notes"  # new worker, same worktree
orchestrator merge  <id>                  # merge as soon as THIS worker passes review
orchestrator archive <id>                 # REQUIRED after merge or unreusable failure (removes worktree)
orchestrator integrate                    # merge all completed workers (optional batch)
orchestrator finish  --base main          # push integration branch + open PR
orchestrator archive --older-than 1d      # safety net for leftovers (not a substitute for per-worker archive)
orchestrator archive --older-than 1d --dry-run  # preview without changing anything
```

Commander monitoring (see `skill/SKILL.md` Phase 2): **spawn is not done**. After every dispatch you must arm `wait` (dispatch-only is the main notification miss). Keep a roster; on barrier hosts use one short `wait` + `ls` loop; never put multiple long waits in one tool block and only review after all return. Act on the first completion while others still run. **Always `archive` after successful merge**, and archive failed workers that are not reusable. Do not leave spent worktrees.

### Review → revise cycle

Workers are resumable. Each worker's CLI session ID is captured automatically at spawn and stored in state. `orchestrator revise <id> -- "<feedback>"` resumes the worker on the same session in the same worktree, applies your feedback, and re-commits. Repeat `review → revise → wait` for **that** worker until acceptance criteria pass, then `merge` it without waiting for every parallel peer to finish.

If a worker stops early (rate limit, transient network error, etc.), `orchestrator resume <id>` continues on the same CLI session without review feedback. Failures matching known rate-limit/transient patterns are marked `failed-resumable`. Use `orchestrator resumable` to list resumable workers.

### Cross-agent handoff (best-effort)

When `resume` is impossible (no `sessionId`) or you want a **different** worker CLI to continue, use handoff. It packages the original task, worker log tail, branch diff, uncommitted worktree state, and prior status into a briefing, then spawns a new worker on the **same worktree**:

```bash
orchestrator handoff <source-id>                      # preview briefing
orchestrator handoff-spawn codex --from <source-id>   # spawn receiver
```

See skill `orchestrator-handoff` for the full workflow. Session memory does not transfer; only git state and reconstructed context are passed to the new worker.

### Permission bridge (hybrid)

- **Default (auto-approve):** workers run in `-p`/print mode with auto-approve flags. No prompts, no hang risk. Use for fire-and-forget implementation.
- **Interactive (respond-able):** `--interactive` at spawn runs the worker in a PTY; the supervisor detects permission/question prompts and flips the worker to `awaiting-permission` / `awaiting-question`. Answer via `orchestrator respond <id> <answer>`. Use only when you want to gate a worker's actions. PTY prompt detection is best-effort.

## Desktop UI

Optional Electron app to inspect worker sessions, live processes, and parent project context (sidebar + tabs).

The terminal view follows worker logs as they change. Devin/SWE output is written once and formatted as progress, avoiding the duplicated text produced by the previous logging path. A periodic poll remains as a fallback when filesystem notifications are unavailable.

Install the desktop app for the current OS:

```bash
cd desktop
npm install
npm run install:app
```

This installs and launches an app for the current user: an `.app` on macOS, a Start Menu application on Windows, or a `.desktop` launcher on Linux. To build distributable packages on the matching OS, use `npm run dist:mac`, `npm run dist:win`, or `npm run dist:linux`.

Dev run without installing:

```bash
cd desktop && npm start
```

See [desktop/README.md](desktop/README.md).

## Layout

```
orchestrator/
  orchestrator.js        CLI front (the `orchestrator` command)
  lib/
    cli-adapters.js      build argv + resume + session-id extraction per CLI
    worker.js            per-worker supervisor (spawn, state, IPC, PTY bridge, auto-commit)
    git.js               worktree + integration-branch merge + PR
    state.js             state files, logs, IPC sockets
    resume.js            resumable failure detection + continuation prompts
    handoff.js           cross-agent briefing builder (logs, diffs, worktree state)
  package.json           node-pty dependency
  config.example.json    default config (seeded on first install)
desktop/                 Electron session monitor (sidebar + tabs)
skill/
  SKILL.md               commander-facing skill reference
  handoff/SKILL.md       cross-agent handoff skill (orchestrator-handoff)
install.js               cross-platform CLI installer
install.sh               macOS/Linux CLI installer entry point
install.ps1              Windows PowerShell CLI installer entry point
```

## Notes

- Workers commit automatically on completion (so merge always has the diff).
- Workers are one worktree each, branched off the configured base. The commander's working tree is never disturbed because merges happen in a temporary integration worktree.
- No daemon. Each `spawn` / `revise` launches a detached `worker.js` process that owns one CLI subprocess and exits when the CLI exits.
