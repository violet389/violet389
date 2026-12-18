# violet389　/　AI Agent 项目

用 Python 和 LangGraph 做了三个可以离线演示的 Agent 项目。DeltaTrace 检查数据分析中的重复计数，PatchLoop 识别通过测试但不符合需求的补丁，ITSupport Agent 处理多事项报修和工单确认。三个项目都能查看执行过程和评测记录。

## [DeltaTrace · 电商指标异动分析 Agent](https://github.com/violet389/deltatrace-agent)

**SQL 能跑通，为什么会把下降看成增长？** 在一组合成订单中，直接关联退款明细会重复计算订单金额，得到增长 3,246 元的结论。Agent 识别出 45 笔多次退款订单，先按订单汇总并独立对账，核实净销售额实际下降 6,709 元，再沿渠道和品类定位主要差额。

[查看界面](https://github.com/violet389/deltatrace-agent/blob/main/preview.png) · [查看分析流程](https://github.com/violet389/deltatrace-agent/blob/main/agent.py) · [查看 30 组合成账本的离线对照](https://github.com/violet389/deltatrace-agent/blob/main/results.json)

Python　/　LangGraph　/　SQLite　/　FastAPI　/　Pydantic

## [PatchLoop · Python 回归修复与误修拦截 Agent](https://github.com/violet389/patchloop)

**四份补丁都通过原有测试，哪份才算对？** 在计费示例中，系统选取一组能区分候选公式的输入，请使用者核对金额。第一份补丁只通过 1/5 项独立验收，正确补丁通过 5/5。可下载候选补丁和新增的 pytest 回归断言。

[查看交互演示与复现步骤](https://github.com/violet389/patchloop#一分钟复现) · [四份补丁的验收记录](https://github.com/violet389/patchloop/blob/main/results/billing.json) · [LangGraph 修复流程](https://github.com/violet389/patchloop/blob/main/patchloop.py)

在 28 个自建整数计算缺陷上，直接采用首个符合样例的候选有 15 个通过全部留出输入。用业务函数模拟用户回答，追问并核对新输入后有 23 个通过，5 个暂停或无解。该对照离线运行，范围限于简单算术规则。[逐题结果](https://github.com/violet389/patchloop/blob/main/results/formulas.json)

**真实仓库案例**　模型复现了 SymPy 生成器重复返回同一字典的问题，修改后通过官方验收。[复现脚本与补丁](https://github.com/violet389/patchloop/blob/main/results/replay-case.json) · [SWE-bench 评测与局限](https://github.com/violet389/patchloop/blob/main/INDUCTION.md)

Python　/　LangGraph　/　AST　/　pytest　/　Docker

## [ITSupport Agent · 企业 IT 智能服务助手](https://github.com/violet389/itsupport-agent)

[查看多事项操作界面](https://github.com/violet389/itsupport-agent/blob/main/team-demo.png) · [查看 14 组分派样例](https://github.com/violet389/itsupport-agent/blob/main/team-results.json)

**同一批断网报修为什么得到不同答复？** 东楼有生效中的模拟公告，西楼的公告已经过期，两个专员按位置分别核对。手册检索失败时可用预设术语重查，证据用尽时建议转人工。七条演示记录中没有自动提交工单。[查看演示](https://github.com/violet389/itsupport-agent#按现场信息选择工具) · [逐步记录](https://github.com/violet389/itsupport-agent/blob/main/plan-results.json)

**哪些工单值得交给人工复核？** 在 657 条公开多语言测试工单上，加入字符特征后，七分类准确率从 80.97% 升至 82.95%。按训练集确定的分差阈值，578 条给出建议，其中 513 条正确，另有 79 条转人工。[查看去重结果与错误分析](https://github.com/violet389/itsupport-agent#公开工单分派) · [分派实现](https://github.com/violet389/itsupport-agent/blob/main/triage.py)

**工单已送达，回执丢失怎么办？** 用户核对草稿后，工单和投递任务在同一事务提交。故障演练中，5 次并发确认只创建 1 张工单。模拟服务台收到 2 次投递，按事件 ID 去重后仅保存 1 条记录。[查看故障演练](https://github.com/violet389/itsupport-agent/blob/main/delivery-results.json) · [投递实现](https://github.com/violet389/itsupport-agent/blob/main/delivery.py)

Python　/　FastAPI　/　LangGraph　/　BGE　/　FAISS　/　MCP　/　SQLite

**“卡在队列里”一定是打印问题吗？** 根据设备、现象和跨领域相似度决定如何分派。遇到审批流程或混合需求时可单独补充、拆分该项，保留其他会话和草稿。[查看口语分派与误派样例](https://github.com/violet389/itsupport-agent/blob/main/challenge-results.json) · [查看检索排名](https://github.com/violet389/itsupport-agent/blob/main/retrieval-results.json) · [模型工具调用记录](https://github.com/violet389/itsupport-agent/blob/main/live-results.json)

[试用步骤](https://github.com/violet389/itsupport-agent#试一张工单)　 · 　[网页与 API](https://github.com/violet389/itsupport-agent/blob/main/app.py)　 · 　[并发与取消测试](https://github.com/violet389/itsupport-agent/blob/main/tests/test_desk.py)
