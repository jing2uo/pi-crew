# 从零搭起来

目标状态:在 herdr 里跑着 Claude Code,它能建 tab、在里面起 pi、发任务、等状态、读过程。
下面每一步末尾都有验收命令,过不了别往下走。

参考:`reference/pi-docs/quickstart.md`(pi 上手)、`reference/pi-docs/providers.md`(接 provider)、`reference/herdr-cli.md`(herdr 命令签名)。

## 1. 装 pi 和 herdr

我这边工具链一律走 [mise](https://mise.jdx.dev),两个工具都在 mise registry 里:

```bash
mise use -g pi@latest herdr@latest
```

不用 mise 的话:

- pi:`npm i -g @earendil-works/pi-coding-agent`(也有 `aqua:earendil-works/pi` / GitHub release)
- herdr:GitHub release `ogulcancelik/herdr`,或 `aqua:ogulcancelik/herdr`

**验收**

```bash
pi --version      # 我这边 0.82.1
herdr --version   # 我这边 0.7.5
```

顺手装上 `libnotify-bin`(Debian 系),否则 herdr 的系统通知会**静默失败**——有声音、日志 ok、就是不弹窗。详见 `reference/field-notes.md`。

## 2. 配 pi 的 provider / 模型

pi 的凭据放 `~/.pi/agent/auth.json`(0600),自定义 provider 放 `~/.pi/agent/models.json`,全局默认放 `~/.pi/agent/settings.json`。

> **别手写 JSON,让 Claude 写。** 最省事的做法:把 `reference/pi-docs/providers.md`、`custom-provider.md`、`models.md` 连同 `setup/models.json.example` 一起丢给 Claude Code,告诉它你的网关地址/key/要哪几个模型,让它直接落盘 `~/.pi/agent/models.json` 和 `settings.json`,再让它跑一遍下面的验收命令。字段规格(api 类型、reasoning、上下文/输出上限)正是最容易猜错的部分,交给读了文档的 Claude 比照着例子改稳。下面的内容是给你自己核对用的。

**只跑 glm 一条线的话,这一步就一行 JSON**:glm 走 z.ai 的 coding plan,是 pi 的内置 provider,不需要 `models.json`,下面的自建网关一节整段可以跳过。

**内置 provider(有 key 就能用)**——写进 auth.json 即可:

```json
{
  "zai-coding-cn": { "type": "api_key", "key": "..." }
}
```

内置 provider 的完整清单和对应环境变量见 `reference/pi-docs/providers.md` 的表格。

**自建 / 代理网关**(可选,想要第二家族模型时才需要)——我这边二号位 gpt-5.6 是经 cliproxy 网关拿到的,照抄 `setup/models.json.example` 改 baseUrl 和 key:

```bash
cp setup/models.json.example ~/.pi/agent/models.json
$EDITOR ~/.pi/agent/models.json   # 换 baseUrl + apiKey,provider 名随便起
```

写这个文件时最容易踩的坑:**规格别猜**。我一开始把 gpt-5.6 手写成 `completions` API、无思考、128K 上下文,结果白白按弱模型用;实际网关原生支持 Responses API 和 reasoning effort,改成 `"api": "openai-responses"` + `"reasoning": true` + 400K/128K 之后完全是另一个模型。字段含义见 `reference/pi-docs/custom-provider.md` 和 `models.md`。

**全局默认**(可选):`cp setup/settings.json.example ~/.pi/agent/settings.json`,里面设了默认 provider/model 和 `defaultThinkingLevel: high`;`hideThinkingBlock` 我在样例里给成 `false`,这样思考过程直接显示在 tab 里——这套流程就指望这个看 worker 怎么想的。

**验收**

```bash
pi --list-models              # 你配的 provider/model 应当出现
pi --provider <p> --model <m> "回复 ok 两个字"   # 通道冒烟
```

## 3. 打通 herdr ← pi 的状态上报

Claude 靠 `herdr agent wait <task> --until idle` 判断 worker 干完了。这个状态不是靠刮终端猜的,是 pi 侧一个扩展主动上报的,必须装:

```bash
herdr integration install pi
herdr integration status        # pi 应为 installed 且非 outdated
```

它会往 `~/.pi/agent/extensions/herdr-agent-state.ts` 写一个由 herdr 托管的扩展(文件头写着「重装会覆盖」,别手改它;要加自己的钩子就在旁边另建文件)。原理:pi 在 herdr pane 里跑时环境里有 `HERDR_ENV=1` / `HERDR_SOCKET_PATH` / `HERDR_PANE_ID`,扩展通过这个 socket 上报 working/idle/blocked 和 session 文件路径。

herdr 每次升级后都值得再跑一次 `herdr integration status --outdated-only`。

## 4. 装技能

```bash
mkdir -p ~/.claude/skills/pi-crew
cp SKILL.md scorecard.jsonl ~/.claude/skills/pi-crew/
: > ~/.claude/skills/pi-crew/scorecard.jsonl    # 建议清空,换成你自己的战绩
```

然后**在 herdr 里**开 Claude Code(不在 herdr 里跑,`$HERDR_WORKSPACE_ID` 为空,建 tab 会报 `workspace_not_found`)。

## 5. 端到端冒烟

让 Claude 派一个 fizzbuzz 级别的任务。或者你自己手跑一遍,确认四个动作都通:

```bash
# 建 tab(--workspace 必带,否则 tab 会落到当前被 focus 的那个 workspace)
herdr tab create --workspace "$HERDR_WORKSPACE_ID" --cwd /tmp/smoke --label smoke --no-focus

# 在返回的 root_pane.pane_id 里起 pi
herdr agent start smoke --kind pi --pane <pane_id> -- --provider <p> --model <m>

# 发 prompt(写文本 + 回车提交,一步到位)
herdr agent prompt smoke "在当前目录写一个 hello.txt,内容 hello" --wait --until idle --timeout 60000

# 看过程 / 拿完整 session .jsonl 路径
herdr agent read smoke --lines 40
herdr agent get smoke      # agent_session.value 就是 pi 的 session 文件
```

四个都通就算装好了。`agent_session.value` 那个 .jsonl 的格式见 `reference/pi-docs/session-format.md`——想自己写工具分析 worker 的每一步就靠它。

## 环境差异提示

- 我这套在 Linux + Hyprland + alacritty 上跑。herdr 支持 macOS,但通知、点击聚焦那部分包装脚本是 Linux 专属的,你那边要另写。
- 远程开发场景 herdr 支持 `--remote <ssh-target>` attach,两端 herdr 版本要严格一致。
