# 米小安 · 安卓工作站

[简体中文](README.md) | [English](README.en.md) | [繁體中文](README.zh-TW.md)

**官網：<https://mixiaoan.itcp.site>**

米小安是一款可自託管的安卓工作站：在同一個頁面管理本機或遠端的安卓實例，透過視覺化的圖像辨識 / OCR 流程編排與排程任務，把重複的手機操作自動化。

工作站採用**單服務架構**：前端、後端與 OCR 全部執行在同一個程序 / 同一個容器中，資料以 SQLite 儲存在本機，不依賴 MariaDB。支援 Docker、Windows x64、macOS（Apple Silicon / Intel）、Linux（deb / rpm / tar.gz）與飛牛 fnOS（x86 / arm）。

## 功能特色

- **安卓實例管理**：建立、啟動、停止、重啟與分組管理本機 Redroid 實例，或透過 ADB 連接既有安卓裝置。
- **即時畫面與控制**：桌機與手機瀏覽器皆可查看即時畫面並手動操作。
- **視覺化流程編排**：組合圖像辨識、OCR、條件判斷與操作步驟，建立可重複使用的自動化流程，支援匯入匯出。
- **任務佇列與排程**：一般任務與排程任務統一排隊，隨時查看每一步執行紀錄與日誌。
- **本機資料自託管**：SQLite、素材、流程與日誌都保存在你的裝置上；授權服務只處理安裝識別碼與授權狀態。

## 下載安裝

- **GitHub Releases**：<https://github.com/ccoke/mixiaoan-worker/releases>
- **中國大陸下載**：請至官網 <https://mixiaoan.itcp.site> 的下載頁面取得最新版本。

| 平台 | 架構 | 安裝包 |
| --- | --- | --- |
| Windows | x64 | `mixiaoan-<ver>-win-x64.msi`（標準 MSI，註冊系統服務）、`mixiaoan-<ver>-win-x64.zip`（可攜版） |
| macOS | Apple Silicon / Intel | `mixiaoan-<ver>-macos-arm64.dmg`、`mixiaoan-<ver>-macos-x64.dmg` |
| Linux | x86_64 | deb、rpm、`mixiaoan-<ver>-linux-amd64.tar.gz` |
| Linux | arm64 | deb、rpm、`mixiaoan-<ver>-linux-arm64.tar.gz` |
| 飛牛 fnOS | x86 / arm | `mixiaoan-<ver>-x86.fpk`、`mixiaoan-<ver>-arm.fpk`（開發者簽章） |

> Windows 與 macOS 安裝包未做程式碼簽章，首次開啟時系統會提示未知開發者，請依官網安裝說明放行。每個製品皆附 `.sha256` 與 `.metadata.json` 校驗檔案。

## Docker 部署

公開部署檔案位於 [`deploy/`](deploy/README.md)：

```bash
mkdir -p mixiaoan && cd mixiaoan
curl -fsSLO https://raw.githubusercontent.com/ccoke/mixiaoan-worker/main/deploy/compose.yaml
curl -fsSLO https://raw.githubusercontent.com/ccoke/mixiaoan-worker/main/deploy/config.example.env
cp config.example.env .env
docker compose --env-file .env -f compose.yaml up -d
```

預設開啟 <http://127.0.0.1:18080>。映像同時支援 `linux/amd64` 與 `linux/arm64`：

- Docker Hub：`ccoke/mixiaoan:<version>`、`ccoke/mixiaoan:latest`
- 騰訊雲 TCR：`ccr.ccs.tencentyun.com/ccoke/mixiaoan:<version>`、`ccr.ccs.tencentyun.com/ccoke/mixiaoan:latest`

## 倉庫說明

本倉庫為公開的產品介紹與部署倉庫，包含多語言 README、單服務 Docker Compose 檔案與 GitHub Releases 安裝包。工作站原始碼與建置流程於私有倉庫維護。

## 連結

- 官網：<https://mixiaoan.itcp.site>
- 版本下載：<https://github.com/ccoke/mixiaoan-worker/releases>
- Docker 部署：[deploy/README.md](deploy/README.md)

---

Copyright © MiXiaoAn. All rights reserved.
