# FastTunnel Docker Images

[FastTunnel](https://github.com/FastTunnel/FastTunnel) 的 Docker 镜像构建仓库。**只做一件事：跟随上游发版，自动重建服务端和客户端镜像。**

## 镜像

| 镜像 | 说明 |
|---|---|
| `ghcr.io/deltrivx/fasttunnel` | 服务端，用官方 `Dockerfile` 构建（`target: final`） |
| `ghcr.io/deltrivx/fasttunnel-client` | 客户端，打包上游 Release 里的 `ftc` NativeAOT 二进制 |

当前版本：**v3.10.15**

## 自动更新

`auto-update.yml` 每天 03:17 UTC 检查上游 release：

1. 比较上游最新 tag 与本仓库最高 `v*` tag
2. 上游更新 → 只拉取构建所需的源码子集 → 提交到 `main`
3. 打 `v*` tag → 触发 `docker.yml` 和 `docker-client.yml` 重建两个镜像
4. 镜像 tag：`latest` / `3.10.15` / `3.10` / `main` / `sha-<commit>`

手动触发：Actions → **Auto Update (Upstream Sync)** → Run workflow（可勾选 force）。

## 仓库内容

只保留 Docker 构建必需的部分：

```
Dockerfile              官方 Dockerfile（未修改）
Dockerfile.client       客户端镜像
start.sh                官方启动脚本
Directory.Build.props
dashboard/              管理台前端源码（服务端镜像构建时现场编译）
FastTunnel.Server/      ┐
FastTunnel.Core/        │ 服务端镜像依赖的 .NET 项目
FastTunnel.Api/         │
FastTunnel.Hosting/     ┘
.github/workflows/      三个 workflow：auto-update / docker / docker-client
deploy/                 VPS 部署配置
```

上游的 Windows 客户端、桌面端、测试、Control 控制面、bench、docs、images、k8s 等均不同步。

## 部署

服务端（VPS，宝塔托管）：

```bash
cd /www/dk_project/dk_app/fasttunnel
docker compose pull && docker compose up -d
```

客户端（Unraid）用 `ghcr.io/deltrivx/fasttunnel-client:latest`，挂载 `ftc.ini` 即可。

升级到新版后手动执行上面的 `pull && up -d`，**不会**自动重启容器。
