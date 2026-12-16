# violet389　/　AI Agent 项目

用 Python 探索智能体如何根据测试反馈修正决策，以及在调用写入工具前如何让人确认。两个项目均提供无需模型密钥的本地演示。

## [PatchLoop · Python 代码修复智能体](https://github.com/violet389/patchloop)

**一个运费边界错误，为什么要试两次？** 从失败的 pytest 用例定位 Python 函数，在独立副本中尝试补丁。第一份补丁引入两条回归，第二份通过全部测试。保留每次尝试的差异和日志供审查。

Python　/　LangGraph　/　AST　/　pytest　/　Docker

[运行示例](https://github.com/violet389/patchloop#一分钟复现)　 · 　[工作流源码](https://github.com/violet389/patchloop/blob/main/patchloop.py)　 · 　[两个教学样例的对照结果](https://github.com/violet389/patchloop/blob/main/benchmark.json)

## [DeskFlow · 企业 IT 服务台智能体](https://github.com/violet389/deskflow-agent)

**用户连续确认五次，如何只创建一张工单？** 通过多轮对话收集设备信息，结合知识库给出有出处的建议。转人工时先生成草稿，再由独立确认接口使用数据库事务保证重复请求返回同一工单号。

Python　/　FastAPI　/　LangGraph　/　BM25　/　FAISS　/　SQLite

[试用步骤](https://github.com/violet389/deskflow-agent#试一张工单)　 · 　[网页与 API](https://github.com/violet389/deskflow-agent/blob/main/app.py)　 · 　[并发与取消测试](https://github.com/violet389/deskflow-agent/blob/main/tests/test_desk.py)
