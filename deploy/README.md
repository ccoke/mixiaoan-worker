# 米小安 · 单服务 Docker Compose 部署

本目录提供米小安工作站的公开部署编排文件。工作站以**单个容器**同时包含前端、后端与 OCR，数据保存为容器内 SQLite（`/data/mixiaoan.db`），**不需要 MariaDB**。支持 `linux/amd64` 与 `linux/arm64`。

官网：<https://mixiaoan.itcp.site>

## 快速开始

```bash
mkdir -p mixiaoan && cd mixiaoan
curl -fsSLO https://raw.githubusercontent.com/ccoke/mixiaoan-worker/main/deploy/compose.yaml
curl -fsSLO https://raw.githubusercontent.com/ccoke/mixiaoan-worker/main/deploy/config.example.env
cp config.example.env .env
docker compose --env-file .env -f compose.yaml up -d
docker compose --env-file .env -f compose.yaml ps
```

默认监听 `127.0.0.1:18080`，浏览器打开 <http://127.0.0.1:18080> 完成首次管理员初始化。容器健康检查地址为 `/healthz`。

## 配置说明

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `MIXIAOAN_IMAGE` | `ccoke/mixiaoan:latest` | 工作站镜像（版本号已固化在镜像内）；国内可使用 `ccr.ccs.tencentyun.com/ccoke/mixiaoan:latest` |
| `MIXIAOAN_DATA_DIR` | `./data` | 宿主机数据目录，挂载为容器 `/data`，保存 SQLite、素材、流程、日志与授权凭据 |
| `MIXIAOAN_HTTP_BIND` / `MIXIAOAN_HTTP_PORT` | `127.0.0.1` / `18080` | 宿主机监听地址与端口 |
| `MIXIAOAN_AUTH_ENABLED` | `true` | 工作站登录认证，公网访问时请保持开启 |
| `MIXIAOAN_SESSION_SECRET` | 自动生成 | 会话签名密钥；建议设置并妥善保存 |
| `MIXIAOAN_COOKIE_SECURE` | `false` | 通过 HTTPS 访问时设为 `true` |
| `MIXIAOAN_TLS_CERT_FILE` / `MIXIAOAN_TLS_KEY_FILE` | 空 | 容器内证书与私钥路径（证书目录挂载到 `/tls:ro`） |
| `MIXIAOAN_WORKER_INSTANCE_PROVIDER` | `remote` | `remote` 连接外部安卓设备；`redroid` 管理本机 Redroid 容器 |

## 数据与升级

- 所有持久数据位于 `MIXIAOAN_DATA_DIR`（容器 `/data`），备份前请先停止容器再复制整个目录。
- 升级：执行 `docker compose pull && docker compose --env-file .env -f compose.yaml up -d`；固定版本时把 `MIXIAOAN_IMAGE` 改为对应版本标签。
- 工作站按单服务 SQLite 架构全新安装设计，不提供旧版 MariaDB 数据的迁移路径。

## 连接外部安卓设备（remote）

默认的 `remote` 模式下，工作站通过 ADB 连接局域网或 USB 转发出来的安卓设备。请确保宿主机 ADB 端口可被容器访问；容器内已自带 `adb`。适合搭配局域网内的独立安卓设备或 Redroid 容器。

## 管理本机 Redroid（可选）

`compose.redroid.yaml` 是进阶部署示例，会以 host 网络运行并使用 `/var/run/docker.sock` 创建和管理特权 Redroid 容器，`docker` 组权限等价于宿主机 root，请仅在可信环境使用。本机 Redroid 实例默认使用开源项目 [MiXiaoAn Android](https://github.com/ccoke/mixiaoandroid) 构建的 `ccoke/mixiaoandroid:latest` 镜像：

```bash
export MIXIAOAN_REDROID_INSTANCE_ROOT=/srv/mixiaoan/instances
docker compose --env-file .env -f compose.yaml -f compose.redroid.yaml up -d
```

## 安全建议

- 不要将 `MIXIAOAN_HTTP_BIND` 直接暴露到公网；请放在反向代理（Nginx/Caddy）之后并启用 HTTPS。
- 公网部署时设置 `MIXIAOAN_COOKIE_SECURE=true`、固定 `MIXIAOAN_SESSION_SECRET`，并限制 `/data` 目录权限。
- 本仓库只包含产品介绍和部署编排；工作站源码与发布签名密钥不在此公开仓库中。
