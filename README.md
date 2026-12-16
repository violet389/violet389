# violet389　/　AI Agent 项目

用 Python 和 LangGraph 实践两种多 Agent 协作方式。PatchLoop 让两个角色独立提名候选补丁，再由评审选择。ITSupport Agent 将多个请求并行分给不同领域的专员，每项由用户单独确认。两个项目都提供无需密钥的本地演示。

## [PatchLoop · Python 代码修复智能体](https://github.com/violet389/patchloop)

[查看提案与评审子图](https://github.com/violet389/patchloop/blob/main/team.py) · [查看单 Agent 与协作排序的离线对照](https://github.com/violet389/patchloop/blob/main/team-results.json)

**通过测试的补丁，为什么还会算错账？** 计费案例中，第一份通过原测试的补丁只通过了 1/5 项独立验收。将验收接入修复循环后，第 4 轮通过 5/5 项。[查看计费对照](https://github.com/violet389/patchloop/blob/main/validation-results.json) · [逐轮审查报告](https://github.com/violet389/patchloop/blob/main/billing-review.md)

Python　/　LangGraph　/　AST　/　pytest　/　Docker

**跨文件定位**　从库存台账追踪到可用量判断，逐轮记录新增失败、缺失用例与耗时。[查看六轮修复报告](https://github.com/violet389/patchloop/blob/main/inventory-review.md) · [GLM 提案与参考 AST 对照](https://github.com/violet389/patchloop/blob/main/live-results.json)

[运行示例](https://github.com/violet389/patchloop#一分钟复现)　 · 　[工作流源码](https://github.com/violet389/patchloop/blob/main/patchloop.py)　 · 　[两个教学样例的对照结果](https://github.com/violet389/patchloop/blob/main/benchmark.json)

## [ITSupport Agent · 企业 IT 智能服务助手](https://github.com/violet389/itsupport-agent)

[查看多事项操作界面](https://github.com/violet389/itsupport-agent/blob/main/team-demo.png) · [查看 14 组分派样例](https://github.com/violet389/itsupport-agent/blob/main/team-results.json)

**工单已送达，回执丢失怎么办？** 用户核对草稿后，工单和投递任务在同一事务提交。故障演练中，5 次并发确认只创建 1 张工单。模拟服务台收到 2 次投递，按事件 ID 去重后仅保存 1 条记录。[查看故障演练](https://github.com/violet389/itsupport-agent/blob/main/delivery-results.json) · [投递实现](https://github.com/violet389/itsupport-agent/blob/main/delivery.py)

Python　/　FastAPI　/　LangGraph　/　BGE　/　FAISS　/　MCP　/　SQLite

**如何处理含糊描述？** 在 18 条自建口语查询中，引入中文 BGE 与分数重排后，首位命中从 11 条升至 16 条。对两条容易混淆的投影问题，助手会追问连接方式。[查看检索对照](https://github.com/violet389/itsupport-agent/blob/main/retrieval-results.json) · [模型工具调用记录](https://github.com/violet389/itsupport-agent/blob/main/live-results.json)

[试用步骤](https://github.com/violet389/itsupport-agent#试一张工单)　 · 　[网页与 API](https://github.com/violet389/itsupport-agent/blob/main/app.py)　 · 　[并发与取消测试](https://github.com/violet389/itsupport-agent/blob/main/tests/test_desk.py)
