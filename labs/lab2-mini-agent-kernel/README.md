# Lab 2：500 行零框架 Mini-Agent Kernel

> 对应 **《AI Agent 体系结构》第 07～12 期**（Agent 操作系统内核与工程闭环 · `@贝恩聊架构`）

## 核心模块（规划）

1. **前缀锁定上下文引擎（Prefix-Locked Context）**：静态 System Prompt + Tool Schema 置顶不可变，大对象工具返回自动落盘传指针。
2. **三层混合记忆（SQLite BM25 + Vector Hybrid Memory）**：Working / Episodic / Semantic 分层、RRF 融合排序与 LRU 淘汰。
3. **沙箱与权限闸门（Syscall Sandbox Gate）**：类比 OS Ring 0–3，对高危工具执行参数校验、能力鉴权与沙箱隔离。
4. **持久化执行（Durable Checkpoint）**：基于 WAL / 状态快照实现任意步骤中断后的断点续传与幂等恢复。
5. **可观测与评测闭环（Trace & Golden Eval）**：全链路 Trace 记录、确定性轨迹回放与 Golden Dataset 自动化回归评测。

## 状态

- 🚧 初始化完成，将于第一季收官（第 07～12 期）同步迭代交付。
