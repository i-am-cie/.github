# 👋 Hi, I'm cie

计算机科学与技术专业在读，喜欢折腾各种本地AI工具和全栈开发。

## 🔭 我在做什么

- 🤖 玩本地大模型（Ollama + Qwen2.5），搭各种AI小工具
- 🧪 做软件测试方向的练手项目，用本地AI提升测试效率
- 🌐 写点前端页面，偶尔搞点小游戏
- 📚 正在补数据结构、算法和数据库

## 🛠️ 技术栈

**语言：**
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/-C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat&logo=postgresql&logoColor=white)

**工具：**
![Git](https://img.shields.io/badge/-Git-F05032?style=flat&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Flask](https://img.shields.io/badge/-Flask-000000?style=flat&logo=flask&logoColor=white)

**AI相关：**
![Ollama](https://img.shields.io/badge/-Ollama-000000?style=flat&logo=ollama&logoColor=white)
![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)

## 📌 我的项目

### 🧪 AI 软件测试工具链（基于 Ollama 本地大模型，完全离线）

一套覆盖测试全流程的本地工具，从需求分析一路到性能测试：

> 🧭 统一导航门户：[ai-test-toolkit](https://github.com/i-am-cie/ai-test-toolkit) —— 卡片化汇总下面 6 个工具，附端口与单元测试数。

| 测试阶段 | 项目 | 说明 |
| --- | --- | --- |
| 需求分析 | [ai-test-generator](https://github.com/i-am-cie/ai-test-generator) | 从需求/代码生成测试用例，支持 JSON/CSV 导出 |
| 代码审查 | [code-review-assistant](https://github.com/i-am-cie/code-review-assistant) | 全面 / 安全 / 风格三种模式本地代码审查 |
| 接口测试 | [api-test-assistant](https://github.com/i-am-cie/api-test-assistant) | 生成 API 测试用例、自动发请求、AI 分析结果 |
| 数据测试 | [sql-test-assistant](https://github.com/i-am-cie/sql-test-assistant) | 数据质量检查 SQL、用例生成、表结构审查 |
| UI 自动化 | [e2e-test-generator](https://github.com/i-am-cie/e2e-test-generator) | 生成 Selenium / Playwright 端到端测试脚本 |
| 性能测试 | [perf-test-assistant](https://github.com/i-am-cie/perf-test-assistant) | 生成 Locust 脚本、测试策略、压测结果分析 |

### 🧱 确定性测试辅助库（纯 Python 标准库，离线可复现）

不依赖大模型，给上面的 AI 工具链补确定性用例台账、数据准备、覆盖分析、缺陷台账、断言校验、配置校验、快照对比与报告环节：

| 环节 | 项目 | 说明 |
| --- | --- | --- |
| 用例台账 | [qa-case-manager](https://github.com/i-am-cie/qa-case-manager) | 用例登记与编号，优先级 P0–P3，生命周期状态，标签/模块/负责人/标题组合过滤，优先级排序，重复标题检测，汇总计数，Markdown/CSV 导出 |
| 测试数据 | [qa-data-factory](https://github.com/i-am-cie/qa-data-factory) | 手机号/邮箱/身份证/日期校验，种子可复现生成，边界值分析与脱敏 |
| 覆盖分析 | [qa-coverage-matrix](https://github.com/i-am-cie/qa-coverage-matrix) | 需求-用例覆盖矩阵，识别未覆盖需求、孤立用例与重复用例 |
| 缺陷台账 | [qa-bug-tracker](https://github.com/i-am-cie/qa-bug-tracker) | 缺陷记录与状态机流转，重复缺陷识别，按状态/级别/负责人聚合，输出 Markdown 报告 |
| 断言辅助 | [qa-assertions](https://github.com/i-am-cie/qa-assertions) | 数值区间/近似相等、文本正则与长度、集合子集/相等/去重、字典键与类型断言，批量检查汇总 |
| 配置校验 | [qa-config-check](https://github.com/i-am-cie/qa-config-check) | 字段 schema（必填/类型/枚举/边界/非空/默认），整份配置问题清单收集，环境变量类型解析，Markdown 报告 |
| 快照对比 | [qa-snapshot](https://github.com/i-am-cie/qa-snapshot) | 两份 JSON/字典/列表深层结构对比，新增/缺失/类型不符/值差异按路径定位，汇总计数，Markdown 报告 |
| 测试报告 | [qa-report-parser](https://github.com/i-am-cie/qa-report-parser) | 解析 JUnit/pytest XML，统计通过率与失败用例，合并多份报告并输出 Markdown |

### 🤖 其他本地 AI 项目

- [ollama-agent](https://github.com/i-am-cie/ollama-agent) - 本地 ReAct 命令行代理，可读写文件、搜代码、查 git 状态、跑命令
- [ollama-rag-starter](https://github.com/i-am-cie/ollama-rag-starter) - 本地 RAG 文档问答模板，纯 NumPy 实现，无向量库
- [deslop](https://github.com/i-am-cie/deslop) - 离线去除 AI 腔的文本检查工具，106 条中英文规则

### 🌐 前端、课程与学习笔记

- [my-site](https://github.com/i-am-cie/my-site) - Web 技术课程学习网站（HTML/CSS/JS）
- [personal-project](https://github.com/i-am-cie/personal-project) - 手写的静态笔记站点
- [learning-notes](https://github.com/i-am-cie/learning-notes) - 课程与自学笔记（链表、装饰器、SQL 窗口函数等）

## 📊 学习进度

- [ ] 刷完 LeetCode 热题100
- [ ] 把项目都加上单元测试
- [ ] 学完 Vue3
- [ ] 英语四级过了再说...

## 📫 联系我

- 📧 1874410980@qq.com

---

> 💡 这个主页也是我自己一点点攒起来的，还在慢慢完善中。
