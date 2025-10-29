# Optima CLI 套件文档

> **📚 文档中心** - Optima CLI 套件的统一文档仓库

## 文档列表

### 核心文档

- **[ARCHITECTURE.md](./ARCHITECTURE.md)** - 整体架构设计文档
  - 四个 CLI 的定位和功能
  - 技术栈和依赖关系
  - 数据源和认证方式
  - 开发流程和发布规范

### 项目文档

每个 CLI 项目的独立文档请访问各自的 GitHub 仓库：

1. **optima-cli-core** - 共享核心库
   - [GitHub](https://github.com/Optima-Chat/optima-cli-core)
   - [NPM](https://www.npmjs.com/package/@optima-chat/cli-core)

2. **optima-merchant-cli** - 商户 BI 工具 ⭐
   - [GitHub](https://github.com/Optima-Chat/optima-merchant-cli)
   - [NPM](https://www.npmjs.com/package/@optima-chat/merchant-cli)

3. **optima-platform-cli** - 平台运营 BI 工具
   - [GitHub](https://github.com/Optima-Chat/optima-platform-cli)
   - [NPM](https://www.npmjs.com/package/@optima-chat/platform-cli)

4. **optima-ops-cli** - 系统运维工具
   - [GitHub](https://github.com/Optima-Chat/optima-ops-cli)
   - [NPM](https://www.npmjs.com/package/@optima-chat/ops-cli)

## 快速链接

### 用户文档
- [安装指南](./guides/installation.md)
- [认证配置](./guides/authentication.md)
- [使用示例](./guides/examples.md)

### 开发者文档
- [开发环境搭建](./dev/setup.md)
- [贡献指南](./dev/contributing.md)
- [发布流程](./dev/release.md)

### API 参考
- [cli-core API](./api/cli-core.md)
- [Commerce Backend API](./api/commerce-backend.md)
- [Analytics API](./api/analytics.md)

## 项目结构

```
optima-cli-docs/
├── ARCHITECTURE.md           # 整体架构文档
├── README.md                 # 本文件
├── guides/                   # 用户指南
│   ├── installation.md
│   ├── authentication.md
│   └── examples.md
├── dev/                      # 开发者文档
│   ├── setup.md
│   ├── contributing.md
│   └── release.md
├── api/                      # API 参考
│   ├── cli-core.md
│   ├── commerce-backend.md
│   └── analytics.md
└── assets/                   # 图片资源
    └── diagrams/
```

## 联系方式

- **GitHub Organization**: https://github.com/Optima-Chat
- **Issues**: 各项目的 Issues 页面
- **Discussions**: GitHub Discussions

---

**最后更新**: 2025-10-29
