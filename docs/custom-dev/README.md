# BA Custom Investment System

> 基于 TradingAgents-CN V1 的定制化投资闭环系统

## 目标

构建一个从「分析 → 决策 → 交易 → 复盘」的全自动化投资闭环系统。

## 开发阶段

### 第一阶段：分析引擎（当前）
- [x] 基于 V1 源码搭建本地开发环境
- [x] 创建专属开发分支 `feature/ba-custom-investment-system`
- [ ] 验证现有单股分析功能
- [ ] 参照 V2 实现批量分析
- [ ] 参照 V2 实现多智能体辩论

### 第二阶段：决策执行
- [ ] 浏览器自动化对接券商/模拟交易软件
- [ ] 根据分析结果自动下单
- [ ] 交易记录自动同步

### 第三阶段：策略复盘
- [ ] 真实盈亏数据反馈
- [ ] 分析准确度评估
- [ ] 策略迭代优化

## 技术栈

- 后端：Python FastAPI + LangGraph
- 前端：Vue3 + TypeScript
- 数据库：MongoDB + Redis
- AI模型：通过蓝标中继调用（DeepSeek/Claude/GPT等）

## 分支说明

- `master`：上游原版
- `feature/local_docker_run`：本地Docker部署版
- `feature/ba-custom-investment-system`：**当前开发分支**（我们的定制化开发）

---
*Created: 2026-03-27*
*分支: feature/ba-custom-investment-system*
