# refwatch

一个本地运行的 GitHub 变更监视器：从镜像仓里读出 ref 的 SHA，与上一轮的基线比对，
把「哪些 ref 发生了什么」整理成摘要，经**推送通道**送到接收方。

## Language

### 仓库与抓取

**被监视仓库 (watched repository)**:
GitHub 上的一个 `owner/name`，在 `config.json` 的 `repos` 里出现一次。
_Avoid_: 项目、目标、GMP

**镜像仓 (mirror repo)**:
被监视仓库在本地的一个 bare 副本，只 `git fetch`，永远没有工作区。
_Avoid_: 克隆、本地仓、worktree

**ref 基线 (ref baseline)**:
某个 ref 上一轮看到的 SHA；`state.json` 里 `refs` 映射的一项，是整个工具的唯一真相。
_Avoid_: 快照、diff、上次提交

**静默基线 (silent baseline)**:
首次看到某个被监视仓库（或发现基线为空）时，只记录 SHA、不发消息的那一轮行为。
_Avoid_: 初始化、首次同步

### 变更

**事件 (event)**:
一个 ref 在一轮里发生的变化，只有四种：update、rewritten、new、deleted。
_Avoid_: 变化、diff、更新通知

**历史改写 (rewritten)**:
新 SHA 不是旧 SHA 的祖先，例如 force-push、rebase、tag 被移动。
_Avoid_: 冲突、回滚

**摘要 (digest)**:
一轮里某个被监视仓库的所有事件合成的一条人类可读文本。
_Avoid_: 报告、消息体

**compare 链接 (compare link)**:
GitHub 的 `old..new` 对比页，用来替代 diff 本体。
_Avoid_: diff 链接、补丁链接

**分片 (chunk)**:
摘要超过 `chunk_limit` 时切出来的单条可发送文本。
_Avoid_: 分段、part

### 运行

**一轮 (run)**:
一次完整执行：取锁 → 逐仓库 fetch → 比对 → 发送 → 落盘状态。
_Avoid_: 扫描、任务、job

**推送通道 (channel)**:
`config.json` 的 `channel` 所选的目的地类型（`qq` / `wecom` / `dingtalk` / `feishu` /
`serverchan` / `bark`；缺省与非法值都回退 `qq`）。单选。凭据全在 `.env`，只有 qq 的
接收方 openid 是 config 键。
_Avoid_: 通知渠道、目的地、provider

**推送接缝 (deliver seam)**:
`channels.py` 的 `prepare(cfg, root) -> send(text)`，是本工具唯一知道「消息怎么送出去」的
地方；`run_round` 的 `deliver_fn` 参数是它的注入点。
_Avoid_: 插件、notifier（「通道」现在指上面的领域词，不再是被避开的词）

**失败计数 / 告警 (fail count / alert)**:
连续抓取失败次数；达到 `fail_alert_threshold` 推一条告警，成功后清零。
_Avoid_: 错误率、重试次数

**接管 (take over)**:
锁文件年龄超过 `lock_stale_sec` 后，新一轮删掉旧锁并取得锁。
_Avoid_: 抢占、超时

**dry-run**:
只打印将要发送的内容，不发送、**不推进 ref 基线**。
_Avoid_: 试运行、validation

### 托盘与设置

**托盘应用 (tray app)**:
常驻在通知区域的进程，Windows 上的默认运行形态；它自己持有**调度周期**并触发**一轮**。
_Avoid_: 客户端、GUI、守护进程

**调度周期 (interval)**:
`config.json` 的 `interval_minutes`，**托盘应用**跑下一轮的间隔。
_Avoid_: 频率、轮询间隔

**设置面板 (settings panel)**:
**配置**的可编辑投影，落盘仍然是 `config.json`；它不读写 `state.json`。
有未保存的修改时会显示提示，关闭/退出前先确认，不静默丢弃。
_Avoid_: 选项、首选项、UI

**预览 (preview)**:
**设置面板**里对 **dry-run** 的呈现，语义完全相同（不发送、不推进基线）。
_Avoid_: 试运行（与 dry-run 重复）

**手动一轮 (manual round)**:
菜单里的「立即运行一轮」，不改变**调度周期**，也不挪动下一次的时间点。
_Avoid_: 刷新、同步

**暂停 (paused)**:
只停**调度**、不影响**手动一轮**；进程内状态，不落盘。
_Avoid_: 停止、关闭

**单实例 (single instance)**:
同一台机器只能有一个**托盘应用**；第二次启动弹框告知图标位置。
_Avoid_: 互斥锁、多开

**自启 (autostart)**:
`config.json` 的 `autostart` 是真相，登录时写 `HKCU\...\Run` 是它的投影。
_Avoid_: 开机启动项、startup

**语言 (language)**:
`config.json` 的 `language`（`zh`|`en`，默认 `zh`），翻转**全部运行时文案**：摘要、日志行、
托盘菜单/状态/弹框、设置面板、面板事件行。面板「调度」页与托盘「界面语言」子菜单都能改，
保存即全生效；非法值回退 `zh` 并记 WARN。
_Avoid_: locale、i18n、翻译

**设置面板** 只写**配置**；没有「旧计划任务问过没有」这类书签键 —— 同名计划任务在托盘启动时
直接移除，不需要记住询问状态。

## Relationships

- 一个**被监视仓库**对应一个**镜像仓**（1:1）
- 一个**镜像仓**有多条 **ref 基线**（1:N）
- 一次**一轮**在每个**被监视仓库**上产生 0..N 个**事件**
- **事件**决定**摘要**内容；**摘要**被切成 1..N 个**分片**
- **ref 基线**只在「一轮完整成功」后推进；dry-run 与抓取失败都不推进
- **推送接缝**把**分片**交给当前**推送通道**的发送器；通道自己的硬上限（如 wecom 的
  2048 字节）由通道内再分片解决，不影响 `chunk_limit` / `max_chunks_per_repo` 的语义
- **托盘应用**每**调度周期**触发一次**一轮**；它和**计划任务**互为替代，同一 root 只该有一个
  （托盘启动时会移除同名计划任务，避免两套调度抢锁）
- **设置面板**只写**配置**（含凭据所在的 `.env`），从不碰 **ref 基线**
- **预览**与 **dry-run** 是同一个概念的两个界面；**手动一轮**与**暂停**都不改变**调度周期**
- **语言**只翻「文案」，不翻「数据」：commit subject/author、repo slug、ref 名、URL、
  git 与 QQ API 的原始输出是**数据**，永远原样；同一轮里六层文案语言一致，不混排

## Example dialogue

> **Dev:** 「这轮 main 有变化吗？」
> **Maintainer:** 要看是**事件**还是内容变化：SHA 变了但不加新提交（force-push），那也是一个**事件**——**历史改写**。
>
> **Dev:** 「那我把 dry-run 跑一遍，基线就推进了，真跑时就不报了？」
> **Maintainer:** 不会。dry-run **不推进 ref 基线**，这正是它存在的理由；推进只发生在完整成功的一轮之后。
>
> **Dev:** 「抓取挂了但消息发出去了？」
> **Maintainer:** 抓取失败不产生**事件**，只累加**失败计数**；同一个仓库连续失败到阈值才发一条**告警**，成功后清零。

## Flagged ambiguities

- "变化" 曾被同时用来指「提交内容变了」和「ref 上出现了一个**事件**」——统一用**事件**，
  「内容变化」只在讨论 diff 时使用。
- "推送" 与 "通知" 混用：**抓取**（fetch）是拉数据，**推送**（deliver）是发消息。两者失败互不相干。
- "rewrite" 在 git 里分 rebase 和 force-push 两种，本工具不区分，统一叫**历史改写**——
  因为对一个被监视的 ref 来说，两者的可观测结果相同。
- `notify` 只指「是否经**推送通道**发送」，**不**用来指托盘气泡、弹框之类的界面提示。
- 「**配置** (`config.json`)」与「**设置面板**」不是两份真相：设置是配置的投影，
  面板每次打开都从磁盘重读，保存时合并写（未知键不丢）。
- 「全中文或全英文」（issue #2）不含**数据**：commit message 不翻译；qq_notify / channels
  抛出的异常串是英文中性诊断文本，拼在已翻译的捕获点前缀之后 —— 它属于「数据」那半边。
