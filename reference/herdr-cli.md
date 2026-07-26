# herdr CLI 速查

由 `herdr <sub> <cmd> -h` 在 **herdr 0.7.5** 上实机导出 (2026-07-26)。

两个坑: 详细 help 只认短横 `-h`(`--help` 会退回顶层帮助); zsh 里 `herdr $c -h` 不做词拆分,批量导出要写 `herdr ${=c} -h`。
CLI 版本间会漂移——命令报 `unknown option` 时以你本机 `-h` 为准,不要硬试。

## herdr tab create
```
Create a tab

Usage: herdr tab create [OPTIONS]

Options:
      --workspace <WORKSPACE_ID>
          

      --cwd <PATH>
          

      --label <TEXT>
          

      --env <KEY=VALUE>
          Set an environment variable for the launched process

      --focus
          

      --no-focus

```

## herdr tab list
```
List tabs

Usage: herdr tab list [OPTIONS]

Options:
      --workspace <WORKSPACE_ID>

```

## herdr tab close
```
Close a tab

Usage: herdr tab close <tab_id>

Arguments:
  <tab_id>

```

## herdr agent start
```
Start a supported interactive agent in an existing pane

Usage: herdr agent start <NAME> --kind <KIND> --pane <ID> [OPTIONS] [-- [AGENT_ARG]...]

Arguments:
  <NAME>
          

  [AGENT_ARG]...
          

Options:
      --kind <KIND>
          Supported agent kind and canonical executable
          
          [possible values: pi, claude, codex, gemini, cursor, devin, agy, cline, omp, mastracode, opencode, copilot, kimi, kiro, droid, amp, grok, hermes, kilo, qodercli, maki]

      --pane <ID>
          Existing pane at an interactive shell prompt

      --timeout <MS>
          Wait for interactive readiness (default: 30000; max: 300000)

The pane must be at its interactive shell prompt. Success means the expected agent was detected in the same terminal and is ready for input.

```

## herdr agent prompt
```
Submit a prompt to an agent

Usage: herdr agent prompt <TARGET> <TEXT> [OPTIONS]

Arguments:
  <TARGET>
          

  <TEXT>
          

Options:
      --wait
          Wait for the first matching state observed after submission

      --until <STATUS>
          State to match after --wait; repeat for more than one state
          
          [possible values: idle, working, blocked, done, unknown]

      --timeout <MS>
          Fail after this many milliseconds

When submission starts from a non-working state, --wait first requires an observed state change within 5000ms; otherwise it returns agent_prompt_stalled. A shorter --timeout returns timeout instead. It then matches idle, done, or blocked by default, or any exact --until state. It does not track turns: if the agent is already working, that active turn's completion may match. Without --timeout, the settled-state wait is indefinite.

```

## herdr agent wait
```
Wait until an agent reaches one of the requested states

Usage: herdr agent wait <TARGET> [OPTIONS]

Arguments:
  <TARGET>
          

Options:
      --until <STATUS>
          State to match; repeat for more than one state
          
          [possible values: idle, working, blocked, done, unknown]

      --timeout <MS>
          Fail after this many milliseconds

Without --until, matches idle, done, or blocked. Use --until unknown explicitly when needed. Without --timeout, waits indefinitely.

```

## herdr agent read
```
Read agent terminal output

Usage: herdr agent read <TARGET> [OPTIONS]

Arguments:
  <TARGET>
          

Options:
      --source <SOURCE>
          Terminal snapshot source (default: recent)
          
          [possible values: visible, recent, recent-unwrapped, detection]

      --lines <N>
          

      --format <FORMAT>
          [possible values: text, ansi]

      --ansi

```

## herdr agent get
```
Show an agent

Usage: herdr agent get <target>

Arguments:
  <target>

```

## herdr agent list
```
List agents

Usage: herdr agent list

```

## herdr agent send-keys
```
Send key presses to an agent

Usage: herdr agent send-keys <TARGET> <KEY>...

Arguments:
  <TARGET>
          

  <KEY>...
          

Use esc as the canonical Escape key name; escape is also accepted.

```

## herdr agent attach
```
Attach directly to an agent terminal

Usage: herdr agent attach <TARGET> [OPTIONS]

Arguments:
  <TARGET>
          

Options:
      --takeover

```

## herdr pane send-keys
```
Send key presses to a pane

Usage: herdr pane send-keys <PANE_ID> <KEY>...

Arguments:
  <PANE_ID>
          

  <KEY>...
          

Use esc as the canonical Escape key name; escape is also accepted.

```

## herdr pane move
```
Move a pane

Usage: herdr pane move [OPTIONS] <PANE_ID>

Arguments:
  <PANE_ID>
          

Options:
      --tab <TAB_ID>
          

      --split <DIRECTION>
          [possible values: right, down]

      --target-pane <ID>
          

      --ratio <FLOAT>
          

      --new-tab
          

      --workspace <ID>
          

      --new-workspace
          

      --label <TEXT>
          

      --tab-label <TEXT>
          

      --focus
          

      --no-focus

```

## herdr workspace list
```
List workspaces

Usage: herdr workspace list

```

## herdr integration install
```
Install an integration

Usage: herdr integration install <TARGET>

Arguments:
  <TARGET>
          [possible values: pi, omp, claude, codex, copilot, devin, droid, kimi, opencode, kilo, hermes, qodercli, cursor, mastracode]

```

## herdr integration status
```
Show integration status

Usage: herdr integration status [OPTIONS]

Options:
      --outdated-only

```

