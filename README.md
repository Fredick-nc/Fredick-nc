![Fredick，做算法，也做产品。2023 机器学习与数据建模，2024 大数据与可解释 AI，2026 桌面应用与 AI 工程指南。](./assets/hero.svg)

你好，我是 Fredick。我从机器学习和数据挖掘起步，现在把算法、桌面应用和 AI 编程工具放在一起做。

### 产品与工具

**[PlanSpirit](https://github.com/Fredick-nc/planspirit-releases)**<br>
玻璃质感的个人甘特图应用，支持 macOS（Apple Silicon）。有日、周、月视图和任务节点日志，能同步 Apple 提醒事项，也能通过 MCP 与 Claude Code 联动。数据只存在本机。[下载最新版](https://github.com/Fredick-nc/planspirit-releases/releases/latest)

**[Developer Guidebook](https://github.com/Fredick-nc/developer-guidebook)**<br>
写给 AI 编程助手的工程指南，让 AI 在设计、编码和审查时遵循同一套约定。目前收录了[算法设计与工程架构准则](https://github.com/Fredick-nc/developer-guidebook/blob/main/algorithm_design_architecture_guidebook.md)。

### 算法与数据

- [加密货币欺诈检测](https://github.com/Fredick-nc/Cryptocurrency-Fraud-Detection-with-Deep-Learning-and-XAI-Framework)：硕士毕业项目。用 LSTM 和 ResNet-1D 识别以太坊欺诈账户，用 WGAN-GP 扩充样本，再用 LIME 等方法解释模型的判断依据。
- [亚马逊交易日志挖掘](https://github.com/Fredick-nc/Amazon-E-commerce-Transaction-Log-Mining-with-Hadoop-and-Spark)：用 Hadoop 和 Spark 分三个阶段处理电商交易数据。
- [UNSW 共享日历与选课数据库](https://github.com/Fredick-nc/UNSW-Students-Share-Calendar-and-Course-Selection-Database-System)：从 ER 建模做到 PostgreSQL 视图与查询函数。
- [图像风格迁移](https://github.com/Fredick-nc/Image-Style-Transfer-using-AlexNet)：基于 AlexNet 的风格迁移实验。

### 我怎么写代码

- **高内聚，低耦合。** 改输入格式，不应该动到损失函数。
- **新文件要有理由。** 说得清它承担哪项独立职责，才值得新建。
- **优化要有对照。** 和基线在同一评测条件下比较，再谈提升。
