# uncloud-compose
文档使用 AI 编写 (Gemini 模型)

该仓库包含一组使用 Docker Compose 格式定义的服务，这些服务旨在通过 [uncloud](https://uncloud.run/) 工具进行部署和管理。`uncloud` 是一个轻量级的集群和容器编排工具，它直接使用标准的 Docker Compose 文件来简化跨 Docker 主机部署和管理容器化应用程序的过程。

## 包含的服务

本项目包含以下服务：

*   **Caddy:** 一个功能强大、企业就绪的开源 Web 服务器，支持自动 HTTPS。在此项目中，Caddy 作为全局 Ingress (入口)，负责处理所有服务的流量，并支持 IP SSL。所有的 Caddy 规则配置都定义在 `excalidraw` 服务的配置中。
    *   请参考 `caddy/compose.yaml` 获取其 Docker Compose 配置。
    *   请查看 `caddy/README.runme` 获取本地测试和设置说明。

*   **Excalidraw:** 一个用于绘制手绘风格图表的虚拟白板。
    *   请参考 `excalidraw/compose.yaml` 获取其 Docker Compose 配置。
    *   请查看 `excalidraw/README.runme` 获取本地测试和设置说明。

## 使用 uncloud 进行部署

本项目中的每个服务都使用标准的 `compose.yaml` 文件进行定义，这些文件直接被 `uncloud` 用于在集群中部署、编排和管理容器化应用。这意味着你可以利用 `uncloud` 的服务发现、负载均衡和自动 HTTPS 等功能，而无需学习新的部署语言。

## 使用 runme 进行本地开发和测试

为了进行本地开发、测试和运行服务，我们使用了 [runme](https://runme.dev/)。每个服务目录都包含一个 `README.runme` 文件，其中提供了使用 `runme` 在本地运行特定服务的具体命令和说明。

要开始本地开发：
1.  导航到您希望运行的服务目录（例如，`cd caddy`）。
2.  按照该目录中 `README.runme` 文件中的说明进行操作。
