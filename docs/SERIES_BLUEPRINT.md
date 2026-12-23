# @贝恩聊架构 · 《AI 时代的计算机体系结构》30 期总蓝图

> **系列定位**：看完整个系列，掌握顶级大厂 Agent 架构师（P8 / L7+）的核心底层能力。
> **三大铁律**：
> 1. **10 年不过时**：只讲物理定律、信息论、自动机、操作系统、数据库与分布式不变量；短命框架只作案例。
> 2. **企业级决定性**：直击高并发、低延迟、低成本、高安全、零资损、可观测的真实线上生死线。
> 3. **权威溯源**：仅引用顶级会议/期刊论文、经典计算机书籍、官方技术文档、一线大厂工程博客与著名开源项目实现。

---

## 第一季：底层底座与核心同构（第 01～12 期）
1. **第 01 期（已完成）**：Context Window = CPU 缓存（KV Cache 前缀命中、Context Rot、四层治理）
2. **第 02 期（已完成）**：OS 虚拟内存分页 × PagedAttention（显存碎片、Block Table、Copy-on-Write）
3. **第 03 期（已完成）**：Agent 三层记忆与混合检索（CoALA/MemGPT、BM25+向量+重排、LRU 遗忘与冲突覆写）
4. **第 04 期（已完成）**：大模型推理「内存墙」与 Roofline 模型（算术强度、Prefill vs Decode、PD 分离与显存容量算账）
5. **第 05 期（已完成）**：IO 感知算法：FlashAttention 与「用计算换访存」（SRAM vs HBM、Tiling、Online Softmax）
6. **第 06 期**：延迟经济学：CPU 分支预测 × 投机解码（Speculative Decoding、阿姆达尔定律、P99 拆解）
7. **第 07 期**：Agent 安全边界与沙箱执行：OS 保护环（Ring 0–3）、能力模型、Docker vs gVisor vs Firecracker MicroVM 隔离对比、快照预热池与数据/控制平面隔离
8. **第 08 期**：确定性与概率的边界：状态机（FSM/DAG）vs 自主循环（复合错误率 p^n 陷阱）
9. **第 09 期**：协议收敛定律与 MCP 生态：从 POSIX / LSP 到统一工具抽象层（Host/Client/Server、Tools/Resources/Prompts、反腐层 ACL 与企业级 Tool Gateway）
10. **第 10 期**：多 Agent 的分布式真相：CAP、背压、死锁与上下文雪崩（何时才真该拆 Multi-Agent）
11. **第 11 期**：异步事件驱动与持久化执行（Durable Execution）：从被动 Chat 到 Webhook/MQ 后台主动 Agent、WAL/事件溯源、幂等、断点续传与 Saga 补偿
12. **第 12 期**：概率系统的工程闭环：全链路 Trace、确定性轨迹回放调试（Time-Travel Replay）、统计评测（Eval）与 Badcase 回流飞轮

## 第二季：企业级 Agent 工程深水区（第 13～24 期）
13. **第 13 期**：结构化输出底层原理：Constrained Decoding（FSM/CFG 语法约束解码，100% 合法 JSON/SQL）
14. **第 14 期**：规划与推理范式本质：ReAct / Plan-and-Execute / 树搜索 / Test-Time Compute
15. **第 15 期**：Skills 渐进式加载与企业级工具管理：类比 OS 动态链接/懒加载（Metadata → SOP → 脚本三层按需披露）、Tool Registry 版本治理、Schema 熵减与异步回调自愈
16. **第 16 期**：人类介入（HITL）与高危审批状态机（中断挂起、状态快照恢复、RBAC 审计）
17. **第 17 期**：企业级安全合规网关：多租户隔离、检索侧 ACL 权限过滤、低延迟并行输入/输出护栏（Guardrails）、事实引用核验与 PII 脱敏
18. **第 18 期**：RAG 工程深水区：非结构化文档解析管线（PDF 版面/表格/增量同步）、HNSW 图索引、倒排索引与知识图谱（GraphRAG）权衡
19. **第 19 期**：长上下文压缩全解：应用层 Compaction（结构化递归摘要、工具输出折叠、防 Prefix Cache 击穿的批量触发策略）× 底层 KV 压缩（StreamingLLM / H2O / GQA / MLA）
20. **第 20 期**：多模态与流式交互 Agent 架构：GUI/Browser（DOM vs 视觉定位）、流式状态协议与中途取消（SSE/WebSocket Cancellation）、300ms 全双工语音管线
21. **第 21 期**：AI 成本工程（FinOps）与 Token 预算治理：语义/工具多级缓存、大小模型级联路由（Cascading）、租户/任务/单步三层 Token 预算硬熔断与死循环止血
22. **第 22 期**：模型演进与微调边界：Prompt / Context vs RAG vs SFT vs RL（GRPO）
23. **第 23 期**：企业级模型服务网关（AI Gateway）与高可用扩展：统一协议适配、Prefix-Aware 粘性路由、RPM/TPM 双维度限流、多模型熔断降级 Failover、有状态 Agent 弹性扩缩与容量规划（Little's Law）
24. **第 24 期**：AI Infra 底层权衡：量化（FP8/INT4）、MoE 稀疏激活与分布式并行（TP/PP/EP）

## 第三季：顶级大厂终面 · 端到端系统设计白板复盘（第 25～30 期）
25. **第 25 期**：Coding Agent（Claude Code / Cursor 级）端到端架构拆解
26. **第 26 期**：Deep Research（长程深度研究 Agent）端到端架构拆解
27. **第 27 期**：企业级高并发交易/工单执行 Agent 端到端架构拆解
28. **第 28 期**：金融/医疗级高合规知识问答与风控 Agent 端到端架构拆解
29. **第 29 期**：超低延迟实时语音/多模态交互 Agent 端到端架构拆解
30. **第 30 期**：企业级 AI Agent 平台（Agent OS）总架构设计

---

## 实战闭环（4 大渐进式里程碑，零框架沉淀为可开源/可写简历的企业级项目）
- **实战 Lab 1（第 01～06 期后）**：KV Cache 前缀命中率与 TTFT 压测脚本 + GPU 显存与并发容量算账器。
- **实战 Lab 2（第 07～12 期后）**：500 行零框架 `Mini-Agent Kernel`（前缀锁定 + SQLite BM25/向量混合记忆 + 沙箱权限闸门 + Checkpoint 断点续传 + 全链路 Trace + Golden Eval）。
- **实战 Lab 3（第 13～24 期后）**：企业级四件套加固（Constrained JSON 校验 + HITL 审批挂起恢复 + 大小模型级联 FinOps 路由 + 多租户 ACL 与 PII 脱敏网关）。
- **实战 Lab 4（第 25～30 期后）**：6 套 45 分钟大厂架构师终面白板演练模板（需求澄清 → 容量与成本估算 → 架构图 → 故障与 Trade-off 追问）。

---

## 交付规范（每期统一，已锁定）
- **视觉与品牌规范**：暖米白工程网格底（暗黑面试页除外）+ 左下角统一署名 `@贝恩聊架构` + 全中文期号（`第 XX 期`）+ 不用“课”字（统一称 `AI 架构底层拆解`）+ 封面采用统一 risograph 工程手绘隐喻风格。
- **面试卡规范**：统一标签 **`大厂架构师高频追问`**，严格采用 4 步降维拆解骨架（物理/数学边界 + 量化 Trade-off）。
- **权威溯源红线**：每期必印「📚 本期权威参考溯源」，仅限顶级会议/期刊论文、经典计算机书籍、官方技术文档、一线大厂工程博客与著名开源项目实现。
- **单期成品**：小红书 8 张 3:4 超清 PNG（2160×2880）+ X 平台 4 张 16:9 超清 PNG（3200×1800）+ 双平台文案，统一打包为 **1 个 `.zip` 一键下载包**。
- **当前进度**：已完成并打包第 01～05 期；下一次从 **第 06 期（延迟经济学：CPU 分支预测 × 投机解码）** 接续，完成后落地 **实战 Lab 1**。
