# ERP_OPENCLAW

面向汽配 ERP 采购场景的多 Agent 智能采购系统。系统通过 MCP 对接 Java ERP 后端，支持供应商比价、物料分析、库存预警、采购报告生成和订单管理。

## 核心能力

- DeepAgents + LangGraph 主 Agent 与采购分析、订单管理子 Agent
- FastMCP 封装供应商、零部件、库存和订单业务接口
- Skills 动态加载、用户偏好记忆与长上下文摘要
- OpenSandbox 隔离执行分析脚本及文件操作
- LangGraph Interrupt 人工审批与 MongoDB 状态恢复
- FastAPI + SSE 流式接口与 Vue 3 对话前端
- 统一入口支持 26 类采购分析可视化

## 项目结构

```text
frontend/                 Vue 3 前端
src/agent/                Agent、子 Agent、中间件及工具
src/api_view/             FastAPI 对话与历史接口
src/mcp_server/           Java ERP MCP 适配服务
src/skills/               采购分析与网页采集 Skills
```

## 配置

复制 `.env.example` 为 `.env`，填写模型、MongoDB、Java ERP 和 OpenSandbox 配置。请勿提交真实密钥。

## 启动

```bash
pip install -r requirements.txt
python start_web.py
```

前端开发：

```bash
cd frontend
npm install
npm run dev
```
