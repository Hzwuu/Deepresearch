\# DeepResearch



基于 LangGraph 构建的智能研究助手 Agent 系统。



\## 项目简介



DeepResearch 是一个使用 LangGraph 框架开发的智能 Agent，支持多轮对话和工具调用，能够辅助进行信息检索、研究分析和自动化任务处理。



\## 技术栈



\- \*\*Python\*\* >= 3.12

\- \*\*LangGraph\*\* >= 1.0.0 — 构建 Agent 工作流

\- \*\*LangChain\*\* — LLM 应用开发框架

\- \*\*DeepAgents\*\* >= 0.6.12 — 深度 Agent 工具

\- \*\*Z.AI SDK\*\* >= 0.2.3 — Z.AI 模型接口

\- \*\*LangChain-OpenAI\*\* >= 1.3.5 — OpenAI 模型集成



\## 项目结构

DeepResearch/

├── src/agent/ # Agent 核心代码

│ ├── init.py

│ ├── my\_agent.py # Agent 主逻辑

│ ├── my\_llm.py # LLM 配置

│ ├── my\_tools.py # 工具定义

│ ├── prompt.py # 提示词模板

│ └── env\_utils.py # 环境工具

├── docs/ # 文档

│ ├── 实验手册.md

│ └── 说明文档.md

├── agent\_workspace/ # Agent 工作空间

│ └── RAG\_vs\_Fine-tuning\_Report.md

├── static/ # 静态资源

│ └── studio\_ui.png

├── .gitignore # Git 忽略规则

├── Makefile # 构建脚本

├── pyproject.toml # Python 项目配置

├── langgraph.json # LangGraph 配置文件

├── uv.lock # 依赖锁定文件

└── readme.txt # 快速安装说明

text





\## 安装与运行



\### 环境要求



\- Python 3.12 或更高版本

\- 推荐使用 `uv` 或 `pip` 管理依赖



\### 安装依赖



```bash

\# 使用 uv（推荐）

uv sync



\# 或使用 pip

pip install -e .

