# pi-crew —— Claude 设计 / pi 执行 / herdr 可观测 的多智能体工作流

打包日期 2026-07-26 · 实机环境:pi 0.82.1 + herdr 0.7.5 + Claude Code(Linux)

## 这套东西解决什么

把「架构判断」和「敲实现」拆开:

- **Claude** 只做顶层设计、写任务书、验收、给返工反馈,**不替 worker 写实现代码**;
- **实现**派给 [pi](https://pi.dev) 驱动的便宜模型(glm-5.2 / gpt-5.6);
- **[herdr](https://github.com/ogulcancelik/herdr)** 把每个 worker 放进独立 tab,人可以随时看、随时插手。

比直接用 Claude 自带 subagent 强的地方只有两条,但都是实测撞出来的:

1. **跨家族隔离**。作者模型对自己的产出有知识诅咒,会下意识绕开自己埋的坑。Claude 写的初版交给另一家族的模型去测/走查,能撞出 Claude 自己测不出的问题。
2. **过程可观测**。worker 的思考在 herdr tab 里全程可见。看它对任务书的误读和另辟蹊径,暴露的常常是**任务书和顶层设计本身**的不完善——这个反馈 subagent 的一段总结给不了。

你要是改这套流程,建议优先保住这两条性质。

## 包里有什么

```
pi-crew-share/
├── README.md                    ← 你在读的
├── SKILL.md                     ← 技能本体,放进 ~/.claude/skills/pi-crew/ 就能用
├── scorecard.jsonl              ← 我这边跑出来的战绩记录(12 条,建议先读再清空)
├── SETUP.md                     ← 从零装 pi + herdr + 打通状态上报
├── setup/
│   ├── models.json.example      ← cliproxy 网关 provider 配置(key 已脱敏)
│   └── settings.json.example    ← pi 全局默认(provider / thinking 档位)
└── reference/
    ├── field-notes.md           ← 踩坑笔记:CLI 漂移、mise 升级、通知静默失败等
    ├── herdr-cli.md             ← herdr 0.7.5 实机导出的命令签名速查
    └── pi-docs/                 ← pi 官方文档相关篇目(MIT,随包带走,方便你改)
        ├── quickstart.md  index.md  pi-README.md
        ├── providers.md  custom-provider.md  models.md   ← 换模型/接自己的网关看这三篇
        ├── settings.md  packages.md  environment-variables.md
        ├── skills.md  extensions.md                       ← 想给 pi 端加能力看这两篇
        ├── session-format.md                              ← 想解析 worker 全过程 .jsonl 看这篇
        └── security.md
```

## 5 分钟上手

1. 按 `SETUP.md` 装好 pi + herdr,跑通 `herdr integration status`(pi 必须是 installed,状态上报全靠它)。
2. `cp -r` 本目录的 `SKILL.md` + `scorecard.jsonl` 到 `~/.claude/skills/pi-crew/`。
3. 在 herdr 里开一个 Claude Code,说「用 pi-crew 派个活:<你的需求>」。

正常的一轮长这样:Claude 写 `<workdir>/.pi-task/TASK.md` → 建 tab、起 pi、发 prompt → 后台 `herdr agent wait` 等 idle → 读 `REPORT.md` + 亲自跑验收命令 → 合格就汇总,不合格就把问题发回同一会话返工。

## 你大概率要改的地方

| 位置 | 改什么 |
|---|---|
| `SKILL.md`「角色分工」「模型分派策略」 | provider/model 名换成你自己的。我用 `zai-coding-cn/glm-5.2`(主力,1M 上下文,内置 provider,填个 key 就能用)+ `cliproxy/gpt-5.6-sol`(经 cliproxy 网关,要自己写 `models.json`)。**要点不是这两个具体模型,是「主力便宜模型 + 另一家族的评审/接手模型」这个配对**。只想跑 glm 一条线的话,`setup/models.json.example` 整个可以不管。 |
| `SKILL.md` 四属性路由(上下文规模/任务形态/可验证性/风险) | 阈值按你的模型改。比如你的二号位不是 400K 上下文,「超大上下文优先 glm」这条就得重算。 |
| `scorecard.jsonl` | 先读一遍(里面记了模型特有的失误模式,见下),然后**清空**——它是给分派做证据的,别混着别人的战绩用。 |
| `SKILL.md`「派发」小节的命令 | 你的 herdr 版本不同就会漂。以 `reference/herdr-cli.md` 的导出方式重新生成一份。 |
| 并行任务数 ≤3 | 纯粹是「人看得过来」的经验值,按你自己习惯调。 |

## scorecard 里已经有的教训(直接抄)

- **绝对路径要在 TASK.md 里明确写「按字面绝对路径写」**。gpt-5.6 把产物写到相对路径 `workdir/notes/` 而不是给的绝对路径,加了这句之后没再犯。
- **让模型扫长 PDF 时,先把空白页/纯图片页清单给它**。glm 逐页读完 603 页没抽样,但 208 个页码引用里 5 个落在 `pdftotext` 抽不出的图片页上,串到相邻页去了。
- **弱验证产物必须双模型交叉**(一个产出、另一个批判),不同家族的盲区不相关。
- **验收标准要能机械检查**。实测能机械验的任务(每周工时精确 20.0、编号连续、路径真实存在)基本一轮过;验不了的地方就是返工来源。
- **同模型也能当审稿人——只要隔离会话 + 隐藏作者身份**。让 gpt-5.6 独立评审它自己刚改写的文档,10 条问题里抓出的两处技术硬错误恰是原稿就有的:改写只动行文没动技术判断,所以在技术层面它仍是新鲜眼睛。
- **`herdr agent wait --until idle` 会被瞬时 idle 误触发提前返回**,长任务改用轮询产物文件。这条踩过两次,见 `reference/field-notes.md` 第 4 条。

> 包里这份 scorecard 的任务名和涉及具体项目的细节我做了脱敏,保留的是机制层面的教训。



## 一句话免责

这是我个人日常在用的流程,不是团队规范。herdr 和 pi 都在快速迭代,CLI 会变;`reference/` 里的东西是 2026-07-26 的实机快照,过期了以你本机 `-h` 为准。
