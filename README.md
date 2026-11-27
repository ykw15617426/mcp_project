# MCP Context Forge 学习仓库

本仓库用于学习和研究 IBM 开源项目 [mcp-context-forge](https://github.com/IBM/mcp-context-forge)。

## 项目引入方式

上游项目以 **Git Submodule** 方式固定在：

`vendor/mcp-context-forge`

这样可以保留 IBM 上游完整 Git 历史，并独立跟踪上游更新；不会把数千个文件和大型依赖仓库直接复制进本仓库。

### 克隆（包含子模块）

```bash
git clone --recurse-submodules https://github.com/ykw15617426/mcp_project.git
```

如果已经克隆了本仓库，再执行：

```bash
git submodule update --init --recursive
```

### 查看上游更新

```bash
cd vendor/mcp-context-forge
git fetch origin
git log --oneline -10
```

本仓库记录的是一个明确的上游提交版本。研究时建议先阅读上游 README、架构文档、部署文档，再运行 Docker Compose 环境。

## 上游项目

- Repository: https://github.com/IBM/mcp-context-forge
- License: Apache-2.0（以该上游版本中的 LICENSE 文件为准）
- 定位：MCP / A2A / REST / gRPC 的注册、代理与治理网关，提供统一发现、认证授权、路由和可观测能力。

## 说明

本仓库仅用于个人学习与实验。ContextForge 是独立网关项目，不等同于 Agent 框架；接入现有 Agent 前，应先单独部署并验证认证、工具注册、调用链路和权限边界。
