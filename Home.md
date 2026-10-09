# Lynx Notify 使用手册

Lynx Notify 是 Windows 桌面通知工具，支持一次性、循环和每天／每周定期提醒。关闭管理面板后，程序仍通过系统托盘在后台运行；从托盘选择“退出”才会停止调度。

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
