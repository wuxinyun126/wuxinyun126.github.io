---
title: Quartz 部署原理
tags:
  - 技术
  - Quartz
---

# Quartz 部署原理

## 整体链路

```mermaid
flowchart LR
    A[Obsidian 仓库<br/>content/] --> B[git push]
    B --> C[GitHub Actions]
    C --> D[Quartz 构建]
    D --> E[public/ 静态文件]
    E --> F[GitHub Pages]
    F --> G[公开访问]
```

## 为什么用 Quartz GitHub Action

Quartz v5 提供了两条部署路线：

1. **完整克隆 Quartz 源码**：仓库里包含 Quartz 全部代码，笔记放在 `content/` 下。优点是可以自定义组件，缺点是仓库体积大，Quartz 升级需要自己处理。

2. **仅笔记仓库 + 官方 Action**（本项目采用）：仓库里只有笔记、`quartz.config.yaml` 和 `quartz.lock.json`。每次推送时，Action 会拉取指定版本的 Quartz、构建并发布。仓库保持轻量，且能自动跟进 Quartz 新版本。

> [!note] 本项目采用的方式
> 工作流使用 `quartz-community/action@v1`，并通过 `directory: .` 指向仓库根目录 —— 因为本仓库根目录同时也是 Obsidian vault 根目录，`.obsidian` 等目录已由 `ignorePatterns` 排除。

## 工作流做了什么

```yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0   # 完整历史，用于计算笔记创建/修改时间

- uses: quartz-community/action@v1
  with:
    directory: .
```

构建产物通过 `actions/upload-pages-artifact` 上传，再由 `actions/deploy-pages` 发布。

## 关于 baseUrl

`baseUrl` 必须与实际访问地址一致，否则 RSS、站点地图和站内链接会失效。本项目设置为 `wuxinyun126.github.io`。

## 相关

- [[使用说明]]
- [[示例笔记]]

#技术 #Quartz
