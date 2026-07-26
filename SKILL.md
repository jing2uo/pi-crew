---
name: pi-crew
description: Claude 做顶层设计与验收、pi (glm / gpt-5.6) 做执行、herdr 提供全程可观测的多智能体工作流。用户说「派给 pi / 让 glm 干 / pi-crew」时触发。
---

# pi-crew: Claude 设计 → pi 执行 → Claude 验收

## 角色分工

- **Claude (你)**: 架构师 + 验收官。拆解需求、写任务书、派发、监控、验收、给返工反馈。**不替 worker 写实现代码**。
- **pi + `zai-coding-cn/glm-5.2`**: 主力实现者 (1M 上下文, 带 thinking, 便宜)。
- **pi + `cliproxy/gpt-5.6-sol`**: 规划型实现者 / 交叉评审 (400K 上下文, 128K 最大输出, 带 reasoning, 走 cliproxy 网关的 Responses API)。同 provider 还暴露了 `gpt-5.6-luna`、`gpt-5.5` (规格同), 可作双发竞争或交叉评审的第三视角; 网关上另有 gpt-5.4-mini 等未加。

## 模型分派策略 (Claude 自己评估, 不要让用户拆)

用户只给需求; 拆任务和选模型是你的职责。派发前先读 `scorecard.jsonl` (同目录) 里的历史战绩, 再按下面四个属性给每个任务打分决策:

1. **上下文规模**: 需要读/改的代码量大 (跨多文件、大 repo、长日志) → glm (1M ctx)。gpt-5.6 是 400K, 超大上下文任务仍优先 glm。
2. **任务形态**: 结构化/机械型 (写测试、重构、迁移、样板代码、按明确 spec 实现) → glm 强项。规划密集型 (需求模糊、需要自己设计方案、多步依赖预判) → gpt-5.6, 或 glm 实现 + gpt-5.6 先出方案。
3. **可验证性**: 验收标准能机械检查 (测试、退出码、diff 审查) → 放心给便宜的 glm 跑, 反正验收兜底。弱验证产物 (设计文档、评审意见、分析结论) → 必须双模型交叉 (一个产出、另一个批判), 不同家族的模型盲区不相关。
4. **风险/爆炸半径**: 改核心逻辑、难回滚、影响面大 → glm 实现 + gpt-5.6 独立评审 diff; 极关键的可双发竞争同一任务, 你择优合并。

**级联返工 (cascade)**: 默认先派 glm (便宜优先)。同一任务验收失败 2 轮后不要再原地返工——把 TASK.md + 失败的 REPORT.md + diff 打包换 gpt-5.6 接手; 若换手后仍failed 1 轮, 停下升级给用户。你的亲自验收就是级联的质量信号, 不需要模型自评置信度。

**thinking 档位**: 所有模型都支持 `--thinking off..max` (gpt 系经 Responses API 映射为 reasoning effort)。pi 全局默认已设为 high (settings.json 的 defaultThinkingLevel); 机械/批量任务派发时显式降到 low 省时间。

**战绩记录 (每次验收后必做)**: 向 `~/.claude/skills/pi-crew/scorecard.jsonl` 追加一行:
`{"date":"YYYY-MM-DD","task":"<task-id>","model":"glm-5.2|gpt-5.6-sol","kind":"<实现|重构|测试|评审|设计|...>","rounds":<返工轮数>,"outcome":"accepted|handed-off|escalated","note":"<一句话, 尤其记录模型特有的失误模式>"}`
路由前读它: 某类任务某模型 rounds 持续偏高就调整默认分派。这是让分派随证据进化的机制, 不要省略。

**新鲜眼睛原则** (pulumi 环境管理实战验证): Claude 自己写的初版, 测试/走查任务优先派给 pi 里的跨家族模型——作者模型有知识诅咒, 会下意识绕开自己埋的坑, 跨家族的独立视角能撞出 Claude 测不出的问题。验收时不要只看 worker 的结论, 抽读它的思考过程 (session .jsonl / tab 里的 thinking): 它对任务书的误读和另辟蹊径, 常常暴露的是任务书和顶层设计本身的不完善。

## 任务协议 (基于文件, 不刮终端)

每个任务一个工作目录 (项目目录 / git worktree / 独立目录):

- 派发前 Claude 写 `<workdir>/.pi-task/TASK.md`: 背景、目标、约束、**可机械检查的验收标准**、产物清单。
- TASK.md 末尾必须包含: 「完成后在 `.pi-task/REPORT.md` 写报告 (做了什么、改动文件、如何自测、遗留问题), 写完停下等待反馈, 不要退出。」
- 验收只看: REPORT.md + git diff / 文件 + 实际运行结果。

## 派发 (每任务一个 herdr tab, 用户全程可见)

```bash
# 1. 先建 tab (agent start 要求 pane 已在 shell 提示符, 不能自己建), pane_id 取输出的 root_pane.pane_id
#    --workspace 必带: 不带时 tab 落到「当前被 focus 的 workspace」, 用户在你干活时切走一次,
#    pi 就被丢到别的 space 去了。$HERDR_WORKSPACE_ID 是你自己这个 pane 所在的 space, 钉住它,
#    worker tab 就永远跟派发它的 Claude 待在同一个 space。
#    (变量为空时会报 workspace_not_found 且不建 tab —— 说明你没跑在 herdr 里, 去掉该参数重试。)
herdr tab create --workspace "$HERDR_WORKSPACE_ID" --cwd <workdir> --label <task-id> --no-focus

# 2. 在该 pane 里起 agent, task-id 作为名字 (也是后续所有命令的 target)
#    --kind 是必填的 agent 类型; `--` 之后只写 pi 的参数, 不重复写 pi 本身
herdr agent start <task-id> --kind pi --pane <pane_id> -- \
  --provider zai-coding-cn --model glm-5.2     # 或 --provider cliproxy --model gpt-5.6-sol

# 3. 发任务 (prompt = 写文本 + 回车提交, 一步到位; 不需要再补 send-keys enter)
herdr agent prompt <task-id> "请读取 .pi-task/TASK.md 并完成任务, 严格遵守'完成后必做'一节." \
  --wait --until working --timeout 20000
```

CLI 会漂移, 报 `unknown option` 时先 `herdr <sub> <cmd> --help` 看当前签名再改, 不要硬试。
已知变化 (2026-07 验证): `agent start` 不再接受 `--cwd`/`--no-focus`, 改为 `--kind` + `--pane`;
`agent send` 已并入 `agent prompt`; `agent wait` 的 `--status` 改名为 `--until`。

## 监控

- 完成信号: `herdr agent wait <task-id> --until idle --until blocked --timeout <ms>` — **必须用 run_in_background 的 Bash 跑**, 不要前台阻塞; 多任务并行时每个任务一个后台 wait。
- wait 超时会非零退出且 stdout 为空 — 视为「还没好」, 续等或介入。
- 过程抽查: `herdr agent read <task-id> --lines 40`。
- 完整过程记录: `herdr agent get <task-id>` 返回的 `agent_session.value` 是 pi 的 session .jsonl, 可直接 Read 分析它每一步做了什么。
- 全局状态: `herdr agent list` (JSON, 含每个 agent 的 working/idle/blocked)。
- `blocked` 状态 = pi 在等确认 (通常是工具权限), `agent read` 看清楚在问什么后用 `pane send-keys` 回应, 或提醒用户 attach 处理。

## 验收循环 (最多 3 轮)

1. idle 后: 读 `.pi-task/REPORT.md`、看 diff、**亲自运行**验收标准里的检查 (测试/命令), 不信 REPORT 的自述。
2. 不合格 → 把具体问题 `herdr agent send` 回同一会话 (上下文还在) + `pane send-keys enter`, 继续后台 wait → 复验。
3. 3 轮仍不合格 → 停止返工, 向用户汇报差距与建议。
4. 合格 → 汇总结果给用户; 问题 tab 保留现场, 干净的任务可 `herdr tab close <tab_id>` (先 `herdr agent get` 拿 tab_id)。

## 注意事项

- pi 会话在 worker 停下后仍然存活, 反馈直接发同一 target, 不要新开会话返工。
- 用户可随时点进 tab 或 `herdr agent attach <task-id>` 插手; 若发现用户已介入 (pane 里有非自己发的输入), 先 read 了解情况再继续。
- 并行任务数建议 ≤3, 避免用户看不过来。
- 模型清单变化时用 `pi --list-models` 重新确认 provider/model 名。
