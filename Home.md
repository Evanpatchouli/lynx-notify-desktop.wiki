# Lynx Notify 使用手册

Lynx Notify 是 Windows 桌面通知工具，支持一次性、循环和每天／每周定期提醒。关闭管理面板后，程序仍通过系统托盘在后台运行；从托盘选择“退出”才会停止调度。

**适用版本：v0.1.0 · Windows 10 / 11 x64。** 手册涵盖下载安装到日常使用，时间与调度规则已按该版本源码核对。

<img src="https://raw.githubusercontent.com/wiki/Evanpatchouli/lynx-notify-desktop/assets/task-list.png" alt="Lynx Notify 任务列表：新建任务、提醒模板、启用开关和下次执行时间" width="430">

*任务管理面板（Web Preview 示例数据）。*

<img src="https://raw.githubusercontent.com/wiki/Evanpatchouli/lynx-notify-desktop/assets/notification-stack.png" alt="三张半透明桌面通知卡片的堆叠效果" width="400">

*通知卡片堆叠（Web Preview）。手册中的 Web Preview 图片用于说明界面；后台调度、系统托盘和真实桌面通知在 Windows 程序中运行。*

## 阅读顺序

1. [安装与快速上手](Installation-and-Quick-Start)
2. [创建与管理任务](Tasks)
3. [模板变量与自定义间隔](Variables-and-Expressions)
4. [卡片样式与通知位置](Appearance)
5. [后台运行、备份与常见问题](Background-and-FAQ)

## 下载

从 [v0.1.0 发布页](https://github.com/Evanpatchouli/lynx-notify-desktop/releases/tag/v0.1.0) 下载 `LynxNotify-0.1.0.zip`，完整解压后运行 `LynxNotify.exe`。请保留程序目录中的 DLL、data 与 bundle 等配套文件。

## 三种任务

| 类型 | 适合的场景 |
| --- | --- |
| 一次性 | 指定日期和时间提醒一次 |
| 循环 | 每隔一段时间提醒，可限制次数或结束时间 |
| 定期 | 每天或每周选定星期的固定时刻提醒 |

时间按 Windows 本地时区计算；标题和正文中的变量在发布前替换。

## 第一次使用，按这四步

1. 下载运行包并完整解压，启动 `LynxNotify.exe`。
2. 进入 **设置 → 发送桌面预览**，确认可以看到通知。
3. 回到 **任务 → ＋ 新建 → 一次性**，填写未来一两分钟的触发时间、标题和内容并保存。
4. 检查启用开关与“下次”时间。面板可以关闭，程序会继续在托盘运行。

## 最容易忽略的规则

- **循环起始时间留空，保存后立即提醒第一条**；想稍后开始，请填未来时间。
- 设置中的位置、样式、透明度、显示时长修改后自动保存，对所有任务生效。
- 一次性任务触发后自动停用。列表中的变量保留模板写法，桌面发布时才替换。
- 停用和重新启用保留循环次数；编辑保存循环／定期任务会重置次数、重算计划。
- 应用退出后错过的提醒按任务类型处理，详见 [后台运行与常见问题](Background-and-FAQ)。
- 数据保存在 `%LOCALAPPDATA%\LynxNotify\state.json`，备份前先从托盘退出程序。

需要快速查找问题，可直接看 [常见问题](Background-and-FAQ#常见问题)。
