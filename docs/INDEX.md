# MacButler 文档索引 / Documentation Index

本目录集中存放 MacButler 的操作手册、界面素材与对外版本更新说明；仓库根目录保留五语言 README、CHANGELOG 与许可文件。

> 当前版本：**2.3.483 / build 631**（2027-01-01）。

## 目录结构

| 目录 / 文件 | 内容 |
|---|---|
| [`releases/`](releases/) | 对外版本更新说明：[2.3.483（当前）](releases/更新说明-2.3.483.md) · [2.3.475](releases/更新说明-2.3.475.md) · [2.3.466](releases/更新说明-2.3.466.md) · [2.3.464](releases/更新说明-2.3.464.md) · [2.3.463](releases/更新说明-2.3.463.md) · [2.3.462](releases/更新说明-2.3.462.md) · [2.3.458](releases/更新说明-2.3.458.md) |
| [`manuals/`](manuals/) | 操作说明书：[简体中文](manuals/操作说明书.md) · [English](manuals/操作说明书.en.md) |
| [`images/`](images/) | 界面素材：README 预览与功能详解使用的真机截图与 3 段循环动图（`overview.gif` / `performance.gif` / `lighting.gif`） |

## 当前版本摘要 · 2.3.483

- 驱动更新新增 XeGfx Intel 核显驱动分支，支持自动识别、检查更新、安装、卸载与回滚，并优化页面加载与传感器状态读取速度。
- 传感器驱动更名为 MacButlerEC，支持旧版驱动用户一键迁移，并在安装或更新时清理旧版配置与历史备份残留。
- 菜单栏数值在灵动岛左侧显示、最多显示 12 项，新用户默认外星人呼吸灯图标样式；控制面板保留上次调试子页面并移除已退役开关项。
- 界面支持 18 种语言；首次安装引导、低分辨率窗口适配与 47 个机型档案同步完善。

## 相关入口

- [简体中文 README](../README.md) · [English README](../README.en.md) · [繁體中文 README](../README.zh-TW.md) · [日本語 README](../README.ja.md) · [한국어 README](../README.ko.md)
- [更新日志 CHANGELOG](../CHANGELOG.md) — 对外版本改动摘要
- [GitHub Releases](https://github.com/yimaochem/MacButler/releases) — 最新安装包与 `SHA256.txt`；历史版本说明可在 Releases 页面查看
- [LICENSE](../LICENSE) · [中文许可说明](../LICENSE.zh-CN.md)
