# AI Agent 体系结构（@贝恩聊架构）

> **用 50 年不变的计算机体系结构底层法则，降维拆解每天都在变的 AI 框架。**
>
> 本仓库为 **@贝恩聊架构 · 《AI Agent 体系结构》30 期系列** 的唯一官方总仓（Monorepo），统一沉淀 **30 期总蓝图、底层原理笔记、权威溯源索引** 以及 **4 大渐进式企业级实战项目（Labs 1–4）**。

## 三大原则

1. **10 年不过时**：只讲物理定律、信息论、自动机、操作系统、数据库与分布式不变量；短命框架只作案例。
2. **企业级决定性**：直击高并发、低延迟、低成本、高安全、零资损、可观测的真实线上生死线。
3. **权威溯源**：仅引用顶级会议/期刊论文、经典计算机书籍、官方技术文档、一线大厂工程博客与著名开源项目实现。

---

## 仓库目录结构（4 大渐进式实战子项目）

```text
ai-agent-architecture/
├── docs/                                # 30 期总蓝图、权威溯源索引
├── episodes/                            # 第 01～30 期文字笔记、架构图与高频追问
└── labs/
    ├── lab1-kv-cache-bench/             # 第 01～06 期：KV Cache / TTFT 压测与 GPU 显存算账器
    ├── lab2-mini-agent-kernel/          # 第 07～12 期：500 行零框架 Mini-Agent Kernel
    ├── lab3-enterprise-gateway/         # 第 13～24 期：企业级 Agent 治理与网关四件套
    └── lab4-whiteboard-interviews/      # 第 25～30 期：6 套 45 分钟大厂架构师终面白板演练模板
```

| 实战里程碑 | 目录路径 | 对应期数 | 核心内容 |
| :--- | :--- | :--- | :--- |
| **实战 Lab 1** | [`labs/lab1-kv-cache-bench`](./labs/lab1-kv-cache-bench/README.md) | 第 01～06 期 | KV Cache 前缀命中率与 TTFT 压测脚本 + GPU 显存与并发容量算账器 |
| **实战 Lab 2** | [`labs/lab2-mini-agent-kernel`](./labs/lab2-mini-agent-kernel/README.md) | 第 07～12 期 | 500 行零框架 Mini-Agent Kernel（前缀锁定、混合记忆、沙箱闸门、Checkpoint 续传、Trace、Golden Eval） |
| **实战 Lab 3** | [`labs/lab3-enterprise-gateway`](./labs/lab3-enterprise-gateway/README.md) | 第 13～24 期 | 企业级四件套加固（Constrained JSON、HITL 审批挂起恢复、级联 FinOps 路由、多租户 ACL 与 PII 脱敏网关） |
| **实战 Lab 4** | [`labs/lab4-whiteboard-interviews`](./labs/lab4-whiteboard-interviews/README.md) | 第 25～30 期 | 6 套 45 分钟顶级大厂架构师终面白板演练模板（需求澄清 → 容量成本估算 → 架构图 → 故障与 Trade-off 追问） |

---

## 30 期总蓝图

完整细节见 [`docs/SERIES_BLUEPRINT.md`](./docs/SERIES_BLUEPRINT.md)。

### 第一季：底层底座与核心同构（第 01～12 期）
- **第 01 期**：Context Window = CPU 缓存（KV Cache 前缀命中、Context Rot、四层治理）
- **第 02 期**：OS 虚拟内存分页 × PagedAttention（显存碎片、Block Table、Copy-on-Write）
- **第 03 期**：Agent 三层记忆与混合检索（CoALA/MemGPT、BM25+向量+重排、LRU 遗忘与冲突覆写）
- **第 04 期**：大模型推理「内存墙」与 Roofline 模型（算术强度、Prefill vs Decode、PD 分离与显存容量算账）
- **第 05 期**：IO 感知算法：FlashAttention 与「用计算换访存」（SRAM vs HBM、Tiling、Online Softmax）
- **第 06 期**：延迟经济学：CPU 分支预测 × 投机解码（Speculative Decoding、阿姆达尔定律、P99 拆解）
- **第 07 期**：Agent 安全边界与沙箱执行（OS 保护环 Ring 0–3、Docker vs gVisor vs Firecracker MicroVM）
- **第 08 期**：确定性与概率的边界：状态机（FSM/DAG）vs 自主循环（复合错误率 $p^n$ 陷阱）
- **第 09 期**：协议收敛定律与 MCP 生态（POSIX / LSP → Host/Client/Server、ACL 反腐层与企业级 Tool Gateway）
- **第 10 期**：多 Agent 的分布式真相（CAP、背压、死锁与上下文雪崩）
- **第 11 期**：异步事件驱动与持久化执行（Durable Execution、WAL/事件溯源、幂等、断点续传与 Saga 补偿）
- **第 12 期**：概率系统的工程闭环（全链路 Trace、确定性轨迹回放调试、统计评测 Eval 与 Badcase 回流飞轮）

### 第二季：企业级 Agent 工程深水区（第 13～24 期）
- **第 13 期**：结构化输出底层原理：Constrained Decoding（FSM/CFG 语法约束解码）
- **第 14 期**：规划与推理范式本质（ReAct / Plan-and-Execute / 树搜索 / Test-Time Compute）
- **第 15 期**：Skills 渐进式加载与企业级工具管理（OS 动态链接/懒加载、Tool Registry、Schema 熵减）
- **第 16 期**：人类介入（HITL）与高危审批状态机（中断挂起、状态快照恢复、RBAC 审计）
- **第 17 期**：企业级安全合规网关（多租户隔离、检索侧 ACL、并行 Guardrails、事实引用核验与 PII 脱敏）
- **第 18 期**：RAG 工程深水区（非结构化文档解析管线、HNSW、倒排索引与 GraphRAG 权衡）
- **第 19 期**：长上下文压缩全解（应用层 Compaction × 底层 KV 压缩 StreamingLLM / H2O / GQA / MLA）
- **第 20 期**：多模态与流式交互 Agent 架构（GUI/Browser、SSE/WS Cancellation、300ms 全双工语音管线）
- **第 21 期**：AI 成本工程（FinOps）与 Token 预算治理（多级缓存、级联路由、三层 Token 预算硬熔断）
- **第 22 期**：模型演进与微调边界（Prompt / Context vs RAG vs SFT vs RL / GRPO）
- **第 23 期**：企业级模型服务网关（AI Gateway）与高可用扩展（Prefix-Aware 粘性路由、RPM/TPM 限流、熔断降级与 Little's Law 容量规划）
- **第 24 期**：AI Infra 底层权衡（FP8/INT4 量化、MoE 稀疏激活、TP/PP/EP 分布式并行）

### 第三季：顶级大厂终面 · 端到端系统设计白板复盘（第 25～30 期 · 实战 Lab 4）
- **第 25 期**：Coding Agent（Claude Code / Cursor 级）端到端架构拆解
- **第 26 期**：Deep Research（长程深度研究 Agent）端到端架构拆解
- **第 27 期**：企业级高并发交易/工单执行 Agent 端到端架构拆解
- **第 28 期**：金融/医疗级高合规知识问答与风控 Agent 端到端架构拆解
- **第 29 期**：超低延迟实时语音/多模态交互 Agent 端到端架构拆解
- **第 30 期**：企业级 AI Agent 平台（Agent OS）总架构设计
