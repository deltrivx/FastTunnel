# FastTunnel (VPS)

[FastTunnel](https://github.com/FastTunnel/FastTunnel) v3 镜像构建与部署配置。

## 镜像

| 镜像 | 说明 |
|---|---|
| `ghcr.io/deltrivx/fasttunnel` | 服务端，官方 Dockerfile 构建（target: final） |
| `ghcr.io/deltrivx/fasttunnel-client` | 客户端，打包官方 ftc-linux-x64 二进制 |

## 自动更新

`auto-update.yml` 每天 03:17 UTC 检查上游 release：

1. 比上游最新版本与本地最新 `v*` tag
2. 上游更新则同步源码（保留本项目自己的 workflow 与 deploy 文件）
3. 打新 tag，触发 `docker.yml` 与 `docker-client.yml` 同时重建镜像

手动触发：Actions → **Auto Update (Upstream Sync)** → Run workflow（可勾选 force）。

## 目录

```
.github/workflows/
  docker.yml           服务端镜像（GHCR）
  docker-client.yml    客户端镜像（GHCR）
  auto-update.yml      上游自动同步 + 打 tag
Dockerfile             官方 Dockerfile（未修改）
Dockerfile.client      客户端镜像
deploy/                VPS 部署配置
```
