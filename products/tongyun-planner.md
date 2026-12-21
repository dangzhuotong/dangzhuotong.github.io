# 橦云手帐

**一句话：** 本地优先的手帐式桌面应用。待办、日记和番茄钟放在同一个窗口里，数据默认只在你的电脑上。

**为谁：** 想把日记写成一点仪式、又在意隐私的人。学生、上班族，或者不想把日常交给云笔记的人。

**能干什么：**
- **四象限待办：** 矩阵、列表、日历三种看法，可选 AI 分类。四象限和清单默认只显示「今天要做」，可切换日期范围，并按「工作 / 生活 / 学习」标签筛选。
- **翻页日记：** 带书脊和横格的拟物手帐，可选克制的 AI 暖评。
- **番茄钟：** 和白噪音、便签、专注统计放在一起。外部白噪音（YouTube / B 站）在独立进程里播放，小窗出问题不会拖住主窗口。
- **数据在本机：** 本地优先，无需注册账号。默认同步是关的。要同步再自己开 WebDAV，里面有坚果云预设，也可以填别的地址。
- **内置插件：** 插件随应用打包，在「设置 → 插件」里启停；停用只隐藏入口，不删除已有数据。目前内置「朝花夕拾」（热榜、RSS 与稍后读）。
- **AI 助手接入：** 桌面版的本机 Agent / MCP 接口默认关闭，在「设置 → Agent」按客户端授权，只能查询和逐条新建任务、便签、日记；操作记录留在本机，授权可随时撤销。
- **中英界面：** 默认中文，设置里可以换成 English。

**技术栈：** Tauri 2、React 19、Rust、TypeScript

**仓库：** https://github.com/dangzhuotong/tongyun-planner

**安装 / Release：** [Releases · 最新版](https://github.com/dangzhuotong/tongyun-planner/releases/latest)。当前公开版本是 v1.2.8。Windows 用 [exe](https://github.com/dangzhuotong/tongyun-planner/releases/download/v1.2.8/TongyunPlanner_1.2.8_x64-setup.exe) 或 [msi](https://github.com/dangzhuotong/tongyun-planner/releases/download/v1.2.8/TongyunPlanner_1.2.8_x64_en-US.msi)，macOS 用 [Universal dmg](https://github.com/dangzhuotong/tongyun-planner/releases/download/v1.2.8/TongyunPlanner_1.2.8_universal.dmg)，Linux 用 [AppImage](https://github.com/dangzhuotong/tongyun-planner/releases/download/v1.2.8/TongyunPlanner_1.2.8_amd64.AppImage) 或 [deb](https://github.com/dangzhuotong/tongyun-planner/releases/download/v1.2.8/TongyunPlanner_1.2.8_amd64.deb)。安装包没有做代码签名，也没有 Apple 公证。Windows 若被 SmartScreen 拦住，选「更多信息 → 仍要运行」。

**许可：** MIT

**状态：** 可用

## 界面截图

与产品页同一批图（`../assets/`）：

![主页：问候、今日待办与 AI 散文](../assets/dashboard.png)

![翻页日记本](../assets/journal.png)

![四象限优先级看板](../assets/matrix-view.png)

![番茄钟与白噪音](../assets/pomodoro.png)

![日历日程](../assets/calendar-view.png)

![专注统计](../assets/analytics.png)

另有桌面小组件示意：[widget.png](../assets/widget.png)
