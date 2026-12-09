# Provider 级动态有效接受价格上下界

**状态：**Provider 级、合同数量级、小时级的动态接受边界方向保留；参与阈值结构已于2026-12-09 确认，价格界的严格递推和有效性证明仍 OPEN。  
**当前支付口径：**按认可的实际交付量支付。不得使用已废止的备用容量/核验可用容量支付公式。  
**主规范：**[24小时实际交付结算模型](TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md)。  
**参与规则：**[2026-12-09 正式决定](2026-12-09_ACTUAL_DELIVERY_SETTLEMENT_AND_DYNAMIC_PARTICIPATION_THRESHOLD.md)。

## 1. 上下界要描述什么

上下界不是一个 Provider 全天固定的最低报价，而是特定 Provider、特定合同数量、特定小时和当前状态下的**有效接受价格边界**。

Provider (i) 在小时 (t) 根据当前私有参数计算参与阈值：

\[
\theta_{i,t}^{part}=h_i(\psi_{i,t}).
\]

对合同 (j)，Provider 内部计算：

\[
\Delta\Pi_{ij,t}^{part}(\lambda)
=
R_{ij,t}^{part}(\lambda)-C_{ij,t}^{part}.
\]

在物理可履约且收益关于报价单调的条件下，合同级有效接受价格阈值可定义为：

\[
\tau_{ij,t}^{eff}
=
\inf\left\{
\lambda:
\Delta\Pi_{ij,t}^{part}(\lambda)
>
\theta_{i,t}^{part}
\right\}.
\]

其中：
- \(\theta_{i,t}^{part}\) 是 Provider 当前净收益参与阈值；
- \(\tau_{ij,t}^{eff}\) 是给定合同、收益/成本函数和当前参与阈值后诱导出的价格边界；
- 两者不是同一个变量。

严格“大于”关系来自作者2026-12-09确认。具体 \(h_i\)、\(R^{part}\)、\(C^{part}\) 函数仍 OPEN，不能在其未确定前给出虚假的封闭阈值公式。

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

Provider 返回 ACCEPT/REJECT，DSO 不直接看到参与阈值、收益、成本或私有状态。

- **ACCEPT：**保留与当前报价及接受条件相容的状态/参数组合。
- **REJECT：**若合同物理可履约性已确认，且接受规则关于报价单调，才可排除在该报价下应当接受的相容参数组合；若物理可履约性未知，REJECT 可能来自物理不可履约或经济净收益不足，必须把两种可能都保留在联合集合中。
- **技术未决/超时：**不作为 ACCEPT 或 REJECT 更新价格界。
- **状态变化：**执行后 BESS SOC、CL 预算和 EV 任务变化；下一小时 Provider 重新计算当前参与阈值，DSO 也必须重新建立当前合同的有效边界，不能机械沿用旧区间。

历史实际交付率不是 ACCEPT 概率，也不能直接代替参与阈值。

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

本文件只说明 Provider 级价格界如何与动态参与阈值衔接，不定义下一次询价排序、Award 组合优化或停止规则。

- Query 可在未来使用价格区间、区间不确定性和合同系统价值进行排序；无接受概率先验时，任何评分先标为启发式。
- Award 只从有效 ACCEPT 合同中选择，并使用锁定的单位交付价格；其组合目标、服务约束和跨时段协调仍 OPEN。
- Provider 价格界不是24小时总支付上下界，不能互相替代。

## 6. 当前必须完成的推导

1. 明确 BESS、CL、EV 当前参数向量 \(\psi_{i,t}\)；
2. 建立与实际交付支付一致的收益评估函数 \(R_{ij,t}^{part}\)；
3. 建立三类资源的参与成本函数 \(C_{ij,t}^{part}\)；
4. 给出各 Provider 当前参与阈值函数 \(h_i\) 及参数依据；
5. 证明或验证收益关于报价的单调性；
6. 证明 ACCEPT/REJECT 更新后的相容集合覆盖真实隐藏参数；
7. 在不同合同数量、小时和状态之间严格区分反馈，避免错误继承价格界。

本文件不修改 Query/Award 算法，不代表价格界已经实现或证明，也不授权修改 MATLAB。
