# 2026-12-03：日级策略价值上下界的文献精读与统一设计

> **2026-12-07范围修订：**本文中的 AC 网络约束、AC 外部松弛及 MATPOWER 可行上界属于此前的广义网络约束研究设想，不属于当前主模型或主实验。当前采用理想化网络假设；这些网络内容仅可在核心实验完成后作为扩展重新评估。


**日期：2026-12-03**  
**状态：文献支持的建模方向已形成；具体概率模型、可行性语义、界的证明及在线规则仍 OPEN。**  
**适用研究主线：**24小时、1小时粒度、BESS/CL/EV、Provider 申报 + DSO 设计合同、ACCEPT/REJECT、Query/Award 联合研究。  
**代码状态：**未进入 MATLAB 实现阶段。

## 1. 研究结论

日级支付上下界必须同时承担两项功能：

1. **最优性评价：**评价完整24小时采购策略距离同一问题最优值的差距，并在满足有效性条件时提供停止依据。
2. **在线决策指导：**使用同一组上下界指导 Query 与 Award；Query 改变信息历史，Award 改变当前支付和未来资源状态。

因此，建议把界的对象明确为**日级最优剩余采购策略价值（policy cost-to-go）**，而不只是某一条预测采购轨迹的成本。

当前24小时模型第2.1节已经采用期望累计支付目标：
\[
V_{24}^*=\inf_{\pi\in\Pi_{NA}}\mathbb E_{\omega,\theta}
\left[\sum_{t=1}^{24}P_t^\pi(\omega,\theta)\right].
\]
本研究不在本记录中更改这一目标。需要进一步明确的是 \((\omega,\theta)\) 的分布、DSO 是否使用相应先验，以及交付/网络可行性采用全场景硬约束还是机会约束。

在小时 \(t\) 的 DSO 可观察历史 \(h_t\) 下，统一的剩余成本界候选定义为：
\[
\boxed{
\underline V_t(h_t)\le V_t^*(h_t)\le\overline V_t(h_t)
}
\]
其中 \(V_t^*(h_t)\) 是在当前可观察历史下，所有符合信息边界的非预见采购策略中，剩余时域期望支付的最优值。上下界必须对应同一个目标、同一场景分布、同一风险/可行性口径。

## 2. 关键文献及其直接启发

### 2.1 Laur et al. (2020)：W&S 与多阶段实际决策问题

Laur, A., Nieto-Martin, J., Bunn, D. W., & Vicente-Pastor, A., “Optimal Procurement of Flexibility Services within Electricity Distribution Networks,” *European Journal of Operational Research*, 285(1), 34–47. DOI: [10.1016/j.ejor.2018.11.031](https://doi.org/10.1016/j.ejor.2018.11.031)。

该文建立 DSO Day-Ahead、Intra-Day、Real-Time 三阶段随机柔性采购模型，并比较 Wait-and-See (W&S)、Recourse Problem (RP) 和 Expected-Value solution。对于最小化问题：
\[
W\&S\le RP\le EEV.
\]
W&S 允许决策者在不确定性结果揭示后再决策，是放松非预见性约束得到的完美信息下界；RP 只能使用当时可获得的信息。该文直接支持把全信息 Oracle 与在线策略最优值分开定义。其风险目标采用 EV/CVaR 组合，但本研究不因此自动引入 CVaR。

### 2.2 Shapiro (2003)：多阶段上界必须来自可执行策略

Shapiro, A., “Inference of Statistical Bounds for Multistage Stochastic Programming Problems,” *Mathematical Methods of Operations Research*, 58, 57–68. DOI: [10.1007/s001860300280](https://doi.org/10.1007/s001860300280)。

核心结论：
- 放松非预见性约束得到的多阶段 Wait-and-See 问题，其最优值不高于原多阶段最优值，可作为下界。
- 多阶段问题的上界需要一个可实施、可行的策略；该策略每阶段只能依赖当时历史信息。
- 只固定第一阶段决策、再对后续场景作普通抽样优化，不自动构成有效多阶段统计上界。
- 对多阶段下界的统计一致性，需注意条件抽样/场景树历史结构，而不能随意打平所有未来样本。

这直接否定“未来23小时预测采购计划就是严格上界”的做法。

### 2.3 Brown, Smith & Sun (2010)：信息松弛下界

Brown, D. B., Smith, J. E., & Sun, P., “Information Relaxations and Duality in Stochastic Dynamic Programs,” *Operations Research*, 58(4-part-1), 785–801. DOI: [10.1287/opre.1090.0796](https://doi.org/10.1287/opre.1090.0796)。

该文对最小化成本问题放松非预见性约束，并加入满足相应可容许条件的惩罚项，以获得有效下界。它比单纯允许完美信息的 W&S 更进一步：通过惩罚未来信息带来的优势，有希望收紧下界。

Brown & Smith (2014), “Information Relaxations, Duality, and Convex Stochastic Dynamic Programs,” *Operations Research*, 62(6), 1394–1415, DOI: [10.1287/opre.2014.1322](https://doi.org/10.1287/opre.2014.1322)，研究基于近似价值函数梯度的惩罚项。其紧界理论依赖凸结构；本研究存在整数合同决策和非凸 AC 约束，不能未经证明直接移植。

### 2.4 Feng et al. (2025)：跨时段物理约束与可行解恢复

Feng et al., “Solving Storage-Integrated Long-Term Unit Commitment With Guaranteed Bounds on Sub-Optimality,” *IEEE Transactions on Power Systems*. DOI: [10.1109/TPWRS.2025.3638908](https://doi.org/10.1109/TPWRS.2025.3638908)。

可借鉴：
- 保留长时域储能状态耦合；
- 通过连续松弛和有效不等式强化下界；
- 利用松弛状态轨迹及前瞻优化恢复原问题可行解；
- 以同一原问题的 LB/UB 计算最优性差距。

边界：该文运营者知道并控制储能；本研究 DSO 不知道 Provider 私有状态和接受门槛，必须额外处理信息限制与二元反馈。

### 2.5 Lovejoy (1991)：部分可观测决策的价值函数上下界

Lovejoy, W. S., “Computationally Feasible Bounds for Partially Observed Markov Decision Processes,” *Operations Research*, 39(1), 162–175. DOI: [10.1287/opre.39.1.162](https://doi.org/10.1287/opre.39.1.162)。

该文利用有限 belief grid 构造 POMDP 的上下价值函数界，生成近似策略，并界定近似策略相对最优策略的价值损失。它说明：当状态不完全可观测、动作又可能用于收集信息时，上下界可以同时服务于策略选择和最优性评价。

Memarzadeh & Pozzi (2016), “Value of information in sequential decision making: Component inspection, permanent monitoring and system-level scheduling,” *Reliability Engineering & System Safety*, 154, 137–151, DOI: [10.1016/j.ress.2016.05.014](https://doi.org/10.1016/j.ress.2016.05.014)，进一步说明信息获取动作的价值必须考虑未来整套策略，不能只评估当前信息量。

**边界：**POMDP/VoI 需要状态转移、观测和概率模型。当前接受概率及隐藏状态概率模型尚未冻结，因此先借鉴“信息状态上的策略价值界”思想，不预先决定采用 POMDP 求解器。

### 2.6 Charalampopoulos et al. (2025)：二元反馈在线采购

Charalampopoulos et al., “A Competitive Posted-Price Mechanism for Online Budget-Feasible Auctions,” ACM EC 2025. DOI: [10.1145/3736252.3742668](https://doi.org/10.1145/3736252.3742668)。

该文使用 ACCEPT/REJECT 测试整体 OPT 阈值，并通过自适应搜索更新报价机制。但其假设随机顺序到达、预算约束、价值最大化，且 ACCEPT 后 Agent 被直接纳入方案；不包含本研究的多小时物理状态、AC 网络和“ACCEPT 后仍由 DSO 决定是否授标”。因此借鉴反馈测试思想，不直接移植竞争比或报价公式。

### 2.7 Strong Branching：询价优先级的候选启发式

混合整数优化中的 Strong Branching 会试算候选变量的两个分支，比较子问题 LP 下界改善，再选择有利于缩小搜索树/最优性缺口的分支变量。参考 Khalil et al. (2016), “Learning to Branch in Mixed Integer Programming,” AAAI；以及相关分支策略研究。

本研究可研究“Strong-Branching-inspired Query”：对候选询价合同，分别计算 ACCEPT 与 REJECT 分支下的日级界变化，再决定先询问哪份合同。但真实反馈由 Provider 决定，分支结果不是 DSO 可控制的。因此这是询价排序启发式，不自动构成最优信息获取策略。

## 3. 统一的日级价值界如何同时指导 Query 与 Award

### 3.1 统一策略价值

\[
\underline V_t(h_t)\le V_t^*(h_t)\le\overline V_t(h_t).
\]

- 下界：乐观地估计当前信息条件下，剩余24小时至少需要支付多少。
- 上界：由一套完整、可执行且满足指定可行性/风险要求的非预见策略，给出剩余24小时支付的保守界。
- 日级 GAP 只有在两个界口径相同时才有效。

### 3.2 Query：信息分支

候选询价 \(c\) 产生观测 \(y\in\{ACCEPT,REJECT\}\)。询价不改变物理状态，只改变 DSO 的信息历史：

\[
h_t\rightarrow h_t\oplus y.
\]

若已知条件反馈概率，则询价动作的继续价值可由两个观测分支的策略价值加权计算，形成 Value of Information。若没有接受概率先验，则不能计算期望 Query Value；可先计算两个分支的上下界，研究 Strong-Branching-inspired 最坏分支 GAP 改善规则。该规则是候选启发式，不宣称为最优 Query policy。

**无预设询价预算的逻辑后果：**若询价本身无成本、无时间/门限限制，且所有有限候选报价最终都会询问，那么询价顺序只影响搜索效率，不改变完全穷举后的可用合同集合。因此 Query 调度的价值应明确为“以更少询价/更少计算达到日级 GAP 停止条件”，而不是凭空声称改变完全穷举后的最优支付。

### 3.3 Award：物理状态分支

对已 ACCEPT 的候选授标组合 \(A\)，其价值区间应考虑：

\[
\text{当前支付 }P_t(A)
+
\text{授标执行后剩余时域价值}.
\]

即候选区间由当前支付加上下一时段策略价值界组成。状态更新必须使用实际执行量：

\[
s_{i,t+1}=f_i(s_{i,t},q_{i,t}^{exec},w_{i,t}),
\]

不能仅用授标量替代实际交付量。对每个组合，若其有效下界已不小于当前可行 incumbent 上界，则可以研究剪枝；若找到更便宜的完整可行策略，则更新上界。

## 4. 上下界的具体构造建议

### 4.1 下界：信息松弛 + 物理/网络松弛

推荐的第一版研究顺序：

1. 构造24小时有限场景树，包含外生扰动、Provider 私有状态/成本参数、接受反馈和执行结果。
2. 用非预见性约束保证 DSO 只能按公开观察历史决策。
3. 放松非预见性约束，得到 W&S/Perfect-Information 下界。
4. 在不排除任何原始可行解的前提下，进一步放松 AC 网络约束或采用已证明为外部松弛的凸网络模型。
5. 尽可能保留 BESS SOC、CL 预算和 EV 任务的跨时段约束；对无法可靠聚合的隐藏状态，可使用经过证明覆盖真实状态的外包络，或在第一版下界中明确放松相应耦合。
6. 研究有效不等式、信息松弛惩罚或其他对偶方法收紧下界。

任何隐藏状态外包络都必须证明覆盖真实私有状态；任何 AC 凸松弛都必须证明包含原始 AC 可行域。若只删除 AC 约束，虽然安全地扩大可行域，但下界可能较松。

### 4.2 上界：可执行的非预见策略

严格日级上界必须来自一套完整的采购策略，而不是一条事先知道所有未来反馈的计划。该策略必须：
- 每小时只读取当时 DSO 可见信息；
- 通过 ACCEPT/REJECT 更新后续动作；
- 在每个可达信息分支上有授标/补救规则；
- 满足原问题的资源、服务和 AC 可行性要求（或满足事先明确的机会约束）；
- 在完整24小时上评价累计支付。

如果某些反馈分支下 Provider 全部拒绝、无法满足需求，而模型没有备用资源/补救机制，那么严格可行策略可能不存在，不能人为生成有限严格 UB。需要作者明确采用哪一种可行性语义：全场景保证、机会约束，或加入有物理/市场依据的备用/补救资源。不得把失败采购用任意大罚值后称为严格可行上界，除非该罚值和失供模型已正式纳入问题定义。

Shapiro (2003) 还指出：固定可行策略的期望成本可作为最优期望成本的上界；用样本均值估计该期望时，需要统计置信分析，不能把一个有限样本平均数当成无误差的确定性上界。

### 4.3 AC 网络上下界接口

- 下界侧：可以研究移除 AC 约束或使用 SOCP/SDP 等外部松弛；必须验证放松可行域确实包含原始 AC 可行域。
- 上界侧：使用 MATPOWER AC 潮流验证完整策略的实际执行轨迹。
- 单个组合 AC 不可行，只能排除该具体组合；除非推导出有效割，否则不能把它转化为排除所有含该 Provider 的组合的规则。
- SOCP 精确性需要条件验证；径向网络并不自动保证所有运行约束下 SOCP 精确。参考 Huang et al. (2017), IEEE TPWRS, DOI: [10.1109/TPWRS.2016.2574805](https://doi.org/10.1109/TPWRS.2016.2574805)。

## 5. 私有状态和二元反馈的建模修正

### 5.1 先用场景树编码隐藏状态，不必先实现 POMDP

离线场景可包含真实 SOC、CL 预算、EV 任务、私有成本/阈值和外生扰动；但在线 DSO 策略只能依赖可见历史。若两个场景在 DSO 看来有相同历史，非预见性约束强制其动作一致。

这允许研究者在离线评估器中使用真实状态验证模型，同时不把真实状态泄漏给在线算法。若未来建立了可信的先验和观测概率，可再考虑将信息历史压缩为 belief state/POMDP。

### 5.2 REJECT 的解释边界

在固定 Provider、合同数量 \(q\)、小时 \(t\) 和未变化状态下，若接受规则确实满足：

\[
ACCEPT\iff \text{physically feasible}(q,s)
\land \lambda\ge\tau^{eff}(q,s),
\]

则 REJECT 可能是物理不可行，也可能是报价低于经济门槛。它不能识别拒绝原因。

若物理可行性不依赖报价，且价格接受规则单调，那么该 REJECT 至少排除同一 \(q,s,t\) 下该价格及更低价格；但不能推断更高价格一定接受，也不能将其解释为已识别 \(\tau^{eff}>\lambda\)。如果模型不保证单调性，则只排除被拒绝的精确报价。跨小时状态变化后，不直接继承价格区间。

### 5.3 Provider 申报不等于物理保证

当前申报用于候选合同生成和可靠性评估，不是绝对履约保证。因此，下界可以把申报能力作为乐观能力域，但必须将“申报可用”与“实际可履约”分开；上界必须通过执行模型和 AC 验证。若申报可靠性风险进入主问题，必须明确执行扰动分布、可靠性估计器及风险约束，不能重复折减同一不确定性。

## 6. 当前问题逐项结论

| 待解决问题 | 文献研究后的结论 | 当前状态 |
|---|---|---|
| 最优值定义 | 沿用24小时模型的期望累计支付，但必须明确场景分布及风险可行性语义 | 部分明确 |
| 隐藏状态 | 先用潜在状态场景树 + DSO 非预见性约束；POMDP/belief 压缩可后续研究 | 方向明确 |
| ACCEPT/REJECT | 按具体报价和单调性假设建模；REJECT 不等于纯经济拒绝 | 规则需审计 |
| 日级下界 | W&S/信息松弛 + 物理/AC 外部松弛 + 有效不等式 | 候选方法明确 |
| 日级上界 | 完整可执行非预见策略；需补救/备用或明确机会约束 | 关键 OPEN |
| AC 验证 | 外部松弛构造 LB，精确 AC 验证构造 UB；不可行样本不自动产生全局割 | 方向明确 |
| Query | 有先验用 VoI；无先验可研究分支界改善启发式，但不能称期望最优 | OPEN |
| Award | 当前支付 + 执行后剩余时域策略价值界；LB 剪枝、UB 更新 | 方向明确 |
| 停止 | 同口径日级 GAP + 可行策略上界；逐小时 GAP 不能替代日级 GAP | OPEN |
| 计算规模 | 场景树可能指数增长，需研究场景缩减、条件采样、松弛和近似价值函数 | OPEN |

## 7. 建议的研究推进顺序

1. **冻结随机问题语义：**确认 \((\omega,\theta)\) 的场景生成/分布、在线可用先验，以及需求/AC 可行性是全场景还是概率约束。
2. **建立小规模24小时场景树：**显式区分潜在真实状态、DSO 可见观测、Query 和 Award；添加非预见性约束。
3. **先构造理论下界：**W&S/信息松弛，并证明可行域包含关系；再加入 BESS/CL/EV 跨期有效约束和 AC 外部松弛。
4. **解决严格上界：**设计可执行的非预见策略，并检查所有可能反馈分支是否有可行补救。没有补救或概率可行性定义时，不能宣称严格日级 UB。
5. **在同一价值界上定义 Query/Award：**有先验时研究 VoI；无先验时研究分支界改善启发式；授标按实际执行量更新资源状态。
6. **推导日级停止条件与计算方法：**保证 GAP 的两端针对同一问题，再比较场景树、信息松弛、滚动前瞻和近似策略。
7. **作者确认数学模型可行后，才进入 MATLAB 代码阶段。**

**本记录不确认 Bellman/POMDP 为最终算法，不确认 Strong Branching 为最终 Query 算法，也不确认任何上界已能在线计算。确认的是：统一日级策略价值界是后续理论推导的对象；同一对界必须兼顾最优性评价与 Query/Award 决策。**


## 8. 同一组界如何直接比较 Query 与 Award（统一动作价值接口）

为避免再次形成两个互不关联的评分函数，建议在同一信息历史 (h) 下，对所有候选动作定义动作条件价值区间：

\[
\underline Q(h,a)\le Q^*(h,a)\le\overline Q(h,a).
\]

其中动作集合包含两类：

### 8.1 Query 动作

对候选合同 (c)，询价不产生授标支付、不改变物理状态，只产生反馈 (y\in\{ACCEPT,REJECT\}) 并更新可观察历史：

\[
Q^*(h,\operatorname{Query}(c))
=
\sum_y \Pr(y\mid h,c)\,V^*(h\oplus y).
\]

该式需要明确的条件反馈概率模型。若 DSO 没有可用的接受概率先验，就不能计算期望 Query Value；此时只能保留两个反馈分支的价值区间，并研究分支最坏情况或 Strong-Branching-inspired 的查询排序启发式。

### 8.2 Award 动作

对已 ACCEPT 合同组合 (A)，授标动作产生当期支付，并在执行后改变资源状态：

\[
Q^*(h,\operatorname{Award}(A))
=
P_t(A)+
\mathbb E\left[V^*(h',s_{t+1})\mid h,A\right].
\]

其中状态必须依据实际执行量和执行扰动更新，而不是直接使用授标量替代实际交付量。

### 8.3 同一组界如何作出选择

对 Query 与 Award 分别构造动作价值区间。如果：

\[
\overline Q(h,\operatorname{Query}(c))
<
\underline Q(h,\operatorname{Award}(A)),
\]

则在两个区间有效且目标口径相同的条件下，Query 的最坏可能成本仍低于当前 Award 的最好可能成本，说明继续询价有理论依据。反之，若：

\[
\overline Q(h,\operatorname{Award}(A))
<
\underline Q(h,\operatorname{Query}(c)),
\]

则可以证明当前 Award 更优。若区间重叠，则现有信息/界不足以区分两者，需要继续询价、加强上下界或采用经作者确认的近似规则。

这使 Query 和 Award 使用同一个剩余支付价值对象，而不是把二者变成两个不同的目标函数。该动作价值接口是研究定义，不意味着现在已经选择 Bellman 递推或 POMDP 求解器作为最终算法。

**附加前提：**若询价本身没有费用、时间限制或其他资源消耗，且所有有限报价机会最终都会被穷举，则 Query 顺序只影响达到停止 GAP 所需的查询/计算效率，不改变穷举后的可用合同集合。因此需要将 Query 的主要算法价值表述为“更少询价/计算达到既定日级 GAP”，而不能在无查询成本模型时声称它必然降低完全穷举后的最优支付。
