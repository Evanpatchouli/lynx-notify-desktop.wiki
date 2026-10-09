# 安装与快速上手

[← 手册首页](Home) · [下一章：创建与管理任务 →](Tasks)

## 下载并启动

1. 打开 [v0.1.0 发布页](https://github.com/Evanpatchouli/lynx-notify-desktop/releases/tag/v0.1.0)。
2. 在 **Assets** 中下载 [LynxNotify-0.1.0.zip](https://github.com/Evanpatchouli/lynx-notify-desktop/releases/download/v0.1.0/LynxNotify-0.1.0.zip)。普通用户请选择这个运行包；`Source code` 是源码。
3. 将 ZIP **完整解压**到一个固定目录，例如 `D:\Apps\LynxNotify`。
4. 双击解压目录中的 `LynxNotify.exe`。

适用环境：Windows 10 / 11 x64。运行发布包不需要安装 Node.js、Visual Studio 或自行准备 LynxSDK；这些是从源码构建时的要求。请保留运行包内的 DLL、`data`、`bundles` 和 Lynx core 等配套文件，避免只复制 EXE。

首次启动若还没有任务，面板会显示“还没有通知任务”。下图用示例数据演示有任务时的界面。

<img src="https://raw.githubusercontent.com/wiki/Evanpatchouli/lynx-notify-desktop/assets/task-list.png" alt="任务列表：右上角新建、任务卡片右侧启用开关、底部任务和设置导航" width="430">

*图 1：任务列表（Web Preview 示例；示例任务不会自动添加到桌面版）。*

## 两分钟创建第一条提醒

1. 点击右上角 **＋ 新建**，保留 **一次性**。
2. 填写任务名称，例如“会议提醒”。
3. 将触发时间设置为当前时间之后一两分钟，格式为 `YYYY-MM-DD HH:mm` 或 `YYYY-MM-DD HH:mm:ss`。
4. 填写通知标题和内容，例如“准备参加会议”和“现在是 {{time}}，请打开会议资料。”。
5. 点击右上角 **保存**，或向下滚动后点击 **保存任务**。
6. 返回列表后检查任务开关已开启，并核对“下次”时间。到点后，桌面会出现通知卡片；一次性任务随后自动停用。

<img src="https://raw.githubusercontent.com/wiki/Evanpatchouli/lynx-notify-desktop/assets/task-once.png" alt="一次性任务示例：会议提醒、2026-10-10 09:30、通知标题和正文" width="430">

*图 2：一次性任务表单（Web Preview）。截图日期仅作格式示例，请换成你自己的未来时间。*

> 时间采用 **Windows 本地时区**。省略秒时按 `00` 秒处理。一次性任务若填写了已过去的时间，保存后会很快触发。

## 先检查通知效果

打开底部 **设置**，向下滚动到 **发送桌面预览**。桌面版点击后会立即发布一张预览卡片，不需要等待任务到点。预览不会增加任务执行次数。

<img src="https://raw.githubusercontent.com/wiki/Evanpatchouli/lynx-notify-desktop/assets/settings-preview.png" alt="卡片设置下部：透明度、显示时长、效果预览和发送桌面预览按钮" width="430">

*图 3：预览入口（Web Preview）。浏览器预览只演示面板；实际桌面通知须在 Windows 程序中查看。*

默认设置为右上角、毛玻璃视觉、92% 透明度、显示 8 秒。更多选项见 [卡片样式与通知位置](Appearance)。

## 关闭面板后继续提醒

按住标题栏的空白区域可以拖动面板。点击标题栏 **×** 只会隐藏面板。最小化也不会停止任务。需要再次打开时，点击系统托盘的 Lynx Notify 图标，或右键图标选择 **打开 Lynx Notify**。

如果希望停止整个程序，请右键托盘图标选择 **退出**。退出后，直到下一次启动，程序都不会发布提醒。详见 [后台运行与常见问题](Background-and-FAQ)。

## 需要从源码构建时

请按仓库 [README 的环境要求和构建步骤](https://github.com/Evanpatchouli/lynx-notify-desktop/blob/17bfe7cd664a70af96d4b915a64ccec00c87cd74/README.md) 准备 Windows LynxSDK、Visual Studio C++ 工作负载、CMake 和 Node.js。运行包用户可以跳过这一部分。

[下一章：创建与管理任务 →](Tasks)
