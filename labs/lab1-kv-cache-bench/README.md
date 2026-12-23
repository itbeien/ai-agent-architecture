# Lab 1：KV Cache 前缀命中压测与 GPU 显存容量算账器

> 对应 **《AI Agent 体系结构》第 01～06 期**（底层底座与推理性能 · `@贝恩聊架构`）

## 核心模块（规划）

1. **`kv-prefix-bench/`**：KV Cache 前缀命中率与 TTFT（首字延迟）对比压测脚本
   - 对比「动态前缀导致 100% Cache Miss」vs「静态前缀锁定」的真实 TTFT 与 Token 账单差异。
2. **`gpu-capacity-calc/`**：GPU 显存与并发容量算账器
   - 基于模型参数量、KV Cache 占用、PagedAttention 块大小、GQA/MLA 与 Roofline 算术强度，精确估算 H100/A100 单卡与集群的并发上限及 PD 分离配比。
3. **`latency-breakdown/`**：端到端 P50 / P95 / P99 延迟拆解与投机解码收益模拟。

## 状态

- 🚧 初始化完成，将于第 06 期（延迟经济学：CPU 分支预测 × 投机解码）完成后正式落地代码。
