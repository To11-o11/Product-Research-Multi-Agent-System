# Product Research Multi-Agent System

一个面向产品调研与 PRD 生成的多 Agent 系统，用于自动完成竞品信息收集、用户评论分析、功能差异对比、机会点提炼和 PRD 初稿生成。

## 项目简介

本项目用于帮助产品团队快速完成从“输入产品方向”到“输出结构化调研报告和 PRD 初稿”的全过程。

系统由四类 Agent 组成：

- **Planner Agent**：负责任务拆解，将用户输入的产品方向拆解为多个调研子任务
- **Search Agent**：负责采集公开资料，包括竞品官网信息、用户评论、功能信息等
- **Review Agent**：负责从资料中提取高频痛点、聚类需求、识别机会点
- **Writer Agent**：负责生成竞品分析表、用户痛点总结、功能建议、MVP 范围和 PRD 初稿

## 核心流程

用户输入产品方向  
→ Planner Agent 拆解调研任务  
→ Search Agent 并行检索竞品、评论、功能信息  
→ Review Agent 聚类痛点和需求  
→ Writer Agent 输出竞品表格、用户痛点、功能建议、MVP 范围和 PRD 初稿

## 项目价值

相比人工调研通常需要 1-2 天，本系统可以在约 20 分钟内生成一份完整初稿。

单次完整任务通常包含：
- 8-15 个子任务
- 数十轮模型调用
- 多轮资料压缩与重写
- 平均消耗约 30-80 万 tokens

## 输出内容

系统可生成以下结果：
- 竞品分析表
- 用户高频痛点
- 产品机会点
- 功能建议
- MVP 范围
- PRD 初稿

## 示例文件

- `assets/agent_workflow.png`：多 Agent 架构图
- `assets/run_log.png`：终端运行日志截图
- `assets/sample_report.pdf`：生成的调研报告示例

## 使用方式

```bash
python main.py --topic "AI 会议助手"
