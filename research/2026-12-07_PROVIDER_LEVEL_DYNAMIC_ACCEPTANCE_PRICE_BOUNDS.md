# Provider 级动态有效接受价格上下界

**状态：**Provider—合同数量—小时级有效接受价格界保留。2026-12-10作者确认申报是本小时询价物理资格承诺；合格合同REJECT表示经济拒绝。价格界严格递推和组合界证明仍OPEN。  
**当前支付口径：**按认可的实际交付量支付。不得使用已废止的备用容量/核验可用容量支付公式。  
**主规范：**[24小时实际交付结算模型](TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md)。  
**参与规则：**[动态参与阈值](动态阈值.md)。**最新统一流程：**[2026-12-10统一24小时模型与采购流程](2026-12-10_UNIFIED_24H_MODEL_AND_PROCUREMENT_WORKFLOW.md)。

## 1. 上下界要描述什么

上下界不是一个Provider全天固定的最低报价，而是特定Provider、特定合同数量、特定小时和当前冻结状态下的有效接受价格边界。

根据[动态参与阈值](动态阈值.md)，在已通过本小时申报物理资格筛选且 \(\hat d_{ij,t}>0\) 时：

\[
\tau_{ij,t}^{eff}
=
\frac{C_{ij,t}^{dir}(\hat d_{ij,t})+\Theta_{ij,t}^{out}}
{\hat d_{ij,t}\Delta t}.
\]

严格参与规则为：

\[
ACCEPT\iff\lambda_{ij,t}>\tau_{ij,t}^{eff},
\qquad
REJECT\iff\lambda_{ij,t}\leq\tau_{ij,t}^{eff}.
\]

本轮申报规则为：

\[
0<q_{ij,t}\leq\min\{Q_i^{reg},\bar Q_{i,t}^{decl}\}.
\]

该条件表示合同已通过本小时询价物理资格审查，不表示执行阶段保证足额交付。执行阶段仍允许随机少交付。
申报范围内的正合同量同时意味着Provider确认当前内部预计交付量为正，但DSO不观察其具体数值；若内部预计交付量为零，不得将该数量纳入申报资格。该条件不表示执行阶段保证足额交付，执行阶段仍允许随机少交付。

## 2. DSO 的信息相容集合

维护与 DSO 当前合法信息相容的联合集合：

\[
\mathcal B_{i,t}^{(r)}
\subseteq
\mathcal S_i\times\Theta_i,
\]

其中包含可能的当前物理状态和私有经济参数。集合还应与当前 Provider 参与阈值模型及已观察的 ACCEPT/REJECT 反馈相容。

若收益关于报价单调、合同物理可履约性已确认，且当前参数集合可用于计算阈值，则可在相容集合上构造：

\[
\underline\tau_{ij,t}^{(r)}
=
\inf_{(s,\vartheta)\in\mathcal B_{i,t}^{(r)}}
\tau_{ij,t}^{eff}(s,\vartheta),
\]

\[
\overline\tau_{ij,t}^{(r)}
=
\sup_{(s,\vartheta)\in\mathcal B_{i,t}^{(r)}}
\tau_{ij,t}^{eff}(s,\vartheta).
\]

这只是定义层面的候选表达。只有在状态集合、阈值函数、收益/成本函数和物理可履约条件明确后，才能声称区间有效。

## 3. ACCEPT / REJECT 如何更新

本轮申报已确定本小时物理资格，因此对符合申报范围的合同：

- **ACCEPT：**保留与当前报价及接受条件相容的参数集合，并锁定该合同当期报价。
- **REJECT：**表示经济参与条件不满足，可在报价单调、同一状态快照且内部预计交付量/成本不随报价变化时更新价格下界。
- **技术未决/超时：**不作为ACCEPT或REJECT，不更新价格界。
- **状态变化：**执行后BESS SOC、CL预算和EV任务变化；下一小时重新申报并建立新的合同级价格界。

由严格大于规则：

\[
REJECT(\lambda_R)\Rightarrow\tau_{ij,t}^{eff}\geq\lambda_R,
\]

\[
ACCEPT(\lambda_A)\Rightarrow\tau_{ij,t}^{eff}<\lambda_A.
\]

因此同一合同在 \(\lambda_R\) 收到REJECT、在更高的 \(\lambda_A\) 收到ACCEPT时：

\[
\boxed{\lambda_R\leq\tau_{ij,t}^{eff}<\lambda_A}.
\]

REJECT端点包含等号，ACCEPT端点不包含等号。不同合同数量、小时或状态不能共用同一严格区间。

历史实际交付率不是ACCEPT概率，也不能直接代替参与阈值。DSO不观察Provider的 \(\hat d\)、成本或机会价值；申报只确认本小时合同询价资格，不披露内部预计交付量。

## 4. 与实际交付结算的一致性

合同执行后的实际支付为：

\[
P_t^\omega
=
\sum_{i,j}
\lambda_{ij,t}^{award}
d_{ij,t}^{ver,\omega}\Delta t.
\]

Provider 的接受收益评估必须与按实际交付量结算一致。当前没有确认 Provider 在接受时如何评估未来交付量（例如内部点预测、保守估计或有依据的期望），因此不能未经校准就令：

\[
R_{ij,t}^{part}=\lambda_{ij,t}q_{ij,t}\Delta t
\]

也不能擅自加入 DSO 已知的接受概率/交付概率。实际交付的计量和 Baseline reconciliation 仍需完善。

## 5. 对 Query / Award 的边界

本文件只定义 Provider 级有效接受价格界及其信息相容集合，不直接定义组合成本界或具体 Query/Award 求解器。2026-12-10 起，Query/Award 的候选决策方向见[上下界引导的 Query–Award 决策机制](2026-12-10_BOUND_GUIDED_QUERY_AWARD_MECHANISM.md)。

- **Query：**使用本文件的 Provider 价格界作为合同层信息；先形成候选采购组合，再通过组合成本下界筛选仍有竞争力的组合，并从中选择下一份询价。组合成本下界不是本文件中的价格下界。
- **Award：**只从有效 ACCEPT 合同中选择，使用已经锁定的单位交付价格；通过实际交付场景和服务标准进行组合优化，并研究有效成本界剪枝。
- **边界：**Provider 价格界不是采购组合成本界，也不是24小时总支付上下界，三者不能互相替代。

## 6. 当前必须完成的推导

1. 明确 BESS、CL、EV 当前参数向量 \(\psi_{i,t}\)；
2. 建立与实际交付支付一致的收益评估函数 \(R_{ij,t}^{part}\)；
3. 建立三类资源的参与成本函数 \(C_{ij,t}^{part}\)；
4. 给出各 Provider 当前参与阈值函数 \(h_i\) 及参数依据；
5. 证明或验证收益关于报价的单调性；
6. 证明 ACCEPT/REJECT 更新后的相容集合覆盖真实隐藏参数；
7. 在不同合同数量、小时和状态之间严格区分反馈，避免错误继承价格界。

本文件不修改 Query/Award 算法，不代表价格界已经实现或证明，也不授权修改 MATLAB。
