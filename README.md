# DeepResearch

基于 LangGraph 构建的智能研究助理 Agent 项目，支持多轮对话、工具调用、信息检索与研究分析任务。

## 项目结构

```text
DeepResearch/
  src/agent/          Agent 核心代码
  docs/               项目文档
  static/             静态资源
  agent_workspace/    本地生成的研究报告或运行产物
  README.md           项目说明
  pyproject.toml      Python 项目配置
  uv.lock             依赖锁定文件
  langgraph.json      LangGraph 配置
  Makefile            常用命令
  .gitignore          Git 忽略规则
  .env.example        环境变量示例
```

## 环境要求

- Python 3.12 或更高版本
- 推荐使用 `uv` 管理依赖

## 安装依赖

```bash
uv sync
```

也可以使用 pip：

```bash
pip install -e .
pip install -U "langgraph-cli[inmem]"
```

## 环境变量

复制 `.env.example` 为 `.env`，然后填写自己的 API Key：

```bash
cp .env.example .env
```

`.env` 包含真实密钥，不应该上传到 GitHub。

## 常用文件说明

- `src/agent/my_agent.py`：Agent 主逻辑
- `src/agent/my_llm.py`：LLM 配置
- `src/agent/my_tools.py`：工具定义
- `src/agent/prompt.py`：提示词模板
- `src/agent/env_utils.py`：环境变量工具
