# 米小安 · 安卓工作站

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md)

**官网：<https://mixiaoan.itcp.site>**

米小安是一款可自托管的安卓工作站：在一个页面里管理本机或远程的安卓实例，用可视化的图像识别 / OCR 流程编排和定时任务，把重复的手机操作自动化。

工作站为**单服务架构**：前端、后端与 OCR 全部运行在一个进程 / 一个容器中，数据使用 SQLite 本地保存，不依赖 MariaDB。支持 Docker、Windows x64、macOS（Apple Silicon / Intel）、Linux（deb / rpm / tar.gz）以及飞牛 fnOS（x86 / arm）。

## 界面截图

| 设备管理 | 实时画面 |
| :---: | :---: |
| ![设备管理](assets/screenshots/instances.jpg) | ![实时画面](assets/screenshots/live-view.gif) |
| **流程编排** | **任务队列与记录** |
| ![流程编排](assets/screenshots/workflow.jpg) | ![任务队列与记录](assets/screenshots/task-queue.jpg) |

## 功能特性

- **安卓实例管理**：创建、启动、停止、重启和分组管理本机 Redroid 实例，或通过 ADB 连接已有安卓设备。
- **实时画面与控制**：桌面端和移动端浏览器均可查看实时画面并手动操作。
- **可视化流程编排**：组合图像识别、OCR、条件判断和操作步骤，搭建可复用的自动化流程，支持导入导出。
- **任务队列与定时调度**：普通任务与定时任务统一排队，随时查看每一步执行记录与日志。
- **本地数据自托管**：SQLite、素材、流程和日志均保存在你的设备上；授权服务只处理安装标识与授权状态。

## 开源安卓镜像

工作站的安卓实例运行开源的 **米小安安卓镜像（MiXiaoAn Android）**，基于 Redroid Android 14 构建，内置 Houdini 与米小安桌面，采用 MIT 许可证，可独立使用，不包含工作站授权校验。

- 源码仓库：<https://github.com/ccoke/mixiaoandroid>
- Docker Hub：`ccoke/mixiaoandroid:latest`（另有 `ccoke/mixiaoandroid:14` 等标签）

## 下载安装

- **GitHub Releases**：<https://github.com/ccoke/mixiaoan-worker/releases>
- **国内下载**：请访问官网 <https://mixiaoan.itcp.site> 的下载页面获取最新版本。

| 平台 | 架构 | 安装包 |
| --- | --- | --- |
| Windows | x64 | `mixiaoan-<ver>-win-x64.msi`（标准 MSI，注册系统服务）、`mixiaoan-<ver>-win-x64.zip`（便携版） |
| macOS | Apple Silicon / Intel | `mixiaoan-<ver>-macos-arm64.dmg`、`mixiaoan-<ver>-macos-x64.dmg` |
| Linux | x86_64 | deb、rpm、`mixiaoan-<ver>-linux-amd64.tar.gz` |
| Linux | arm64 | deb、rpm、`mixiaoan-<ver>-linux-arm64.tar.gz` |
| 飞牛 fnOS | x86 / arm | `mixiaoan-<ver>-x86.fpk`、`mixiaoan-<ver>-arm.fpk`（开发者签名） |

> Windows 与 macOS 安装包未做代码签名，首次打开时系统会提示未知开发者，请按官网安装说明放行。每个制品均附带 `.sha256` 与 `.metadata.json` 校验文件。

## Docker 部署

公开部署文件位于 [`deploy/`](deploy/README.md)：

```bash
mkdir -p mixiaoan && cd mixiaoan
curl -fsSLO https://raw.githubusercontent.com/ccoke/mixiaoan-worker/main/deploy/compose.yaml
curl -fsSLO https://raw.githubusercontent.com/ccoke/mixiaoan-worker/main/deploy/config.example.env
cp config.example.env .env
docker compose --env-file .env -f compose.yaml up -d
```

默认访问 <http://127.0.0.1:18080>。镜像同时支持 `linux/amd64` 与 `linux/arm64`：

- Docker Hub：`ccoke/mixiaoan:<version>`、`ccoke/mixiaoan:latest`
- 腾讯云 TCR：`ccr.ccs.tencentyun.com/ccoke/mixiaoan:<version>`、`ccr.ccs.tencentyun.com/ccoke/mixiaoan:latest`

## 仓库说明

本仓库为公开的产品介绍与部署仓库，包含多语言 README、单服务 Docker Compose 文件和 GitHub Releases 安装包。工作站源代码与构建流程在私有仓库维护。

## 链接

- 官网：<https://mixiaoan.itcp.site>
- 发布下载：<https://github.com/ccoke/mixiaoan-worker/releases>
- 安卓镜像源码：<https://github.com/ccoke/mixiaoandroid>
- Docker 部署：[deploy/README.md](deploy/README.md)

---

Copyright © MiXiaoAn. All rights reserved.
