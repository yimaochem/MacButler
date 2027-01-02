# MacButler 文档索引 / Documentation Index

本目录集中存放 MacButler 的操作手册、界面素材与对外版本更新说明；仓库根目录保留五语言 README、CHANGELOG 与许可文件。

> 当前版本：**2.3.486 / build 634**（2027-01-02）。

## 目录结构

| 目录 / 文件 | 内容 |
|---|---|
| [`releases/`](releases/) | 对外版本更新说明：[2.3.486（当前）](releases/更新说明-2.3.486.md) · [2.3.483](releases/更新说明-2.3.483.md) · [2.3.475](releases/更新说明-2.3.475.md) · [2.3.466](releases/更新说明-2.3.466.md) · [2.3.464](releases/更新说明-2.3.464.md) · [2.3.463](releases/更新说明-2.3.463.md) · [2.3.462](releases/更新说明-2.3.462.md) · [2.3.458](releases/更新说明-2.3.458.md) |
| [`manuals/`](manuals/) | 操作说明书：[简体中文](manuals/操作说明书.md) · [English](manuals/操作说明书.en.md) |
| [`images/`](images/) | 界面素材：README 预览与功能详解使用的真机截图与 3 段循环动图（`overview.gif` / `performance.gif` / `lighting.gif`） |

## 当前版本摘要 · 2.3.486

- 高级功能新增隔空投送（AWDL）一键安装与还原，适用于 Intel BE200 / BE201 网卡 + OpenCore、macOS 15.4 及以上且 26 以下系统。
- 菜单栏数值宽度保持稳定，控制面板可勾选全部指标，状态栏最多显示 12 项、展开弹窗展示全部已选；控制面板默认回到工具目录首页。
- 驱动更新页改为懒加载与缓存预热，XeGfx 能力计数修复为 36/36；新增华硕 Aura 主板灯控与联想拯救者 Y7000 2019 机型档案（共 48 个）。
- 数据采集整理 167 项 SMC 已知键并做量程校验，风扇虚拟通道仅保留真实在位通道，统一 GPU 风扇遥测来源，电池读取改为后台异步刷新。

## 相关入口

- [简体中文 README](../README.md) · [English README](../README.en.md) · [繁體中文 README](../README.zh-TW.md) · [日本語 README](../README.ja.md) · [한국어 README](../README.ko.md)
- [更新日志 CHANGELOG](../CHANGELOG.md) — 对外版本改动摘要
- [GitHub Releases](https://github.com/yimaochem/MacButler/releases) — 最新安装包与 `SHA256.txt`；历史版本说明可在 Releases 页面查看
- [LICENSE](../LICENSE) · [中文许可说明](../LICENSE.zh-CN.md)
