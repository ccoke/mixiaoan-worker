# MiXiaoAn · Android Workstation

[简体中文](README.md) | [English](README.en.md) | [繁體中文](README.zh-TW.md)

**Official website: <https://mixiaoan.itcp.site>**

MiXiaoAn is a self-hosted Android workstation. Manage local or remote Android instances from one place, then automate repetitive phone workflows with visual image recognition / OCR pipelines and scheduled jobs.

It uses a **single-service architecture**: the web UI, backend, and OCR engine run in one process / one container, with local SQLite storage and no MariaDB dependency. Available for Docker, Windows x64, macOS (Apple Silicon / Intel), Linux (deb / rpm / tar.gz), and fnOS (x86 / arm).

## Features

- **Android instance management**: create, start, stop, restart, and group local Redroid instances, or connect existing Android devices over ADB.
- **Live screen and control**: view and operate devices in real time from desktop or mobile browsers.
- **Visual workflow builder**: combine image recognition, OCR, conditions, and actions into reusable automation flows with import/export.
- **Task queue and scheduling**: run manual and scheduled jobs in one queue with step-by-step records and logs.
- **Self-hosted data**: SQLite databases, assets, flows, and logs stay on your own hardware. The license service only handles installation ID and entitlement status.

## Download

- **GitHub Releases**: <https://github.com/ccoke/mixiaoan-worker/releases>
- **Mainland China mirror**: see the download page on <https://mixiaoan.itcp.site>.

| Platform | Architecture | Packages |
| --- | --- | --- |
| Windows | x64 | `mixiaoan-<ver>-win-x64.msi` (standard MSI with Windows service), `mixiaoan-<ver>-win-x64.zip` (portable) |
| macOS | Apple Silicon / Intel | `mixiaoan-<ver>-macos-arm64.dmg`, `mixiaoan-<ver>-macos-x64.dmg` |
| Linux | x86_64 | deb, rpm, `mixiaoan-<ver>-linux-amd64.tar.gz` |
| Linux | arm64 | deb, rpm, `mixiaoan-<ver>-linux-arm64.tar.gz` |
| fnOS | x86 / arm | `mixiaoan-<ver>-x86.fpk`, `mixiaoan-<ver>-arm.fpk` (developer-signed) |

> Windows and macOS packages are not code-signed, so the OS will warn about an unidentified developer on first launch; follow the installation guide on the official website. Every artifact ships with `.sha256` and `.metadata.json` verification files.

## Docker deployment

Public deployment files live in [`deploy/`](deploy/README.md):

```bash
mkdir -p mixiaoan && cd mixiaoan
curl -fsSLO https://raw.githubusercontent.com/ccoke/mixiaoan-worker/main/deploy/compose.yaml
curl -fsSLO https://raw.githubusercontent.com/ccoke/mixiaoan-worker/main/deploy/config.example.env
cp config.example.env .env
docker compose --env-file .env -f compose.yaml up -d
```

Open <http://127.0.0.1:18080>. Multi-architecture images support `linux/amd64` and `linux/arm64`:

- Docker Hub: `ccoke/mixiaoan:<version>`, `ccoke/mixiaoan:latest`
- Tencent Cloud TCR: `ccr.ccs.tencentyun.com/ccoke/mixiaoan:<version>`, `ccr.ccs.tencentyun.com/ccoke/mixiaoan:latest`

## About this repository

This public repository contains the multilingual product README, open single-service Docker Compose files, and release downloads hosted in GitHub Releases. Workstation source code and build pipelines are maintained in a private repository.

## Links

- Official website: <https://mixiaoan.itcp.site>
- Releases: <https://github.com/ccoke/mixiaoan-worker/releases>
- Docker deployment: [deploy/README.md](deploy/README.md)

---

Copyright © MiXiaoAn. All rights reserved.
