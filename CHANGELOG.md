# 变更日志

本文件记录 refwatch 的重要变更，格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号用 [语义化版本](https://semver.org/lang/zh-CN/)。

版本号**只来自 git tag**（`v*`）：它同时决定安装包文件名、exe 的文件版本，以及 `build.yml` 是否发 Release。
代码里没有第二处版本字符串，所以不存在“改了一处忘了另一处”。

## [1.3.0] - 2026-12-15

### 变更

- 托盘启动时**直接移除**同名计划任务（`refwatch`）并接管调度，不再弹框询问；
  移除失败时把 `schtasks` 的原因写进状态行与当天日志，`autostart` 关闭时仍移除
  但提示重启后需手动启动（[ADR-0005](docs/adr/0005-tray-app-replaces-scheduled-task.md)）。
- `schtasks` 子进程的 stderr 并入返回值，删除失败不再只剩一个退出码。
- README（中英）、CONTEXT、`install.ps1` 的收尾提示同步。

### 移除

- `task_prompt_done` 配置键 —— 不再需要记住「是否询问过」（旧配置里留着无副作用）。

## [1.2.0] - 2026-10-24

### 新增

- 托盘菜单新增「界面语言 → 中文 / English」子菜单：直接写 `config.json` 的 `language`，
  菜单与面板立即按新语言重画，英文用户不必先打开中文面板。
- 设置面板增加未保存修改提示：改动任意字段（含凭据）都会显示「● 有未保存的修改」，
  关闭、取消、退出或从托盘切语言前先确认，不再静默丢弃。

### 变更

- 设置面板布局：四个页签加宽；窗口默认 1180×799（原 723），仓库列表 12 行；
  状态与说明文字按窗口宽度换行，状态行存在时不再压缩下方内容。
- 通知页凭据按 `.env`/环境变量回填（AppSecret 密文显示，可点「显示」切换）；
  `.env` 说明缩成一行；两个复选框放大。
- 仓库页移除「新仓库首次运行是静默的」提示（行为不变，README 仍有说明）。
- 重拍中英各五页截图；README/CONTEXT/AGENTS 同步。

### 修复

- 状态行重复显示同一轮摘要（`下次 … · 完成 · 5 个仓库 · 已推送 1 条` 出现两遍）。
- QQ 通道的 AppID/AppSecret 字段恒为空白，且在这两个框里的编辑保存时被静默丢弃：
  表单与控件曾用两套键名（`appid`/`secret` 与 `qqbot_*`），现统一按环境变量键小写。
- 切换语言重建面板后，旧的每秒刷新回调仍会访问已销毁控件
  （Tk 报 `invalid command name ..._tick`）。

## [1.1.0] - 2026-10-24

### 新增

- **多通道推送**：`config.json` 新增 `channel`（默认 `qq`），除 QQ 官方机器人外首批支持
  企业微信群机器人（`wecom`）、钉钉（`dingtalk`）、飞书（`feishu`）、Server酱（`serverchan`）、
  Bark（`bark`）；凭据统一写数据目录 `.env`（环境变量优先），钉钉/飞书的可选加签、Server酱/Bark
  的自托管地址都支持。设置面板「通知」页改为通道下拉 + 按通道切换的凭据字段（来回切不丢输入），
  `channels.py` 自带 `--channel` 冒烟 CLI（[ADR-0008](docs/adr/0008-multi-channel-push.md)）。
- 企业微信通道单条 2048 **字节**上限按 UTF-8 贪心再分片（按字符切对 CJK 会超限）。
- **语言统一**（#2）：`config.json` 新增 `language`（`zh` / `en`，默认 `zh`），翻转全部
  运行时文案 —— 摘要、日志行、托盘菜单/状态/弹框、设置面板、面板事件行；
  commit message 等数据不翻译。文案集中在新的 `i18n.py` 双语表，测试守着两张表键一致。
- 设置面板「调度」页新增语言选择；保存即全生效：菜单立即按新语言重画，面板按新语言
  重建，摘要与日志从下一轮换语言；非法值回退 `zh` 并记一条 WARN。

### 变更

- `qq_notify.py` 抛出的错误串改为英文中性诊断文本（内嵌原始 API 返回），
  人话前缀由 `watch.py` 的捕获点按 `language` 翻译。
- `docs/screenshots/` 补全英文界面五页截图，`panel-schedule.png` 重拍（多了语言选择）。
- 一轮的推送状态改名为通道中性：`no-openid`/`token-failed` → `no-recipient`/`setup-failed`
  （退出码契约不变：都映射 1）；QQ 缺 AppID/Secret 从「准备失败」挪到「接收方/凭据未配置」。
- 托盘崩溃日志的凭据脱敏覆盖所有通道的 `.env` 键（webhook/SendKey/Bark key）；
  适配器报错串里的 webhook URL 只保留路径，key 不进日志。

### 修复

- `install.ps1` 的部署清单补上 `i18n.py`（语言统一引入、同周期修复，未影响 1.0.0 用户），
  并新增 `tests/test_deploy_manifest.py` 守卫：根级运行时模块与部署清单两集合必须一致，
  新模块漏登记从此在 CI 就红。

## [1.0.0] - 2026-10-22

首个公开版本：从「纯命令行 + Windows 计划任务」变成「托盘应用 + 图形化配置 + 安装包」。

### 新增

- **托盘应用**（pystray + Pillow + Tk）：常驻通知区域，配置在窗口里改，随时「立即跑一轮」或「预览」；
  取代计划任务成为 Windows 的默认形态（[ADR-0005](docs/adr/0005-tray-app-replaces-scheduled-task.md)、
  [ADR-0006](docs/adr/0006-tray-stack-pystray-pillow-tk.md)）
- **设置面板**四个页签（仓库 / 通知 / 调度 / 高级）+ 日志抽屉：保存即生效，合并写入，
  不认识的键原样保留；配置写坏先备份成 `config.json.bak.<时间戳>`
- **内置调度器**（`interval_minutes`，默认 30）：手动一轮不会移动下次运行时间，支持暂停 / 继续
- **单实例**（`Local\refwatch-tray` 互斥体）与**开机自启**（HKCU Run，托盘菜单可随时开关）
- 首次启动检测旧的 `refwatch` 计划任务，**询问一次**后才删除，绝不静默删除
- **安装包与免安装 zip**：Nuitka `--standalone` + Inno Setup，每用户安装、不需要管理员；
  卸载默认**保留**配置与基线（[ADR-0007](docs/adr/0007-distribution-nuitka-standalone-inno.md)）
- 图标资产由 `tools/make_icon.py` 预生成入库，`--check` 校验产物与生成器同步
- `build.yml`：打 `v*` tag 时构建 exe + 安装包 + zip 并发 Release；exe 冒烟要求退出码 `2`

### 变更

- `watch.py` 拆出可测的轮次接口 `run_round()` → `RoundReport`（退出码 `0`/`1`/`2`），`main()` 变薄
- 配置新增 `interval_minutes` / `autostart` / `task_prompt_done`；`settings.py` 统一负责原子写、
  校验与 `_` 开头的注释键
- 命令行与无头用法完全保留；GUI 依赖只在 `requirements-gui.txt`，CLI 仍是零第三方依赖
- README 中英重写，补托盘用法、运维速查与面板截图（`docs/screenshots/`）；ADR-0003 补记托盘形态

### 修复

- 安装包缺 `ChineseSimplified.isl` 会让 release 步骤 `Compile aborted` → 语言包 vendor 进仓库
  （stock Inno Setup 只带 29 个 `.isl`，不含中文）
- `build.yml` 的版本名去掉文件名非法字符（`workflow_dispatch` 到分支时 `ref_name` 带 `/`）
- `tray.py` 无头透传时显式传 `--config`，否则 `--root` 之外的配置路径会被忽略

### 说明

- `git` **不随包分发**：需要自己装 Git for Windows 并在 `PATH` 里
- 面板只做配置与预览：重置基线、删镜像仓这类破坏性操作仍然要手动来（见 README「运维速查」）
