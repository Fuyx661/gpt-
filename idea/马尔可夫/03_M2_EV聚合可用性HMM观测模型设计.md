# M2：EV 聚合可用性隐藏状态与 HMM 观测模型设计

**日期：2026-12-02**  
**状态：方法设计完成；HMM 原型是否实施为 OPEN。**  
**当前主规范：**[24小时有限时域价值驱动合同模型](../../research/TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md)。  
**信息边界：**[Information Structure & Decision Timeline](../../research/TSG_INFORMATION_STRUCTURE_AND_DECISION_TIMELINE.md)。  
**服务产品与履约记录：**[Stage 2.3 Baseline-based Declaration & Reliability Model](../../research/TSG_STAGE_2_3_BASELINE_BASED_DECLARATION_AND_RELIABILITY_MODEL.md)。  
**前置审计：**[M1 三类资源 Markov 状态充分性审计](02_M1_三类资源Markov状态充分性审计.md)。

> 本文件设计 DSO 如何仅利用合法聚合观测估计 EV Aggregator 的隐藏可用性模式。它不改变 Provider 逐车物理模型、申报+DSO设计合同+ACCEPT/REJECT 机制或24小时主目标；不表示 HMM 已进入主算法或 MATLAB 已实现。

## 1. M2 结论

**建议研究一个三状态、时变转移、动作条件化观测的 EV 聚合可用性 HMM。**

HMM 只负责估计 DSO 看不见的聚合运行模式，并预测特定合同数量下的交付分布。它不负责：
- 还原逐车 SOC、连接时间或离站任务；
- 替代 Provider 端逐车物理可行性检查；
- 判断 ACCEPT/REJECT 的经济原因；
- 单独决定授标或直接保证合同履约；
- 自动把逐小时可靠性转化为全天安全保证。

**关键判断：**现有文献已经使用 HMM/Markov 状态模型描述 EV 运行模式，也已有本地柔性市场研究用历史履约样本和概率约束处理可用性。因此，HMM 本身不是本研究的创新。值得检验的是：在 DSO 只能看到 Baseline、聚合申报和执行后计量的条件下，动作条件化的隐藏状态估计能否改善有限反馈合同发现与授标。

## 2. 文献审查与对当前研究的启示

| 文献 | 已做工作 | 对本研究的启示与边界 |
|---|---|---|
| Zhao et al. (2026), *The secondary frequency control framework with electric vehicles based on integral event-triggered observers: A state space model approach*, Expert Systems with Applications 315, 131555. DOI: [10.1016/j.eswa.2026.131555](https://doi.org/10.1016/j.eswa.2026.131555) | 用 HMM 建立包含七种充放电模式的 EV 聚合状态空间模型，并用事件触发观测器估计 EV 状态概率。 | 证明 HMM 可用于 EV 聚合隐藏模式估计；但其目标是二次调频，训练数据与状态可见性假设不同，不能直接照搬七状态结构。 |
| Wang et al. (2020), *State Space Model of Aggregated Electric Vehicles for Frequency Regulation*, IEEE Transactions on Smart Grid 11(2), 981–994. DOI: [10.1109/TSG.2019.2929052](https://doi.org/10.1109/TSG.2019.2929052) | 将 EV 连接状态和 SOC 状态聚合为状态空间模型，使用 Markov 状态转移预测聚合状态及调节能力。 | 支持聚合状态与转移建模；研究目标是频率调节，不是 DSO 通过市场申报和履约记录进行隐状态估计。 |
| Iversen, Morales and Madsen (2014), *Optimal charging of an electric vehicle using a Markov decision process*, Applied Energy 123, 1–12. DOI: [10.1016/j.apenergy.2014.02.003](https://doi.org/10.1016/j.apenergy.2014.02.003) | 用时变隐藏 Markov 车辆使用模型描述驾驶/停车与行程持续时间，再用于 EV 充电决策。 | EV 接入和离站具有明显时段性；转移矩阵不宜默认全天固定。其后续 MDP 决策不是本研究当前已采用的方法。 |
| Jenkins and Kockar (2022), *Electric vehicle aggregation model: A probabilistic approach in representing flexibility*, Electric Power Systems Research 213, 108484. DOI: [10.1016/j.epsr.2022.108484](https://doi.org/10.1016/j.epsr.2022.108484) | 使用 Monte Carlo Markov Chain（MCMC）生成车辆行驶和充电行为，分析异质车队的聚合能量空间。 | 可借鉴异质车队和行为因素建模；MCMC 是 Monte Carlo Markov Chain，不等于 Hidden Markov Model，不能混为一谈。 |
| Essayeh, Savelli and Morstyn (2025), *Optimising flexibility procurement in local flexibility markets under stochastic availability of participants*, Sustainable Energy, Grids and Networks 44, 102061. DOI: [10.1016/j.segan.2025.102061](https://doi.org/10.1016/j.segan.2025.102061) | 根据历史履约/试验调用数据估计可用柔性分布，并通过 DSO 层面的机会约束协调成本与可靠性。 | 是本研究更直接的采购基准。其方法不依赖 HMM；本研究必须证明 HMM 相比历史经验分布有增量价值，而不能只与无可靠性方法比较。 |

**文献审查结论：**已有工作分别覆盖 EV 隐藏状态建模、时变出行 Markov 模型、聚合柔性概率建模和本地市场可靠性采购。当前尚不能据此声称“首次把 HMM 用于 EV 柔性采购”。本研究的可检验差异只能落在 DSO 的有限信息边界、申报/执行观测机制，以及 HMM 输出如何服务于 Query/Award 价值评价。

## 3. 隐藏状态究竟代表什么

### 3.1 不把 SOC 当作 HMM 状态

Provider 端继续保存逐车真实状态：

\[
s_{v,t}^{EV}=(c_{v,t},e_{v,t},r_{v,t},e_v^{req}),
\]

分别表示连接状态、当前电量、剩余连接时间和离站目标。该状态用于真实物理约束和执行后重排充电任务。DSO 不获得这些逐车数据。

DSO 端的隐藏状态定义为**EV 聚合可用性运行模式**：

\[
Z_{i,t}^{EV}\in\{L,M,H\},
\]

其中：
- \(L\)：低可用性模式——当前连接车辆、可调整充电功率或离站能量余量总体较少；
- \(M\)：中可用性模式；
- \(H\)：高可用性模式——当前车队有较充足的可调整充电空间。

这些名称描述的是聚合交付能力，不是车辆的驾驶/充电七模式，也不是对每辆车 SOC 的分类。

### 3.2 用 Provider 端真值定义隐藏模式

在离线仿真器中，对每个小时计算实际外生条件下可交付的最大向上柔性：

\[
F_{i,t}^{max,exec}
=
\max_{\{q_{v,t}\}}
\sum_{v\in\mathcal V_{i,t}}q_{v,t},
\]

约束必须同时保证：
- 车辆当小时确实处于连接状态；
- 充电功率不低于零、不超过额定上限；
- 车辆电量不超过容量；
- 当小时削减后，剩余连接窗口仍存在满足离站目标的可行充电安排；
- 聚合服务上界和当前产品定义得到满足。

定义归一化隐藏能力：

\[
\rho_{i,t}^{EV}
=
\frac{F_{i,t}^{max,exec}}{Q_i^{reg}},
\qquad 0\le\rho_{i,t}^{EV}\le1.
\]

在训练集内，对 \(\rho^{EV}\) 的经验分布确定两个阈值 \(c_1,c_2\)，并在验证/测试阶段固定：

\[
Z_{i,t}^{EV}=
\begin{cases}
L,&\rho_{i,t}^{EV}\le c_1,\\
M,&c_1<\rho_{i,t}^{EV}\le c_2,\\
H,&\rho_{i,t}^{EV}>c_2.
\end{cases}
\]

初始原型建议采用训练样本的三分位阈值，目的是避免人为指定 kW 阈值；这只是状态标签构造方法，不是已确认的市场标准。还须比较2、3、4个状态，并检查状态的持续性、可区分性和预测效果。如果三状态没有稳定的物理含义或不能改善预测，应减少状态数或放弃 HMM。

\(F^{max,exec}\)、\(\rho^{EV}\) 和 \(Z^{EV}\) 只供离线仿真器生成训练标签与评价真值，绝不能进入在线 DSO 输入。

## 4. DSO 可以使用的观测量

按当前方案 C，DSO 在每小时 Gate Closure 前能观察到聚合 Baseline P/Q 和申报柔性；执行后才获得实际 PCC 计量。

### 4.1 执行前观测

\[
o_{i,t}^{pre}
=
\left[
\frac{\bar Q_{i,t}^{decl}}{Q_i^{reg}},
\frac{-P_{i,t}^{base,inj}}{Q_i^{reg}},
\frac{Q_{i,t}^{base,inj}}{Q_i^{reg}}
\right].
\]

其中：
- \(\bar Q_{i,t}^{decl}\)：Provider 提交的当小时聚合向上柔性申报；
- \(P_{i,t}^{base,inj},Q_{i,t}^{base,inj}\)：Provider 提交并冻结的聚合 PCC Baseline P/Q；
- \(Q_i^{reg}\)：公开登记服务功率上界。

这些是聚合接口观测，不是私有状态真值。申报可能有预测误差或策略性偏差；Baseline 也可能有误差，因此它们只能作为隐藏模式的有噪声观测，不能当作 \(F^{max,exec}\) 的精确测量。

### 4.2 执行后观测

仅在当小时有正授标、实际执行且计量有效时，构造：

\[
r_{i,t}^{contract}
=
\frac{d_{i,t}^{credit}}{q_{i,t}^{award}}
\in[0,1],
\]

并记录动作强度：

\[
\gamma_{i,t}
=
\frac{q_{i,t}^{award}}{\bar Q_{i,t}^{decl}},
\qquad \bar Q_{i,t}^{decl}>0.
\]

\(r^{contract}\) 是对这一次授标数量的履约结果，不是对全部申报能力的验证。若申报30 kW而只授标10 kW，足额交付10 kW不能证明30 kW全部可交付。

**观测缺失规则：**
- 没有授标：没有履约观测；
- 有授标但技术未决/计量无效：没有有效履约观测；
- REJECT：不产生履约观测；
- 不能把上述情形填成 \(r=0\)。

### 4.3 必须隔离的 ACCEPT/REJECT

ACCEPT/REJECT 不进入第一版物理 HMM 的观测向量。原因是：

\[
REJECT
\Leftarrow
\{\text{物理不可履约}\}
\quad\text{或}\quad
\{\text{报价低于私有经济门槛}\}.
\]

它同时受合同数量、报价、私有成本和物理状态影响。若直接用它训练物理 HMM，就会把经济拒绝误学成 EV 不可用。ACCEPT/REJECT 继续进入已选定的综合接受边界学习模块。

## 5. HMM 数学结构

### 5.1 隐藏状态转移：必须条件化上一小时授标动作

初始草案只写时段条件转移：

\[
A_{i,t}(j,k)
=
\Pr(Z_{i,t+1}^{EV}=k\mid Z_{i,t}^{EV}=j,\phi_t).
\]

**这对当前 EV 采购模型并不充分。** 当小时削减充电会把部分充电任务推迟到剩余连接窗口，改变下一小时可用柔性。因此，下一隐藏状态不仅取决于当前模式和小时，还应取决于 DSO 已知的上一小时授标动作：

\[
A_{i,t}(j,k\mid q_{i,t}^{award},\phi_t)
=
\Pr(Z_{i,t+1}^{EV}=k\mid
Z_{i,t}^{EV}=j,q_{i,t}^{award},\phi_t).
\]

这里的转移核须对 Provider 内部逐车充电重排、实际执行偏差和未观测到离站扰动进行边缘化。若真实下一状态还依赖未纳入的历史任务或先前执行量，则必须扩充隐藏状态或输入上下文，不能沿用不完整的一阶转移模型。

\(\phi_t\) 至少包含小时位置；数据足够时可加入工作日/周末类别。由于 EV 到离站具有日内规律，**不建议直接假设全天使用一个固定转移矩阵**。

为避免每个小时单独估计一套矩阵导致参数过多，可使用低维时变、动作条件化转移模型，例如：

\[
A_{i,t}(j,k\mid q,\phi_t)
=
\operatorname{softmax}_k
\left(\beta_{jk}^{\top}\psi(q,\phi_t)\right),
\]

其中 \(\psi(q,\phi_t)\) 是由授标强度、小时正余弦项和工作日标记组成的特征。该形式只是候选参数化方案，必须通过训练/验证数据决定，不是已冻结模型。

**状态抽象充分性检查：**L/M/H 是由真实最大可交付柔性分箱得到的粗粒度状态。同一档位内可能包含不同的车辆连接数、离站时间和剩余能量任务；若这些差异会导致不同的下一状态分布，则三状态聚合不满足 Markov 充分性。后续 R2 必须检查状态持续性、转移稳定性及近似 lumpability。若不通过，应增加必要状态特征/细化状态，或放弃 HMM，不得只靠调整转移矩阵拟合。

若数据表明模式持续时间明显不符合 HMM 的几何停留时间假设，再比较 Hidden Semi-Markov Model（HSMM）；不在第一版同时堆叠 HMM、HSMM 和 POMDP。

### 5.2 观测模型：必须考虑动作条件化

执行前申报与 Baseline 的观测似然：

\[
f_{pre}(o_{i,t}^{pre}\mid Z_{i,t}^{EV}=k,\phi_t).
\]

执行后履约观测的似然：

\[
f_{del}(r_{i,t}^{contract}\mid
Z_{i,t}^{EV}=k,\gamma_{i,t},
\bar Q_{i,t}^{decl}/Q_i^{reg},\phi_t,m_{i,t}),
\]

其中 \(m_{i,t}\) 表示计量质量/有效性标记。履约观测分布必须条件化于授标强度 \(\gamma\)，否则低数量合同的足额交付会被错误地解释为高可用性，无法区分不同隐藏模式。

履约比例存在0和1边界。候选 emission 可以使用零/一膨胀 Beta 分布，或按训练样本使用经验分布；不能未经检验直接假设普通高斯分布。执行前 Baseline/申报的 emission 也应根据训练数据选择适当分布。

**基线误差和计量噪声：**观测到的履约比例同时受到真实 EV 可用性、Provider 执行、Baseline 误差和计量误差影响。离线仿真必须分别保存这些来源。在线 HMM 只能使用合法计量及质量标记；若计量质量不合格则跳过履约观测，若 Baseline 误差显著则在 emission 不确定性中反映，不能把全部欠交付都归因于 EV 不可用。

### 5.3 逐小时过滤

令 \(\alpha_{i,t-1}(j)\) 是上一小时执行后对隐藏状态的后验概率。首先预测当前状态：

\[
\alpha_{i,t|t-1}^{-}(k)
=
\sum_j A_{i,t-1}(j,k)\alpha_{i,t-1}(j).
\]

收到当小时 Baseline 和申报后，更新执行前后验：

\[
\alpha_{i,t}^{pre}(k)
=
\frac{
f_{pre}(o_{i,t}^{pre}\mid Z_{i,t}=k,\phi_t)
\alpha_{i,t|t-1}^{-}(k)
}{
\sum_{\ell}
f_{pre}(o_{i,t}^{pre}\mid Z_{i,t}=\ell,\phi_t)
\alpha_{i,t|t-1}^{-}(\ell)
}.
\]

若当小时有有效授标和计量，再用实际履约比例更新：

\[
\alpha_{i,t}^{post}(k)
\propto
f_{del}(r_{i,t}^{contract}\mid
Z_{i,t}=k,\gamma_{i,t},o_{i,t}^{pre},m_{i,t})
\alpha_{i,t}^{pre}(k).
\]

若没有有效履约观测，则：

\[
\alpha_{i,t}^{post}(k)=\alpha_{i,t}^{pre}(k).
\]

这样既遵守“先申报、再询价/授标、后执行计量”的因果时序，也避免把未授标或 REJECT 当成零交付。

## 6. HMM 如何服务于合同评价

对 DSO 设计的候选合同数量 \(q\)，在当前申报和隐藏状态后验下，预测可交付量分布：

\[
\Pr(D_{i,t}^{credit}\ge q\mid
\mathcal I_{i,t}^{pre},q)
=
\sum_k\alpha_{i,t}^{pre}(k)
\Pr(D_{i,t}^{credit}\ge q\mid
Z_{i,t}^{EV}=k,q,o_{i,t}^{pre}).
\]

也可得到期望认可交付：

\[
\widehat D_{i,t}(q)
=
\sum_k\alpha_{i,t}^{pre}(k)
\mathbb E[D_{i,t}^{credit}\mid
Z_{i,t}^{EV}=k,q,o_{i,t}^{pre}].
\]

这两个量是 HMM 输出接口，可供未来 Award Value / Query Value 评估合同的可靠交付贡献。它们不是硬容量保证，也不自动规定必须采用机会约束。

**当前建议：**先把预测分布作为独立、可检验的可靠性输出；只有在校准通过后，才研究如何进入联合 Query/Award 价值函数。支付结算、欠交付责任和日级风险预算仍由主规范的 OPEN 项管理。

## 7. 训练数据与可复现性

### 7.1 当前合成数据不足以支持正式 HMM 结论

R2 历史开发数据采用每个 EV Aggregator 6 个会话、早/中/晚三组、停留4–6小时和20个随机种子。这可用于物理模型和算法接口的开发测试，但不足以证明隐藏模式转移矩阵和观测分布已获得可靠校准。重复同一合成日内结构不能代替独立运行日和多样化到离站行为。

因此：
- 现有20个种子只作为 smoke test / 初步可行性检查；
- 不直接用其训练后声称 HMM 已具备泛化能力；
- 增加独立日期、不同到离站分布、工作日/周末和不同车队规模；
- 训练/验证/测试按完整日期或随机种子分组，禁止随机拆分小时造成时间泄漏。

不预先指定一个没有依据的固定训练样本数。通过转移概率置信区间、状态占比、观测分布稳定性和测试集预测表现判断数据量是否足够。

### 7.2 可用真实数据：ACN-Data

[ACN-Data 官方数据集](https://ev.caltech.edu/dataset)提供单次充电会话记录，包括：
- connectionTime、disconnectTime、doneChargingTime；
- kWhDelivered；
- chargingCurrent、pilotSignal 时间序列；
- 部分用户提供的 requestedDeparture、kWhRequested、minutesAvailable。

数据来自 Caltech、JPL 和 Office 1 等充电站点，可用于校准到站、离站、停留时间、充电功率和交付能量分布。

**数据限制：**ACN-Data 不直接提供每辆车的真实电池容量、真实 SOC 或完整下一次出行能量。因此不能仅凭该数据声称获得真实逐车 SOC 或真实最大柔性。需要把缺失的电池容量、初始 SOC 和离站能量需求作为有来源说明的仿真假设，并与真实观测字段分开保存。

### 7.3 推荐数据生成流程

1. 从 ACN-Data 提取会话到站/离站、停留时长、交付电量及充电功率分布；统一站点本地时区。
2. 按日期、工作日/周末和站点构造多日 EV 会话样本；不把不同站点数据未经检验直接混合。
3. 对缺失的电池容量、初始 SOC 和离站需求采用独立登记的仿真假设/场景范围。
4. Provider-side 仿真器保留逐车隐藏状态，并计算 \(F^{max,exec}\)、\(\rho^{EV}\) 和隐藏模式标签。
5. DSO-side 数据只导出 Baseline P/Q、申报、合同动作、有效计量、履约比例和计量质量标记。
6. 按完整日期/种子划分训练、验证、测试集；在线测试不允许读取 Provider 真值。
7. 训练 HMM 并保存参数、数据版本、随机种子、时间切分和状态标签阈值。

## 8. 对照方法与验收指标

### 8.1 必须比较的估计器

| 方法 | 使用信息 | 作用 |
|---|---|---|
| M0：申报即能力 | 当小时 \(\bar Q^{decl}\) | 申报上界基线，不学习履约 |
| M1：历史滚动均值/分位数 | 过去有效申报、授标和履约记录 | 简单可靠性基线 |
| M2：时段条件经验分布 | 按小时/工作日类型分组的历史交付样本 | 与 HMM 同样利用日内规律的强基线 |
| M3：EV HMM | 合法 Baseline/申报、有效履约、动作强度和时间特征 | 检验隐藏状态是否提供增量预测价值 |
| Oracle：Provider 真值 | Provider 端真实逐车状态及执行可行域 | 仅离线性能上界，不是 DSO 可用算法 |

M2 时段条件经验分布与 Essayeh et al. (2025) 的历史样本/经验分布思路接近，应作为强基线，不能只拿 HMM 与静态申报值比较。

### 8.2 预测层指标

- 实际可交付柔性预测 MAE/RMSE；
- 合同足额交付概率的 Brier Score / Log Loss；
- 预测区间覆盖率和宽度；
- 按合同规模、授标/申报比、小时和工作日类型分组的校准；
- HMM 后验状态与仿真器隐藏状态的一致性（只用于离线诊断，需处理状态标签置换）。

不能只报告 HMM 隐状态分类准确率；采购真正需要的是对不同合同数量的交付预测是否准确且校准。

### 8.3 决策层指标

把 M0–M3 的估计结果接入完全相同的合同评价接口后，比较：
- 全天累计激励支付；
- 实际采购需求满足率和短缺能量；
- 实际 AC 电压可行率；
- 查询次数/有效反馈次数；
- Provider 组合与资源利用情况；
- 算法运行时间。

所有方法必须共享相同随机种子、资源物理模型、申报机制、合同价格域、计量规则和信息权限。不能让 HMM 使用 Oracle 私有状态或测试日未来信息。

### 8.4 关键消融

1. 只用申报 vs 申报+Baseline；
2. 只有执行前观测 vs 加入执行后履约；
3. 固定转移矩阵 vs 时变转移矩阵；
4. 不考虑授标数量的普通 emission vs 动作条件化 emission；
5. 把未授标/无效计量错误记零 vs 正确处理缺失（该项作为实现错误敏感性检查，不作为合理候选方法）；
6. 2/3/4 个隐藏状态；
7. HMM vs 时段条件经验分布。

## 9. 采用 HMM 的判定门槛

只有同时满足以下条件，才建议将 HMM 保留为后续算法模块：

1. 隐藏状态具有稳定、可解释的 EV 聚合可用性含义；
2. 状态转移具有可重复的时间持续性；
3. DSO 合法观测对不同状态有可区分性；
4. 动作条件化后，履约预测在独立测试日仍然校准；
5. 相比时段条件经验分布等强基线，HMM 在预测或采购决策指标上有稳定增益；
6. 增益不是通过泄漏逐车状态、未来数据或未授标零交付样本获得。

若不满足，采用更简单的时段条件经验分布/可靠性估计，不为了使用 HMM 而保留 HMM。

## 10. 当前状态与下一步

**M2 已完成初步方法设计，尚未实现。** 2026-12-02 的架构审计进一步要求转移概率条件化上一小时授标动作，并在 R2 检查 L/M/H 粗粒度状态是否满足 Markov 充分性；在这两项通过前，不得开展正式 HMM 训练。

当前建议冻结为：
- Provider 端继续使用逐车 EV 会话物理模型；
- DSO 端候选隐藏状态为低/中/高三种聚合可用性模式；
- 隐藏状态标签只由训练集 Provider 真值构造；
- 转移矩阵采用时变/协变量条件化形式；
- 执行前观测使用 Baseline P/Q 与柔性申报；
- 执行后观测只使用有效合同履约比例，并条件化于授标数量；
- ACCEPT/REJECT 不进入物理 HMM；
- 无授标、无效计量和技术未决不作为零交付；
- HMM 只输出交付分布供后续价值评价，不直接成为硬约束。

**下一步 M2-Validation：**先用现有合成仿真器做数据可观测性与状态可分辨性检查，再决定是否扩展到 ACN-Data 校准。正式 HMM 训练前必须先验证：在 DSO 仅看到上述观测时，低/中/高隐藏状态能否被可靠地区分。若不可区分，应停止 HMM 路线而不是继续调参。

## 11. 参考文献与数据

1. Zhao, J., Li, X., Wang, C., Zhang, H., & Fan, W. (2026). *The secondary frequency control framework with electric vehicles based on integral event-triggered observers: A state space model approach*. Expert Systems with Applications, 315, 131555. DOI: [10.1016/j.eswa.2026.131555](https://doi.org/10.1016/j.eswa.2026.131555).
2. Wang, D. et al. (2020). *State Space Model of Aggregated Electric Vehicles for Frequency Regulation*. IEEE Transactions on Smart Grid, 11(2), 981–994. DOI: [10.1109/TSG.2019.2929052](https://doi.org/10.1109/TSG.2019.2929052).
3. Iversen, J. E. B., Morales, J. M., & Madsen, H. (2014). *Optimal charging of an electric vehicle using a Markov decision process*. Applied Energy, 123, 1–12. DOI: [10.1016/j.apenergy.2014.02.003](https://doi.org/10.1016/j.apenergy.2014.02.003).
4. Jenkins, M., & Kockar, I. (2022). *Electric vehicle aggregation model: A probabilistic approach in representing flexibility*. Electric Power Systems Research, 213, 108484. DOI: [10.1016/j.epsr.2022.108484](https://doi.org/10.1016/j.epsr.2022.108484).
5. Essayeh, C., Savelli, I., & Morstyn, T. (2025). *Optimising flexibility procurement in local flexibility markets under stochastic availability of participants*. Sustainable Energy, Grids and Networks, 44, 102061. DOI: [10.1016/j.segan.2025.102061](https://doi.org/10.1016/j.segan.2025.102061).
6. Lee, Z. J., Li, T., & Low, S. H. (2019). *ACN-Data: Analysis and Applications of an Open EV Charging Dataset*. Proceedings of the Tenth ACM International Conference on Future Energy Systems, 139–149. DOI: [10.1145/3307772.3328313](https://doi.org/10.1145/3307772.3328313). Dataset: [ACN-Data](https://ev.caltech.edu/dataset).

**M2 状态：方法设计完成；HMM 采用与否仍 OPEN。未修改主模型、Stage 2.3 或 MATLAB 代码。**
