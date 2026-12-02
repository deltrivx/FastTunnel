# FastTunnel (VPS)

[FastTunnel](https://github.com/FastTunnel/FastTunnel) v3 服务端镜像构建与 VPS 部署配置。

- **镜像**：`ghcr.io/deltrivx/fasttunnel`，GitHub Actions 用官方 Dockerfile 构建
- **上游版本**：v3.10.3
- **部署**：见 [`deploy/`](deploy/README.md)，宝塔反代 + 自动 SSL

## 目录

```
.github/workflows/docker.yml   GHCR 构建工作流
Dockerfile                     官方 Dockerfile（未修改）
deploy/
  docker-compose.yml           VPS compose（host 网络，对齐现有容器规范）
  config/appsettings.json      服务端配置模板
  README.md                    部署说明
```
