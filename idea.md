# IDEA：动态规划（DP）、马尔可夫决策过程（MDP）及跨期价值建模

> **2026-12-07范围说明：**当前主实验采用理想化网络假设，不考虑 AC 潮流、节点电压或线路约束。本文件中 DP/MDP/POMDP 与网络约束耦合的内容均为未来可选研究方向；AC 网络部分仅在核心实验完成后作为扩展重新评估。
>
> **2026-12-08作者决定：**当前实验暂不使用 Bellman/DP 递推，也不以其评价 Query、Award、Provider 私有未来机会成本或24小时剩余支付。Bellman 统一标记为实验完成后的待定选项；Markov 物理/随机状态转移继续保留。详见[决定记录](research/2026-12-08_BELLMAN_DEFERRED_UNTIL_AFTER_EXPERIMENT.md)。


**记录日期：2026-11-30；Bellman 专题补充：2026-12-02**  
**状态：POST-EXPERIMENT OPEN — 当前实验明确排除 Bellman/DP 递推；实验完成后再决定是否采用，不代表已选择或批准实现。**  
**关联研究：**[24小时价值驱动合同发现与选择模型](research/TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md)。

> 本文件仅保留未来可能采用的数学工具和研究方向。当前论文以24小时价值驱动合同发现与选择模型为准。本文件不表示作者已经选择 DP/MDP/POMDP，也不代表这些方法已实现。

## 1. 为什么保留这个想法

> **2026-12-08 更新：**有限时域 DP/Bellman 不属于当前实验；只有在当前实验完成并确认存在值得解决的跨时段短视问题后，才重新评估是否采用。长期平均成本 MDP 仍属于未来长期运行研究方向。

当前研究存在一个长期问题：BESS、CL 和 EV 的当前采购/执行会改变下一时段的资源状态，进而改变后续可用柔性、履约成本和接受价格。若只优化当前时段支付，可能出现短期便宜、后续昂贵的 myopic decision。

例如，当前时段使用 BESS 可以减少当期支付，但会降低后续 SOC；当前时段削减 CL 负荷会消耗预算；当前 EV 充电削减可能使后续充电计划更加紧迫。因此，需要一种能够评价“当前支付 + 未来成本”的跨期决策方法。

动态规划（Dynamic Programming, DP）与马尔可夫决策过程（Markov Decision Process, MDP）是未来可以研究的数学工具。它们不是同一个概念：

- **MDP**：描述状态、动作、状态转移、即时成本和策略的随机序贯决策模型。
- **DP**：利用递归价值函数/Bellman 方程求解或近似求解该序贯决策模型。
- **POMDP**：当决策者不能观察真实状态，只能获得部分观测和反馈时，对 MDP 的部分可观测扩展。

## 2. 未来候选一：有限时域 DP（例如一个 24 小时运行日）

若未来把研究运行时域定义为一天，令 $t=1,\ldots,T$，其中 $T=24$（每小时）或 $T=96$（每15分钟），可考虑：

$$
V_t(s_t)=
\min_{a_t\in\mathcal A_t(s_t)}
\left\{
P_t(a_t)+
\mathbb E\left[
V_{t+1}(s_{t+1})\mid s_t,a_t
\right]
\right\}.
$$

其中：

- $s_t$：通用 DP 示例中的充分状态；当前 DSO 不可直接使用 Provider 私有真实状态，若用于 DSO 决策，必须先构造合法且充分的信息状态；
- $a_t$：通用阶段动作；本研究中的 Query、Award、Execution 必须区分其信息与物理状态后果；
- $P_t$：当期授标成本；实际结算规则仍 OPEN；
- $s_{t+1}=f(s_t,a_t,w_t)$：执行后状态转移，$w_t$ 表示负荷、DG、EV 到离站等外生变化；
- $V_{t+1}$：后续时段的预期累计支付。

这样，当前动作不再只按 $P_t$ 判断，而是按“当前支付 + 未来状态价值”判断。

**概念边界：**上式是有限时域 DP 的 Bellman 递推模板，不代表当前已采用 DP/MDP。Bellman 递推是最优性关系；Markov 性质则是当前状态是否足以描述未来转移的条件，两者不是同一概念。当前 DSO 不能直接使用 Provider 私有真实状态，若要建立 DSO 的递推状态，必须先定义合法且充分的信息状态。详见 [Bellman 专题](idea/Bellman/01_Bellman最优性原理与24小时柔性采购的适用性.md)。

### 2.1 需要特别处理日末状态

一天结束不代表 BESS、CL 和 EV 的物理状态没有价值。若只最小化：

$$
\min \sum_{t=1}^{24}P_t,
$$

算法可能为了降低当天支出而在日末过度消耗 BESS SOC 或 CL 预算，把成本转移到第二天。这是有限时域优化的 end-of-horizon effect。

未来可以比较三类处理方式：

1. **终端状态约束：**例如对 BESS 设定合理的日末 SOC 下限，或要求日末 SOC 回到规定区间。是否采用循环约束 $SOC_{25}=SOC_1$ 必须有运行依据，不能机械强制。
2. **终端价值函数：**在目标中加入 $\Phi(s_{25})$，反映日末资源状态对后续运行的价值：
   $$
   \min_\pi\mathbb E_\pi\left[
   \sum_{t=1}^{24}P_t+\Phi(s_{25})
   \right].
   $$
3. **跨日滚动仿真：**连续模拟多天，状态跨日传递；对其中完整日进行统计，减少只看一天导致的边界偏差。

CL 预算恢复和 EV 新会话生成机制尚未冻结，因此不能现在就规定它们的周期性终端约束。

## 3. 未来候选二：长期运行平均成本 MDP

如果未来仍采用长期持续运行的研究方向，系统进入统计稳态后仍不断运行和采购，则未折扣累计支付可能随时间发散。此时可以研究平均成本目标：

$$
g^\pi=
\limsup_{T\to\infty}
\frac{1}{T}
\mathbb E_\pi\left[
\sum_{t=1}^{T}P_t
\right].
$$

在满足适当的平稳性、遍历性和可行性条件时，可进一步研究平均成本 Bellman 方程：

$$
g+h(s)=
\min_{a\in\mathcal A(s)}
\left\{
P(s,a)+
\mathbb E[h(s')\mid s,a]
\right\}.
$$

这里 $g$ 是长期平均支付，$h(s)$ 是相对价值函数（bias/relative value），刻画当前状态相对于长期运行基准的未来成本差异。

该方向要求明确建立长期外生过程、BESS 能量恢复、CL 预算/生产恢复、EV 会话到达与离站等机制，并证明或检验系统是否存在稳定的长期运行分布。它比有限一天的实验更复杂，不能仅将现有24小时仿真重复运行就宣称建立了平均成本 MDP。

## 4. 未来候选三：部分可观测 MDP（POMDP）与信念状态

当前研究的信息边界规定 DSO 不知道 Provider 的真实 SOC、CL 剩余预算、EV 逐车任务、真实可用能力及私有成本参数。因此，直接把这些私有真值放入 DSO 在线决策状态，会违反当前信息结构。

未来若采用 DP/MDP，需要区分：

- **真实状态 $s_t$：**Provider 端实际物理状态和私有经济参数；
- **DSO 可观察历史 $h_t$：**公开信息、报价记录、AC 结果及允许使用的 ACCEPT/REJECT 反馈；
- **信念状态 $b_t$：**DSO 根据 $h_t$ 对隐藏状态/私有参数形成的概率分布或不确定集合。

POMDP 可通过信念状态把部分可观测问题转成 belief-state 决策问题。概念上可写为：

$$
b_t=\Pr(s_t,\theta\mid h_t),
$$

$$
V_t(b_t)=
\min_{a_t}
\left\{
\mathbb E[P_t\mid b_t,a_t]
+
\mathbb E[V_{t+1}(b_{t+1})\mid b_t,a_t]
\right\}.
$$

此处 $\theta$ 表示 Provider 私有经济参数。该式只是未来建模方向；实际需要给出信念更新、状态转移、观测似然和动作可行域，不能仅凭 ACCEPT/REJECT 就假定可以准确识别全部私有状态。

### 4.1 询价动作与授标执行动作必须分开

在本研究中，询价和执行具有不同的状态作用：

- 询价/报价及 ACCEPT/REJECT 反馈主要改变 DSO 的信息状态或信念状态；
- 实际授标并执行才改变 BESS SOC、CL 预算和 EV 充电任务等物理状态；
- 未授标合同不应消耗 Provider 物理资源；
- 技术未决不应被当成有效 REJECT。

因此，未来的 MDP/POMDP 需要显式描述“信息获取动作”和“物理采购执行动作”，不能把一次询价直接等同于一次资源状态转移。

## 5. 与当前研究基础的关系

| 当前已有基础 | 未来 DP/MDP 可利用之处 | 仍缺少的内容 |
|---|---|---|
| BESS SOC 状态更新 | 作为跨期状态变量 | 长期补充充电与恢复规律 |
| CL 剩余预算 | 作为资源状态变量 | 预算恢复/生产反弹机制 |
| EV 充电时间转移 | 作为任务状态转移 | 连续会话到达过程与长期统计模型 |
| 每时段独立报价与采购 | 作为阶段动作 | 动作策略如何考虑未来价值 |
| ACCEPT/REJECT 历史 | 作为信息观测 | 私有状态/成本的信念更新模型 |
| AC 网络验证 | 作为每阶段可行性约束 | 多阶段网络可行域与未来约束协调 |
| 单时段 $L_t,U_t,GAP_t$ | 作为阶段子问题的局部证书 | 全周期动态下界、上界和证书 |

DP/MDP 的主要困难是状态维度、报价/合同组合动作空间、私有信息信念空间和网络 AC 约束共同造成的计算复杂度。未来可比较精确 DP、离散状态 DP、近似动态规划（ADP）、滚动时域优化（MPC/RH）与终端价值近似，不应预先认定必须使用完整 POMDP。

## 6. 什么时候值得重新考虑

建议在以下基础成熟后再评估该方向：

1. BESS、CL、EV 的跨时段物理状态转移已经通过运行测试；
2. 资源恢复机制及日末/跨日边界有明确依据；
3. 24小时或多日外生时序数据可复现；
4. DSO 的公开信息、私有信息和反馈观测边界明确；
5. 当前单时段询价机制与证书已完成独立验证；
6. 已建立可以对照的 myopic policy、有限前瞻 policy 和离线 full-information oracle。

届时可先做一个小规模、离散状态的 DP 原型，检验它是否确实减少跨时段累计支付，再决定是否扩展为 POMDP/ADP。不要在当前论文尚未完成核心机制验证前，提前引入完整 MDP 作为新的主创新点。

## 7. 参考文献入口

1. **Brown, D. B., & Smith, J. E. (2025).** “Unit Commitment Without Commitment: A Dynamic Programming Approach for Managing an Integrated Energy System Under Uncertainty.” *Operations Research*. DOI: [10.1287/opre.2023.0546](https://doi.org/10.1287/opre.2023.0546)。论文使用动态规划和单元价值函数，将长期影响嵌入逐小时调度；其24小时仿真使用一周前瞻 DP 生成终端价值，以避免日末储能状态造成的短视决策。
2. **Liu, J. et al. (2025).** “A Multi-Time Scale Hierarchical Coordinated Optimization Operation Strategy for Distribution Networks with Aggregated Distributed Energy Storage.” *Applied Sciences*, 15(4), 2075. DOI: [10.3390/app15042075](https://doi.org/10.3390/app15042075)。采用日前24小时/1小时、日内4小时滚动/15分钟和实时5分钟的多时间尺度架构，说明小时级和15分钟级可在不同调度层次协同。
3. **Laur, A. et al. (2020).** “Optimal Procurement of Flexibility Services within Electricity Distribution Networks.” *European Journal of Operational Research*, 285(1), 34–47. DOI: [10.1016/j.ejor.2018.11.031](https://doi.org/10.1016/j.ejor.2018.11.031)。DSO 的 Day-ahead、Intra-day、Real-time 三阶段柔性采购随机优化，可作为多阶段总成本和不确定性处理的背景文献。
4. **Keles, D., & Dehler-Holland, J. (2022).** “Evaluation of photovoltaic storage systems on energy markets under uncertainty using stochastic dynamic programming.” *Energy Economics*, 106, 105800. DOI: [10.1016/j.eneco.2021.105800](https://doi.org/10.1016/j.eneco.2021.105800)。将储能运行建模为 MDP，并使用离散化随机动态规划处理跨时段状态与不确定性。
5. **Kordonis, I., Charalampidis, A. C., & Haessig, P. (2021).** “Approximately Optimal Control of MDPs over a Long Operation-Dependent Time Horizon and Application to Battery Energy Storage Systems.” 讨论长运行时域下 BESS 的平均成本 MDP 与近似控制，适合作为长期运行方向的理论入口。

**边界声明：**上述文献证明 DP、MDP、终端价值和多时间尺度优化在能源系统中有成熟研究基础，但不证明它们可以不经修改直接解决本研究的私有信息、有限 ACCEPT/REJECT 反馈、异质 Provider 合同搜索和 AC 网络联合约束问题。该文件仅保存未来想法。

## 8. 马尔可夫、HMM 与 POMDP 专题讨论

**专题记录：**[idea/马尔可夫/README.md](idea/马尔可夫/README.md)。

该目录整理 Markov 状态转移、MDP、HMM、POMDP 在当前24小时柔性采购问题中的适用性。Bellman/DP 的概念与跨期递推另见 [Bellman 专题](idea/Bellman/README.md)。这些均为方法储备，不代表当前论文已选用。当前研究定义仍以 `research/TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md` 为准。
