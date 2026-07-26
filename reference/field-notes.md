# 踩坑笔记

都是实机撞出来的,按「你多久会撞上」排序。日期是我这边确认的时间。

## 1. herdr CLI 会漂移,别硬试

命令报 `unknown option` 就先看本机 help,不要凭记忆改参数。

- 详细 help **只认 `-h`**:`herdr agent start -h`。写 `--help` 会退回顶层帮助,看起来像命令不存在。
- zsh 里批量导出 help 要 `herdr ${=c} -h`——zsh 默认不对变量做词拆分,`herdr $c -h` 会把 `"agent start"` 当成一个参数。
- 2026-07 已发生过的变化:`agent start` 不再吃 `--cwd` / `--no-focus`(改成先 `tab create` 再 `--kind` + `--pane`);`agent send` 并入 `agent prompt`;`agent wait` 的 `--status` 改名 `--until`。
- `reference/herdr-cli.md` 是 0.7.5 的快照,重新生成的方法写在文件头。

## 2. 建 tab 一定要带 `--workspace`

`herdr tab create` 不带 `--workspace` 时,tab 落到**当前被 focus 的 workspace**。你在 Claude 干活时切走一次,worker tab 就被丢到别的 space 去了,人再也看不见。

用 `--workspace "$HERDR_WORKSPACE_ID"` 钉死——那是发起者自己 pane 所在的 space。变量为空会报 `workspace_not_found` 且不建 tab,说明你没跑在 herdr 里。

## 3. 发文本 ≠ 提交

老写法 `herdr agent send` 只把文本写进输入框,**不回车**,必须再 `herdr pane send-keys <pane_id> enter`。0.7.x 的 `agent prompt` 是写文本 + 提交一步到位,不用补 enter。混着用会出现「任务发了但 worker 一动不动」。

## 4. 等完成要用后台 Bash

`herdr agent wait <target> --until idle --timeout <ms>` 会阻塞。在 Claude Code 里必须 `run_in_background` 跑,否则整个会话卡住,人也没法插话。多任务并行就每个任务一个后台 wait。

超时是**非零退出且 stdout 为空**——那是「还没好」,不是失败,续等或去 `agent read` 看一眼。

`blocked` 状态 = pi 在等确认(通常是工具权限)。`agent read` 看清在问什么,再用 `pane send-keys` 回应。

**长任务别只信 `--until idle`**(撞过两次,2026-07-24 和 07-26)。pi 在两步之间会有瞬时 idle,`agent wait` 会被它误触发提前返回,Claude 以为干完了、跑去读还不存在的 `REPORT.md`。任务超过几分钟就改成**轮询产物文件是否存在**当完成信号(`wait` 只当兜底),或者 wait 返回后先确认 `REPORT.md` 在再进验收。这条 `SKILL.md` 里还没写死,你抄过去时可以直接补上。

## 5. mise 升级 herdr 会打断在跑的 server(2026-07-16)

herdr server 给插件注入的 `HERDR_BIN_PATH` 取自 `/proc/self/exe`。mise 升级会删掉旧版本目录,如果老 server 进程还在跑,注入路径就变成 `.../0.7.3/herdr (deleted)`,所有插件回调 ENOENT。**症状伪装成「键位失效」或「新版 UI 回归」**,很能骗人。

- 诊断:`ls -la /proc/$(pgrep -f 'herdr server')/exe` 看有没有 `(deleted)`。
- 临时修(不重启、不杀 pane):在旧路径放 symlink 指向新二进制,并额外放一个字面量叫 `herdr (deleted)` 的 symlink。
- 根治:重启 server。`herdr server live-handoff` 在 0.7.4 有已知 bug(新 server 丢插件注册表,且此状态下跑 `plugin install` 会覆写 plugins.json),踩到就冷重启,**重启前别 plugin install**。
- 别在脚本里硬编码 `~/.local/share/mise/installs/<tool>/<ver>`,用 `mise x -- <tool>` 解析;GUI 启动的终端没有 mise shell 激活,用 `$(command -v mise || echo /usr/local/bin/mise)` 兜底。

## 6. 通知静默失败:缺 notify-send(2026-07-17)

herdr 的 `[ui.toast] delivery = "system"` 是 shell 调 `notify-send` 投递的(二进制里硬编码)。机器上没装 `libnotify-bin` 时弹窗静默失败:server 日志里 `notification.show` 照样 `outcome=ok`,一点报错都没有;声音走 `paplay` 不受影响,所以特别容易误判成「通知没触发」去翻日志。

新机器配 herdr 先 `command -v notify-send`。装上立即生效,不用重启 server。

(我额外在 `/usr/local/bin/notify-send` 放了个包装脚本:检测到调用方祖先是 herdr 就加一个 `--action=default=聚焦`,点通知用 `hyprctl` 切回 herdr 窗口,其他调用透传。Hyprland 专属,你要用得自己改窗口管理器那行。)

## 7. 别信 worker 的 REPORT.md

验收只认三样:REPORT.md **对照** git diff / 文件、以及**你亲自跑**验收标准里的命令。实测中 REPORT 写得漂亮但产物落错路径、页码引用串页的情况都出现过——机械检查全过才算过。

顺带:抽读 worker 的思考过程(tab 里的 thinking,或 `agent get` 拿到的 session .jsonl)。它对任务书的误读,暴露的往往是任务书本身写得不够死。
