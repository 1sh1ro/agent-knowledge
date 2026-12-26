---
title: Swarm 蜂群策略与 Context Tree
---

# Swarm 蜂群策略与 Context Tree

> 来源：《Swarm it？蜂群策略在 Agent 运行时的实际作用与取舍》原文：https://mp.weixin.qq.com/s/473XpiuLrYL3FFTqUpSpTQ 收录：2026-12-26

## 一句话结论

**Swarm 可以作为 Agent 的可选搜索策略，但不值得成为默认运行架构。** 真正值得研究的是「并行探索 + 按需共享证据 + 动态预算分配」，以及更进一步的 **Context Fork / Context Tree**（由模型自主决定在哪个决策点分叉上下文）。

## 1. Swarm 到底是什么

- 更接近经典的**并行搜索（Parallel Search）**，也是推理时计算扩展（Test-Time Scaling）的一种实现。
- 它并行维持若干条相对独立的求解轨迹，而不是同时计算所有状态；只改变搜索的执行方式，不改变搜索空间的规模（规则搜索树：分支因子 b、深度 d，无剪枝时搜索空间 O(bᵈ)）。
- 单条轨迹独立成功率 p，n 条至少一条成功的理想概率：

```
P = 1 − (1 − p)ⁿ
```

| 轨迹数 n | 至少一条正确概率（p = 10%） |
|---------|------------------------------|
| 1       | 10.0%                        |
| 4       | 34.4%                        |
| 8       | 57.0%                        |
| 16      | 81.5%                        |

- 前提是各轨迹**独立同分布**；现实中任务难度不同、错误倾向相关，这张表只能算理想上限。
- 关键区分：**Pass@N（候选集合里出现过正确解）≠ Agent 实际交付成功率**（还得能识别并交付）。

## 2. 几项实证研究

| 研究 | 设置 | 关键数字与结论 |
|------|------|----------------|
| Doubleword | DeepSeek-V4-Pro + mini-SWE-agent，SWE-bench Pro 731 个任务各跑 64 次 | 单次平均成功 51.2%，64 次至少一次成功 70.7%（+19.5pt，但花 64 倍尝试）；按 iid 公式应 >99.9%，实际只有 70.7% |
| Google《Towards a Science of Scaling Agent Systems》 | 6 个 Agent 基准 × 260 组配置，统一工具/提示词/算力 | 可并行分解的任务有收益；顺序依赖强的规划任务，多 Agent 相对单 Agent 基线最多降 70% |
| General AgentBench（验证鸿沟） | 增加采样数 | 候选集更容易包含正确答案，但 Agent 不一定识别得出 → 理论收益不会自动变成质量提升 |
| Meta《Scaling Test-Time Compute for Agentic Coding》 | 求解轨迹摘要复用 | 初始 16 条轨迹都解不出的任务，在后续信息复用与改进后被解出 → 失败探索不一定白费（把「运行知识」反馈进下一条轨迹的 Context，已不是独立重复采样） |

## 3. 三个约束 → 有限预算下的动态分支

| 约束 | 要点 |
|------|------|
| **资源** | 逻辑候选分支数可远大于物理并发数；真正要限制的是同时在途的模型请求、Bash/Python 进程、内存与环境读写 → 有界队列调度 |
| **成本** | 高缓存命中只省重复输入；新增输出、各分支新上下文、工具执行成本省不掉；并发过高还可能因缓存竞争降低命中率 |
| **能力** | 固定总预算下分支越多每条越浅：假设单 Agent 40%，4 个子 Agent 各拿 1/4 预算只剩 5%，并行理想总成功率 1−(1−0.05)⁴ ≈ 18.5%，反而更差 |

因此作者不倾向直接引入大规模并发的蜂群框架，而是 **预算感知 + 动态资源分配**：

1. 主 Agent 自主提出相互竞争的求解路径
2. 只在遇到真正分歧时，才从同一工作状态分叉（不是每一步都分叉）
3. 每条分支给有限资源，复用动态预算机制
4. 只共享有证据支撑的事实、失败条件和产物索引；保留各自独立上下文；会改环境就隔离工作区
5. 出现可验证的有效结果时结束其余探索；无法验证时由主 Agent 继续判断

> Harness 只负责资源调度、状态隔离和事实可见性，不替模型决定哪条路径有价值。

## 4. 怎么证明 Swarm 本身有没有收益：四组对照

| 组 | 策略 |
|----|------|
| A | 单 Agent，完整预算，现有 FinalHalo |
| B | 多条独立轨迹，串行执行 |
| C | 与 B 相同的轨迹预算，并行执行 |
| D | 并行探索 + 按需共享证据 + 动态资源分配 |

- 固定模型版本、初始环境、任务、总成本上限；记录最终通过率、实际成本、完成时间、独立发现的有效事实数量，以及 Pass@N 与最终选择成功率的差距。
- 结果选择、验证、跨分支信息处理的额外消耗也要计入总预算，不能只算各条轨迹本身的成本。
- B−A 看扩大搜索宽度有无收益；C−B 看并发是否只是缩短时间；D−C 看信息复用与预算调度是否带来额外收益。
- **判定**：D 组在等成本下既没提高成功率也没减少完成时间，就应直接放弃；不必追求数百个子代理同时运行。

## 5. Context Fork / Context Tree

求解过程的语义连续性主要由 **Context** 承载，而不是一次次独立的模型调用 → 那么不要新起子代理交接任务，而是直接在当前 Context 上分叉：

```
Cᴬ = C₃ ⊕ Δᴬ
Cᴮ = C₃ ⊕ Δᴮ        （C₃ 为分叉点）
```

各个子 Context 继承同一个父 Context 沿不同路径继续探索，允许递归分叉直到终止条件。

相比「起子 Agent + 摘要交接」的三个理论优势：

- **连续性**：直接继承分叉点前的原始上下文，避免摘要造成的信息损失
- **成本**：分叉前已完成的共同探索不用重做，公共前缀有机会复用 KV Cache
- **灵活性**：可从此前决策点重选方向，不必从任务起点重来

相关研究：**SWE-Replay** 在中间步骤恢复环境状态并重新分叉；SWE-bench Verified 上最多降低 17.4% 成本、最高 3.8% 性能改善。

### 关键坑：Context 连续 ≠ 环境状态连续

真正可分叉的状态是 **S = (C, E)**：

- 只读探索类任务：各分支可共享同一环境
- 有副作用（改文件、执行程序）的任务：不仅继承 Context，还需要**环境快照、状态恢复、分支写入隔离**（参考 Columbia DAPLab 的 StateFork）

实现上是一棵存公共前缀、各分支只记录新增消息的持久化树；递归的是 Context 节点，不是实际进程。

> ⚠️ 不能取消「从零探索」：父节点若陷在错误假设里，继承者会一起中招。Context Fork 更适合**已有高价值进展之后**的路线分歧。

## 6. Harness 的边界

Agent = Model + Harness。固定模型权重与推理配置时：

```
P(Aₜ | Cₜ)
```

- Harness 不改变模型本身的推理能力，但能改变输入的 Context 从而改变行为概率；也能靠工具执行、外部信息、环境交互扩展**可达能力**。
- 三个层次：**Model 能力**（模型自身推理生成）/ **Agent 可达能力**（工具、外部信息、多轮交互能做到的范围）/ **Agent 实际表现**（有限时间、成本、Context 下的成功概率）。
- Swarm 本质是对模型可能产生的求解轨迹做搜索（作者称之为「对模型思路的暴力破解」）；更值得研究的是**二阶搜索**——由模型自主决定在哪里投放额外推理资源。

## 7. Context Tree vs Cairn 的 Fact-Intent DAG

| | Cairn Fact-Intent DAG | Context Tree |
|---|---|---|
| 节点 | 事实与探索意图 | 完整 Context 的一个版本 |
| 边 | 事实依赖与探索关系 | 上下文继承关系 |
| 知识传递 | 提取事实，通过共享图传递 | 直接继承原始上下文 |
| 主要优势 | 跨路径复用知识 | 同一路径的执行连续性 |

- 两者记录的对象不同，**可以并存**：Context Tree 管求解轨迹的继承与分叉，共享证据索引管跨分支的信息可见性；不必一开始就做完整 Fact-Intent DAG。
- 最值得验证的假设：调度单位从 Cairn 的「意图（发现事实→提出 Intent→发放任务→重新规划）」变为「上下文分支（连续执行→发现值得分叉→Fork Context→自主探索→共享证据→继续或终止）」。
- 不再需要常驻 Planner：任意分支都能在需要时规划，资源调度器只处理请求与约束。
- 分工上：Cairn 的 Dispatcher 已实现 Worker 身份与任务职责解耦；Context Tree 进一步取消 Planner/Worker 的固定角色 → 「同构、同源、无固定角色的多 Agent 搜索体系」。

## 面试怎么用

- 被问「多 Agent / Swarm 一定能提升效果吗？」→ 先答三个约束（资源、成本、能力），再给 Doubleword 的 51.2% → 70.7% 反例，说明采样收益远低于 iid 公式。
- 被问「怎么设计多 Agent 的预算与通信」→ 有限预算动态分支五步 + 只共享证据/失败条件/产物索引、独立上下文、写环境则隔离。
- 被问「多 Agent 的替代方案」→ Context Fork / Context Tree（S=(C,E)、StateFork、SWE-Replay），以及 Pass@N 与实际交付成功率的区别。

## 参考资料

1. [Doubleword：64 agents on SWE-bench Pro](https://blog.doubleword.ai/swe-bench-pro-64-deepseek-agents)
2. [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296v3)
3. [General AgentBench](https://arxiv.org/abs/2602.18998)
4. [Meta: Scaling Test-Time Compute for Agentic Coding](https://arxiv.org/html/2604.16529v1#appendix.D)
5. [SWE-Replay](https://arxiv.org/abs/2601.22129v2)
6. [StateFork — Give Agents a Rewind Button](https://daplab.cs.columbia.edu/general/2026/06/04/statefork-give-agents-a-rewind-button.html)
7. [Cairn Dispatcher 设计](https://github.com/oritera/Cairn/blob/main/docs/specs/dispatcher-design.md)
8. [Cairn 协议设计](https://github.com/oritera/Cairn/blob/main/docs/specs/server-protocol.md)
