# SeekDB 技术文档

## 📚 文档概述

本目录包含 SeekDB 的完整技术文档，深入解析项目架构、核心模块、运行原理和最佳实践。

## 📖 文档列表

| **序号** | **文档名称** | **简介** | **关键内容** |
|---------|------------|---------|------------|
| **00** | [📘 总览汇总](00_总览汇总.md) | 技术栈全景、学习路径、代码导航 | 技术栈全景图、性能指标、FAQ、生态集成 |
| **01** | [🏛️ 架构总览](01_架构总览.md) | 系统整体架构和设计理念 | 层次架构、LSM-Tree、AI Native 架构、运行模式 |
| **02** | [⚙️ 核心模块详解](02_核心模块详解.md) | 各核心模块的实现细节 | Observer、SQL 引擎、存储引擎、索引管理、日志服务 |
| **03** | [🔐 事务与 MVCC](03_事务与MVCC.md) | 事务系统和并发控制机制 | ACID、快照隔离、GTS、两阶段提交、锁机制 |
| **04** | [📝 Redo 与崩溃恢复](04_Redo与崩溃恢复.md) | 日志持久化和恢复流程 | WAL、Checkpoint、日志回放、恢复流程 |
| **05** | [🌐 网络模型与 AI Native](05_网络模型与AI Native.md) | 网络架构和 AI 特性 | MySQL 协议、Python 嵌入式、AI Functions、向量/全文索引 |
| **06** | [🎯 使用场景与案例](06_使用场景与案例.md) | 实战应用场景和代码示例 | RAG 应用、语义搜索、AI Agent、AI 辅助编程、边缘 AI |

---

## 🚀 快速开始

### 新手推荐阅读顺序

```
1️⃣ 00_总览汇总.md      (20分钟) - 了解整体技术栈
2️⃣ 01_架构总览.md      (30分钟) - 理解系统架构
3️⃣ 06_使用场景与案例.md (45分钟) - 学习实战应用
4️⃣ 05_网络模型与AI Native.md (50分钟) - 掌握 AI 特性
```

### 进阶开发者阅读顺序

```
1️⃣ 03_事务与MVCC.md    (40分钟) - 理解事务机制
2️⃣ 04_Redo与崩溃恢复.md (35分钟) - 掌握持久化原理
3️⃣ 02_核心模块详解.md  (45分钟) - 深入模块实现
4️⃣ 源码阅读             (持续)  - 结合文档阅读源码
```

---

## 🎨 文档特色

### ✅ 完整性
- **7 篇文档**，覆盖架构、模块、事务、日志、网络、AI、应用等全方位内容
- **总计约 4 小时阅读量**，适合系统学习

### ✅ 图表丰富
- **40+ Mermaid 图表**：架构图、流程图、时序图、状态机
- **字体加粗、背景淡色**：清晰易读，不遮挡文字

### ✅ 深度结合源码
- **代码位置标注**：每个模块都标注了源码目录
- **关键类和函数**：列举核心类和接口
- **代码示例**：提供 Python/SQL 实战代码

### ✅ 实用性强
- **性能数据**：真实性能指标和对比
- **最佳实践**：索引设计、资源配置建议
- **常见问题**：FAQ 解答

---

## 📊 文档统计

| **指标** | **数据** |
|---------|---------|
| 文档数量 | 7 篇 |
| 总字数 | ~50,000 字 |
| 图表数量 | 40+ 个 |
| 代码示例 | 30+ 个 |
| 性能数据 | 20+ 组 |
| 预计阅读时长 | 4 小时 |

---

## 🛠️ 文档技术栈

- **格式**: Markdown
- **图表**: Mermaid (支持 GitHub/GitLab 原生渲染)
- **代码高亮**: Python、SQL、C++
- **版本控制**: Git

---

## 📝 文档维护

### 版本信息
- **当前版本**: v1.0
- **最后更新**: 2025-11-24
- **维护团队**: OceanBase SeekDB Team

### 贡献指南
欢迎贡献文档！请遵循以下规范：
1. **图表样式**：使用 Mermaid，字体加粗，背景淡色
2. **代码示例**：完整可运行，附带注释
3. **术语统一**：参考现有文档的术语表达

---

## 🔗 相关资源

### 官方资源
- **项目主页**: [https://github.com/oceanbase/seekdb](https://github.com/oceanbase/seekdb)
- **官方文档**: [https://oceanbase.ai](https://oceanbase.ai)
- **Python SDK**: [https://github.com/oceanbase/pyseekdb](https://github.com/oceanbase/pyseekdb)

### 开发者指南
- **English**: [docs/developer-guide/en/README.md](../docs/developer-guide/en/README.md)
- **中文**: [docs/developer-guide/zh/README.md](../docs/developer-guide/zh/README.md)

### 社区支持
- **Discord**: [https://discord.gg/74cF8vbNEs](https://discord.gg/74cF8vbNEs)
- **中文论坛**: [https://ask.oceanbase.com/](https://ask.oceanbase.com/)
- **GitHub Issues**: [https://github.com/oceanbase/seekdb/issues](https://github.com/oceanbase/seekdb/issues)

---

## 📧 联系方式

有任何问题或建议，欢迎通过以下方式联系：
- **GitHub Issues**: 提交技术问题或文档改进建议
- **Discord**: 实时讨论和交流
- **Email**: [support@oceanbase.com](mailto:support@oceanbase.com)

---

**Happy Learning! 🎉**

*"深入理解 SeekDB，打造极致 AI 应用"*

