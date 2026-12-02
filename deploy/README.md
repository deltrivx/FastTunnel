# FastTunnel v3 — VPS 部署（宝塔全托管）

FastTunnel v3 服务端镜像（GHCR）+ 宝塔反代 / 自动 SSL 部署。

## 架构

```
外网访客 ──HTTPS:443──▶ 宝塔 nginx（TLS 终止 + 证书续期）
                          │
                          ├──/ui/──────▶ 127.0.0.1:1270  管理台
                          │
                          └──隧道 HTTP──▶ 127.0.0.1:8080
                                            ▲
                              FastTunnel 进程按首字节分流
                                            │
                          公网 :1270 ◀──────┘ 控制面（客户端连入）
```

> FastTunnel 的 Web 管理台**不开独立端口**：它与隧道同端口 `1270`，
> 路径 `/ui/`，靠连接首字节分流（TLS 0x16 走加密链路，其余走 HTTP 管道）。
> `8080` 是监听地址，HTTP 隧道回源也走它。

## 端口

| 端口 | 监听 | UFW | 用途 |
|---|---|---|---|
| `1270` | `0.0.0.0` | 放行 | 隧道控制面 + 管理台 `/ui/` |
| `8080` | `127.0.0.1` | 不放行 | HTTP 隧道回源，仅本机 nginx 可达 |

## 部署

```bash
mkdir -p /www/dk_project/dk_app/fasttunnel/config
cd /www/dk_project/dk_app/fasttunnel
# 放入 docker-compose.yml 与 config/appsettings.json
docker compose up -d
docker logs -f FastTunnel
```

首次启动日志里会有自签证书的 **SHA-256 指纹**，客户端要用：

```
正在使用自动生成的自签证书，SHA256 指纹: XXXX
```

## 宝塔接入

1. **DNS**：`fasttunnel.deltrivx.com` → A `155.94.171.175`（灰云）
2. **宝塔 → 网站 → 添加站点**，域名 `fasttunnel.deltrivx.com`，类型选反向代理
3. **反向代理目标** `http://127.0.0.1:1270`，发送域名 `$host`
4. **SSL** → Let's Encrypt / 宝塔 DNS 验证，开启强制 HTTPS、自动续期

`/ui/` 与隧道共用 1270，反代到 1270 即可同时支持管理台与 HTTP 隧道。

## 配置

`config/appsettings.json` 中的占位符需替换：

| 占位符 | 生成方式 |
|---|---|
| `__FT_CLIENT_TOKEN__` | `openssl rand -hex 24` |
| `__FT_JWT_KEY__` | `openssl rand -base64 48`（≥32 字节） |
| `__FT_ADMIN_PASSWORD__` | 自定义 |

## 关键配置说明

| 配置 | 值 | 原因 |
|---|---|---|
| `EnableForward` | `false` | 只开 HTTP 隧道，不开裸 TCP/UDP |
| `TrustedProxyIps` | `127.0.0.1` | 只信任本机宝塔 nginx 传来的 XFF |
| `AllowedHosts` | `.deltrivx.com` | 限制客户端只能映射自己的域名 |
| `Ops.PublicEndpoints` | `false` | `/healthz` `/metrics` 需 JWT，不裸奔 |
| `Tls.AutoGenerate` | `true` | 自签证书，SHA-256 指纹配给客户端 |

## 镜像

`ghcr.io/deltrivx/fasttunnel`，由本仓库 GitHub Actions 用**官方 Dockerfile** 构建。
