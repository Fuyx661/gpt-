# Stage 2.3：Baseline-based Flexibility Declaration & Reliability Modeling

**日期：2026-12-02｜版本：v1.2（模型设计，未实现）**  
**用户已确认：**采用方案 A——基线式柔性服务产品；沿用方案 C——Provider 每小时申报聚合可用柔性，DSO 根据历史实际履约评价可靠性；DSO 主动设计合同并获得 ACCEPT/REJECT；Query 与 Award 联合研究。  
**关联规范：**[24小时有限时域模型](TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md)、[Information Structure & Decision Timeline](TSG_INFORMATION_STRUCTURE_AND_DECISION_TIMELINE.md)、[Provider 私有成本模型](TSG_Dynamic_Participation_Cost_Model.md)。  
**重要边界：**本文件细化服务产品、基线、申报、计量和可靠性接口，不修改 MATLAB 代码。依据2026-12-07主实验范围决定，当前主实验采用理想化网络假设，不建 AC 潮流、不使用节点电压/线路约束；Baseline Q 和实际 Q 可留档，但不参与当前采购决策。网络感知与 AC 验证延期至[实验完成后的扩展方向](../idea/实验完成后的扩展方向.md)。可靠性估计器、执行扰动分布、结算和日级风险约束仍为 OPEN。

## 1. Stage 2.3 目标与当前决定

本阶段要回答：Provider 以什么参考计划申报柔性，DSO 如何观察和验证实际交付，如何从历史执行数据评价申报/履约可靠性，同时不获取 Provider 的内部真实状态和私有成本。

### 1.1 已确认的服务产品

采用**基线式、单方向向上有功柔性产品**。在每个1小时采购时段，Provider 承诺相对于事前确定的无本地柔性调用参考计划（Baseline）增加一定的并网点净有功注入，或等价地减少从配电网吸收的有功功率。

- 交付时段：每小时一个独立产品，$\Delta t=1$ h。
- 合同数量：$q_{ij,t}$，单位 kW；合同能量 $E_{ij,t}=q_{ij,t}\Delta t$，单位 kWh。
- 方向：仅向上柔性；向下柔性、无功辅助服务和多小时连续产品不在当前 Stage 2.3 范围。
- Baseline：无本次 DSO 柔性调用时，资源/聚合商预计遵循的运行计划。
- 申报：Provider 报告相对于 Baseline 可提供的最大1小时向上柔性功率。
- 实际交付：按事前冻结的 Baseline 与执行后并网点计量功率计算。

本产品定义不意味着基线误差、策略性申报或履约风险已解决。

### 1.3 合同由谁设计、如何响应（2026-12-01 作者确认）

采用“Provider 申报 + DSO 设计合同”的交互方式：
1. Provider 先提交当小时聚合 Baseline P/Q 与聚合向上柔性申报量。
2. DSO 结合登记服务上界、申报值和历史实际履约记录，生成候选合同数量，并决定具体合同数量 \(q_{ij,t}\) 与激励报价 \(\lambda_{ij,t}\)。
3. DSO 选择询价对象并发出具体合同报价；Provider 根据私有真实状态、履约成本和最低净收益要求返回 ACCEPT/REJECT。
4. 有效 ACCEPT 锁定当期报价并进入候选授标集合，但不意味着该合同自动授标；DSO 从已接受合同中优化选择最终组合。
5. 最终授标并执行后，按冻结 Baseline 和实际计量记录履约；历史实际交付用于后续可靠性评价。

这以“DSO 设计合同、Provider 接受/拒绝”为主，吸收 Provider 主动申报聚合可用能力的信息；不是 Provider 主动提交完整价格报价表。申报可靠性采用方案 C：既不是无条件保证，也不是仅供参考。申报偏差、可靠性估计器、风险约束、欠交付结算与责任分配仍 OPEN。

### 1.2 当前研究的信息边界

DSO 在当小时询价前获得：
1. Provider 身份、类型、节点、公开额定参数和登记服务功率上界；
2. Provider 提交的聚合 Baseline 有功/无功功率 $P_{i,t}^{base},Q_{i,t}^{base}$；
3. Provider 提交的聚合向上柔性能力 $\bar Q_{i,t}^{decl}$；
4. 截至当时可用的历史申报、授标、计量和履约记录；
5. 负荷/DG预测和 FNA 需求。

DSO 不获得初始或实时 BESS SOC、CL 生产/剩余预算、EV 逐车 SOC/到离站任务、内部调度、真实可履约能力、私有成本，也不接收由这些私有状态汇总的初始状态摘要。Provider 根据内部模型生成每小时 Baseline 与柔性申报；DSO 仅获得聚合接口值。申报不是状态披露或履约保证。聚合计量不能恢复绝对 SOC、CL 剩余预算或 EV 逐车任务。

## 2. 统一功率符号和交付定义

统一采用**净有功注入配电网为正**的符号约定。对 Provider $i$：

- $P_{i,t}^{base,inj}$：无本次柔性调用时的并网点基线净注入功率；
- $P_{i,t}^{act,inj}$：执行后的并网点实际净注入功率；
- $\overline P$：该1小时的时间平均功率。

原始计量偏差：
$$
d_{i,t}^{raw}=
\left[\overline P_{i,t}^{act,inj}
-\overline P_{i,t}^{base,inj}\right]_+,
\qquad [x]_+=\max(0,x).
$$

合同授标功率：
$$
q_{i,t}^{award}=\sum_j q_{ij,t}x_{ij,t}.
$$

合同认可交付量（用于履约/结算口径的候选定义）：
$$
d_{i,t}^{credit}=\min\{q_{i,t}^{award},d_{i,t}^{raw}\}.
$$

当 $q_{i,t}^{award}>0$ 时：
$$
r_{i,t}^{contract}=
\frac{d_{i,t}^{credit}}{q_{i,t}^{award}}\in[0,1].
$$

**必须分开两种用途：**
- 当前主实验仅使用实际有功计量偏差计算合同认可交付量 $d^{credit}$；无功计量不进入主实验交付或采购判定。
- 合同履约评价/结算使用 $d^{credit}$，具体超交付奖励、欠交付折减和惩罚规则尚未冻结。
- $d^{raw}$ 是计量偏差，不自动等于无测量误差的真实因果响应；Baseline 预测误差也可能进入该偏差。

## 3. Baseline 方法：Nominal Forecast-based Baseline

### 3.1 文献依据与选择

当前主模型建议采用**名义预测基线（nominal forecast-based baseline）**，不以简单历史平均作为第一版主方法。

- Ottesen, Haug and Nygård (2020), *A Framework for Offering Short-Term Demand-Side Flexibility to a Flexibility Marketplace*, Energies 13(14), 3612, DOI: [10.3390/en13143612](https://doi.org/10.3390/en13143612)。提出 Baseline 由无柔性调用预测、过去调用的 shift effects 和内部柔性使用计划构成；以 EV 充电转移和 BESS 充放电计划举例，并采用滚动更新。
- Essayeh, Savelli and Morstyn (2025), *Optimising flexibility procurement in local flexibility markets under stochastic availability of participants*, Sustainable Energy, Grids and Networks 44, 102061, DOI: [10.1016/j.segan.2025.102061](https://doi.org/10.1016/j.segan.2025.102061)。使用名义 Baseline，由 FSP 计算并提交给 DSO；用历史申报与交付记录评价可靠性，并建议对新资源进行试验性调用和数据审计。
- Lind et al. (2024), *Baseline methods for distributed flexibility in power systems considering resource, market, and product characteristics*, Utilities Policy 86, 101688, DOI: [10.1016/j.jup.2023.101688](https://doi.org/10.1016/j.jup.2023.101688)。指出 Baseline 方法应根据资源、产品、市场时序、数据可用性、计算责任和完整性选择，不存在通用最优方法。
- Ziras, Heinrich and Bindner (2021), *Why baselines are not suited for local flexibility markets*, Renewable and Sustainable Energy Reviews, DOI: [10.1016/j.rser.2020.110357](https://doi.org/10.1016/j.rser.2020.110357)。指出基线式产品存在透明度、操纵和持续 DER 调度兼容性问题；因此当前采用 Baseline 必须明确其适用边界与审计规则。

### 3.2 Baseline 生成接口

推荐 Provider 在其本地资源管理模型中生成 Baseline，并向 DSO 提交**聚合并网点** $P/Q$，而不是暴露设备级计划或状态。当前采购只使用有功基线；无功基线作为辅助记录，为后续网络扩展保留。

统一表达（各项采用相同净注入符号）：
$$
P_{i,t}^{base}=
\widehat P_{i,t}^{no\ flex}
+S_{i,t}^{past}
+P_{i,t}^{internal}.
$$

其中：
- $\widehat P_{i,t}^{no\ flex}$：没有本地柔性调用时的原始功率预测；
- $S_{i,t}^{past}$：此前柔性激活造成的能量转移、恢复或反弹影响；
- $P_{i,t}^{internal}$：Provider 在本地市场调用前已安排的内部运行计划。

$Q_{i,t}^{base}$ 由相应设备模型、已登记功率因数或允许的无功模型得到；当前资源模型中 BESS 不提供可控无功，CL/EV 按登记 PF 建模。DSO 获得聚合 P/Q，不获得内部设备级组成；当前主实验的采购算法不使用 Q。

**生成时点与冻结：**
1. Provider 在当小时询价/报价前，使用当时可用的私有状态和预测生成当前小时 Baseline。
2. Baseline 和申报能力随同一版本号/时间戳提交；Gate Closure 后冻结当前小时 Baseline。
3. DSO 看到报价或授标结果后，Provider 不得追溯修改当前小时 Baseline。
4. 当前小时执行完成后，Provider 根据实际状态、先前调用的 shift effects 和新预测，重新生成下一小时 Baseline。
5. 未来小时的 Baseline 若提前提交，只能标记为 provisional forecast；每小时滚动更新，不得把未来实际状态泄漏给 DSO。

**仿真实现建议：**Baseline 由 Provider-side 物理仿真器计算，但 DSO-side 算法只接收聚合 P/Q 输出。离线评估器可保存真实 no-call counterfactual baseline，用于评估 Baseline 误差；该真值不能进入在线 DSO 决策。

### 3.3 Baseline 防操纵与误差

- Baseline 生成算法、预测窗口、输入来源和版本在实验前固定；不允许针对某个报价或授标结果事后调高/调低。
- 保存每小时申报 Baseline、冻结时间戳、实际 P/Q、历史无调用计量和预测版本。
- 通过无调用时段或独立试验日对 Baseline 做事后审计；模拟环境中额外比较 DSO 可见 Baseline 与隐藏的真实 no-call counterfactual。
- 记录 Baseline error，不能把它全部算成 Provider 交付失败，也不能忽略它对计量和结算的影响。
- 参考 DOE/FERC, *Measurement and Verification for Demand Response* (2013)：基线测量服务于结算与项目影响评估，二者目的不同；计量误差会影响付款和响应预测。报告链接：[DOE/FERC M&V report](https://www.energy.gov/documents/napdr-mvpdf)。

离线仿真评价可定义：
$$
e_{i,t}^{base}=P_{i,t}^{base,decl}-P_{i,t}^{base,true},
$$
其中 $P^{base,true}$ 是模拟器隐藏的 no-call counterfactual，仅用于评估 Baseline 质量，不供 DSO 在线使用。

## 4. 三类资源如何映射到统一 Baseline 产品

内部物理模型仍使用各资源原有正值负荷/充电/放电变量；进入 DSO 接口时统一转换为净注入为正。

### 4.1 BESS

当前模型：基线充电计划 $p_{i,t}^{ch,0}$，基线放电为零；合同柔性 $q_{i,t}^{B}$ 表示额外放电。若以净注入为正：
$$
P_{i,t}^{base,inj}=-p_{i,t}^{ch,0},
\qquad
P_{i,t}^{act,inj}=-p_{i,t}^{ch,0}+q_{i,t}^{B}.
$$
因此在当前适用范围内 $d_{i,t}^{raw}=q_{i,t}^{B}$（忽略测量误差）。

SOC 按主模型更新：
$$
SOC_{i,t+1}=SOC_{i,t}
+\frac{\eta_i^{ch}p_{i,t}^{ch,0}\Delta t}{E_i^{bat}}
-\frac{q_{i,t}^{B}\Delta t}{\eta_i^{dis}E_i^{bat}}.
$$

**边界：**当前主模型把 BESS 向上柔性定义为额外放电；基线充电时暂不提供额外放电。减少基线充电本身也可能形成向上柔性，但当前变量/约束尚未纳入，不能悄悄计入申报能力；是否扩展为独立动作留作后续模型审查。

### 4.2 CL

令 $b_{i,t}^{0}$ 为生产 Baseline，$q_{i,t}^{CL}$ 为削减量：
$$
P_{i,t}^{base,inj}=-b_{i,t}^{0},\qquad
P_{i,t}^{act,inj}=-(b_{i,t}^{0}-q_{i,t}^{CL}).
$$
所以：
$$
d_{i,t}^{raw}=q_{i,t}^{CL}
$$
（理想计量下）。

申报物理上界由现有模型计算：
$$
Q_{i,t}^{CL,true}\le
\min\left\{
P_i^{service,max},\alpha_i b_{i,t}^{0},B_{i,t}/\Delta t
\right\}.
$$
当前24小时开发假设为削减预算只消耗不恢复，暂不含生产反弹；若引入反弹/工序转移，必须同时修改未来 Baseline 和状态转移。

### 4.3 EV Aggregator

逐车 Baseline 充电功率 $p_{v,t}^{0}$，实际功率：
$$
p_{v,t}^{act}=p_{v,t}^{0}-q_{v,t}.
$$
聚合并网点基线/实际净注入（忽略其他聚合负荷）：
$$
P_{i,t}^{base,inj}=-\sum_v p_{v,t}^{0},\qquad
P_{i,t}^{act,inj}=-\sum_v(p_{v,t}^{0}-q_{v,t}).
$$
因此：
$$
d_{i,t}^{raw}=\sum_v q_{v,t}.
$$

每辆车仍须满足额定功率、容量、连接窗口和离站目标。当前小时削减的充电能量必须通过 Provider 内部重新安排剩余充电计划；下一小时 Baseline 要反映这部分 shift/rebound effect。DSO 只看到聚合 Baseline P/Q，不获得逐车轨迹。当前不建模 V2G。

## 5. Provider 申报能力模型

定义：
- $Q_i^{reg}$：公开登记服务功率上界；
- $Q_{i,t}^{pre}$：Provider 在询价时，根据当前私有状态与当时预测计算的私有可履约能力估计；
- $\bar Q_{i,t}^{decl}$：Provider 提交给 DSO 的申报上限；
- $Q_{i,t,\omega}^{exec}$：执行时在实际外生情景 $\omega$ 下实现的最大可交付能力；
- $q_{ij,t}$：DSO 生成并询价的合同功率。

建议申报定义为 Provider 根据当前私有状态、资源计划和当时可获得预测所形成的**当小时最大1小时向上柔性估计/报价能力**，不是 DSO 测得的真值，也不是无条件保证：
$$
0\le\bar Q_{i,t}^{decl}\le Q_i^{reg}.
$$
候选合同先限制为：
$
0<q_{ij,t}\le \bar Q_{i,t}^{decl}.
$
但不假设 $\bar Q_{i,t}^{decl}=Q_{i,t}^{pre}$，也不将申报值当作严格物理可行性证明。Provider 的接受判断仍使用其私有状态和经济阈值；ACCEPT/REJECT 继续保持二元反馈。

**询价时能力与执行时能力必须分开：**Provider 在询价时依据 $Q_{i,t}^{pre}$ 判断合同是否可接受；执行阶段的实际可交付能力为 $Q_{i,t,\omega}^{exec}$，可能因询价后发生的设备可用性、生产或车辆连接等扰动而低于预估值。简化的执行模型可写为：
$
d_{i,t}^{true}=\min\{q_{i,t}^{award},Q_{i,t,\omega}^{exec}\}.
$
DSO 不直接观察 $Q^{pre}$ 或 $Q^{exec}$，只观察申报、反馈和执行后的聚合计量。如果所有输入和执行均为确定性、且 ACCEPT 后必然足额交付，则 $Q^{exec}=Q^{pre}$，履约率会恒为100%，可靠性学习没有实际作用。因此正式实验必须有物理上可解释的“询价时预测—执行时实现”不确定性，而不是任意乘随机系数。

**不确定性建模要求：**申报与实际交付的差异必须来自可解释、可复现的物理/运行不确定性，而不是任意给申报量乘一个随机系数。
- BESS：设备可用率、逆变器降额或执行故障（如采用，需明确数据/假设来源）。
- CL：生产计划偏差、临时工艺约束或可用削减能力变化。
- EV：到离站时间变化、用户退出、充电设备不可用或实际连接数量变化。
- 预测误差、Baseline 误差与资源实际可用性误差必须分别记录。

如果当前仿真环境的 BESS、CL、EV 全部状态和外生条件都是确定的，且 Provider 接受的合同必然足额执行，则历史履约率将退化为100%；此时方案 C 没有实质作用。正式实验前必须设计并验证合理的执行阶段不确定性。

## 6. 履约数据库与可靠性评价

### 6.1 每次有效执行至少记录

| 字段 | 含义 |
|---|---|
| provider_id / resource_type / bus | Provider 身份、类型和节点 |
| hour / scenario / seed | 时间、场景和随机种子 |
| $P^{base},Q^{base}$ | 冻结的聚合 Baseline |
| $\bar Q^{decl}$ | 当小时申报能力 |
| $q^{award}$ | 授标数量 |
| $\lambda^{award}$ | 锁定报价 |
| $P^{act},Q^{act}$ | 执行后的并网点计量 |
| $d^{raw},d^{credit}$ | 原始计量偏差和合同认可交付 |
| $r^{contract}$ | 合同履约比例 |
| baseline_error | 仅离线可计算的 Baseline 误差 |
| measurement_quality | 计量有效性/缺测标记 |
| observable_conditions | 可观测的外生运行条件 |

未授标、REJECT、技术未决和未发生实际调用的事件不能作为零交付样本；只使用有效、已执行、可计量的正合同事件。

### 6.2 必须区分合同履约与申报能力验证

合同履约：
$$
r_{i,t}^{contract}=
\min\left(1,\frac{d_{i,t}^{credit}}{q_{i,t}^{award}}\right),
\quad q_{i,t}^{award}>0.
$$

申报能力测试：若测试/调用请求为 $q_{i,t}^{test}$，则：
$$
r_{i,t}^{test}=
\min\left(1,\frac{d_{i,t}^{credit}}{q_{i,t}^{test}}\right).
$$

只有当 $q^{test}$ 接近申报能力，或试验明确要求验证申报上限时，才能据此评价申报上限的准确性。若 Provider 申报30 kW但只被授标10 kW，足额交付10 kW只能证明该次10 kW合同履约，不能证明其30 kW申报已验证。

### 6.3 可靠性指标与估计器

第一版建议保留每次事件的连续履约比例，不要只存“成功/失败”标签。可报告：
- 平均履约比例；
- 成功、部分交付、失败事件比例；
- 履约比例经验分布/分位数；
- 有效样本数；
- 申报能力测试覆盖率；
- 按资源类型、合同规模和运行条件分组的校准表现。

Essayeh et al. (2025) 使用历史成功/部分/失败事件评价履约表现，并对新资源开展 trial/simulated events。其文中成功/失败分类阈值（成功约95%以上、失败低于50%）仅是该研究的示例，不应未经论证成为本研究的硬约束。

**建议的实现顺序：**
1. 第一版先用经验记录、均值/分位数和样本数描述可靠性，不假设正态分布。
2. 样本量足够后，再比较滚动窗口、指数加权、Beta-Binomial 或经验场景方法。
3. 若采用类别先验/收缩估计，需说明先验来源，防止6个 Provider 的小样本导致虚假精确。
4. 只有在估计器校准通过后，才将保守分位数或概率模型放入机会约束；不得把历史平均履约率直接称为“保证可用容量”。

履约可靠性不是 ACCEPT 概率，也不是 Provider 的私有接受价格阈值。

### 6.4 冷启动

新 Provider 没有历史记录时：
- 参考 Essayeh et al. (2025)，通过独立 trial/simulated events 建立初始履约记录；
- 仿真中生成与正式评估日独立的历史训练场景；
- 训练日与正式测试日严格分离；
- 不得利用正式测试日未来交付数据预先初始化可靠性；
- 可研究资源类别层级的初始参考，但不能把类别均值伪装成该 Provider 的个体实测可靠性。

## 7. 与有限反馈和24小时采购的衔接

### 7.1 三类信息仍严格分离

| 信息 | 产生方 | DSO 可见性 | 用途 |
|---|---|---|---|
| Baseline P/Q | Provider 本地模型，聚合提交 | 询价前可见 | 有功基线用于交付计量；Q 留档供未来网络扩展 |
| $\bar Q^{decl}$ | Provider 本地模型 | 询价前可见 | 候选合同生成 |
| ACCEPT/REJECT | Provider | 每次询价后可见 | 接受门槛/合同搜索 |
| $P^{act},Q^{act}$ | PCC 计量 | 执行后可见 | 有功用于交付偏差计量；Q 留档，不作当前 AC 验证 |
| 私有 $s,\vartheta,C$ | Provider | 不可见 | 本地可行性与接受判断 |

一次 REJECT 仍可能来自物理或经济原因，不能解释为单纯价格拒绝。历史履约可靠性不能替代价格学习。DSO 只更新合法观测历史，不把累计交付量当作绝对剩余状态，也不将仿真器私有真值输入在线决策。

### 7.2 每小时时序细化

1. Provider 根据内部真实状态和当前预测生成当小时 Nominal Baseline P/Q。
2. Provider 根据同一状态与预测计算并提交当小时 $\bar Q^{decl}$。
3. DSO 锁定聚合 Baseline 与申报，计算预测驱动 FNA 需求，并用过去历史评价可靠性。
4. DSO 在申报域内生成合同并询价；Provider 返回 ACCEPT/REJECT。
5. DSO 从 ACCEPT 合同中选择授标组合；评估锁定支付、服务需求贡献、交付可靠性和未来资源状态，不进行网络潮流验证。
6. Provider 执行；按实际资源状态、外生实现和物理限制得到实际 P/Q。
7. DSO 以冻结 Baseline 计算有功计量偏差；实际 Q 可留档但不用于主实验网络验证；更新履约数据库。
8. Provider 按实际执行更新 BESS SOC、CL 预算、EV 电量/剩余任务，并生成下一小时新 Baseline 和申报。

询价和未授标不改变物理状态。执行后重新生成下一小时 Baseline，不得把未来实际状态提前提供给 DSO。

### 7.3 与全天目标的边界

主目标仍是24小时累计支付。Stage 2.3 不自行决定支付按授标量还是实际交付量计算，也不自行决定欠交付罚则。必须先定义结算规则，才能把履约风险准确纳入经济目标和 Provider 接受阈值。

当前主实验不设置事前或事后 AC 检查。若使用随机交付机会约束，需考虑同一小时不同 Provider 的交付相关性以及跨小时状态相关性；逐小时可靠性不自动等于全天联合可靠性。网络安全验证仅在核心实验完成后的扩展中开展。

## 8. 当前代码模型的一致性检查

依据当前24小时研究定义中的资源物理约束与状态演化要求：
- BESS 已有基线充电计划与额外放电变量；当前不把减少基线充电计为采购柔性。
- CL 已有时变生产 Baseline、削减比例和剩余预算约束；当前24小时预算只消耗不恢复，暂不建反弹。
- EV 已有逐车会话、基线充电与离站能量要求；执行后重排剩余充电任务，未来 Baseline 必须反映已发生的充电削减。
- 当前主实验采用系统级聚合需求，不建立节点功率平衡或网络潮流；Baseline Q、功率因数及无功规则仅作为扩展数据保存，不参与采购算法。
- 柔性产品只结算有功，交付计量基于冻结的有功 Baseline 与实际有功功率偏差。
- 当前合成环境的确定性资源状态不足以自然产生履约不确定性；需新增 forecast/realization 分离的执行场景。

以上是模型接口审计，不代表现有 MATLAB 已实现 Baseline 提交、可靠性数据库或随机部分交付。

## 9. Stage 2.3 实验与验收清单

| 实验 | 目的 | 关键验收 |
|---|---|---|
| E0 Baseline consistency | 无采购时验证参考轨迹 | 无调用下实际运行与 Baseline 的误差可解释、可复现 |
| E1 Product mapping | 三类资源统一成向上有功柔性 | BESS/CL/EV 的功率方向、单位和有功偏差映射正确 |
| E2 Declaration feasibility | 验证申报能力与私有真实可行域 | 申报不超过登记上界；高报/低报可检测；DSO 不读私有真值 |
| E3 Measurement & verification | 检查交付计量与基线误差 | 原始偏差、合同认可交付、隐藏真实响应和 Baseline error 分开记录 |
| E4 Reliability learning | 建立履约数据库与冷启动 | 训练/测试分离；样本数、连续比例、分位数和校准可复现 |
| E5 Dynamic carry-over | 验证前一小时调用改变未来 Baseline | BESS SOC、CL预算、EV补充充电与后续申报一致 |
| E6 Information isolation | 验证 DSO 只读取公开聚合接口 | 改变私有状态而不改变合法观测时，在线 DSO 输入/决策不直接泄漏真值 |
| E7 Ablation | 验证可靠性信息的增量价值 | no-reliability、simple-history、scenario reliability 使用相同资源、价格、场景和信息权限 |

建议报告：
- Baseline MAE/RMSE（离线真实 counterfactual 可用时）；
- 申报与真实可用能力偏差；
- 合同履约比例与短缺能量；
- 可靠性估计校准误差、经验覆盖率和样本数；
- 需求满足率、服务短缺量和资源物理约束违规；
- 全天承诺支付与实际结算支付（规则冻结后）；
- 查询次数、运行时间和失败类型。

## 10. 文献对本研究的具体启发与边界

1. Ottesen et al. (2020)：采用预测基线、过去激活的 shift effects、内部柔性计划；EV 充电削减需要后续补充，BESS 充放电计划构成基线。适用于当前资源级 Baseline 生成与滚动更新。
2. Essayeh et al. (2025)：FSP 提交名义 Baseline，历史申报/交付数据库，冷启动试验，连续更新履约表现，组合层面成本—可靠性权衡。适用于方案 C，但其研究的是中长期 Sustain 合同和随机可用性，不等同于本研究每小时二元询价。
3. Lind et al. (2024)：Baseline 方法需结合资源、产品、市场时序、数据可得性、责任方和完整性选择。支持按 BESS/CL/EV 使用不同内部算法、统一聚合接口。
4. Ziras et al. (2021)：基线操纵、透明度与连续 DER 调度是基线产品的结构性风险。当前必须采用事前冻结、审计和明确适用范围；不能声称 baseline-based 产品没有缺陷。
5. Goldberg and Agnew (2013), *Measurement and Verification for Demand Response*, DOE/FERC National Forum：区分结算 M&V 与项目影响评估，强调基线估计误差会影响付款和响应预测。适用于把基线误差与履约误差分开评价。

## 11. 需要作者继续确认的关键问题

### Q19：Baseline 由谁生成并提交？

**推荐方案（PROVISIONAL）：Provider 根据本地物理状态和 Nominal Forecast 生成 Baseline，并向 DSO 提交聚合 PCC P/Q；DSO 使用事前冻结值，利用无调用历史/独立试验日进行审计。当前采购算法只使用有功量，Q 留档供未来网络扩展。**这与私有状态边界和 Essayeh (2025)、Ottesen (2020) 的处理更一致。

备选是 DSO 使用统一公共预测/计划生成所有 Baseline。该方式更易控制一致性，但如果需要读取资源内部状态，就与当前信息边界冲突；若不读取，则可能无法准确反映 EV 离站任务、BESS SOC 和 CL 生产计划。

### Q20：申报值代表什么？

**推荐方案（PROVISIONAL）：**Provider 对当前小时最大可交付向上柔性的最佳估计/申报值；不是确定保证值，也不预先定义为某个固定置信分位数。DSO 再利用历史履约数据估计其可靠性。若未来改成保守分位数申报，必须避免再次对同一不确定性重复折减。

### Q21：欠交付如何结算？

保留为 OPEN。可比较按授标量支付、按认可交付量支付、以及带部分交付折减/惩罚曲线的方式。Essayeh et al. (2025) 使用欠交付支付折减曲线，但明确指出最优罚则设计超出其研究范围；本研究需根据 Provider 接受机制重新推导，不能直接复制。

### Q22：BESS 基线充电削减是否纳入向上柔性？

当前主模型只把额外放电视为 BESS 采购柔性。减少基线充电在物理上也可能增加净注入，但会改变动作集合、SOC 约束和成本模型；暂不纳入，待代码/模型专项审计后决定。

### Q23：未来24小时 Baseline 如何提供？

当前已确认每小时更新当前申报。未来小时若提前提供，只能是预测轨迹，不能是未来真实状态；DSO 的全天前瞻优化如何利用未来申报分布仍 OPEN。

## 12. Stage 2.3 完成标准

只有在以下事项全部通过后，才能认为 Stage 2.3 的建模和实验接口完成：
1. 方案 A 的向上基线偏差产品、符号、单位和1小时持续能力定义清楚；
2. Baseline 的生成方、冻结时点、更新规则和 DSO 可见聚合字段确定；
3. BESS、CL、EV 的内部可行能力计算映射到同一申报接口；
4. 申报、授标、计量交付、Baseline error 和履约可靠性彼此分离；
5. 冷启动和历史样本训练/测试隔离方案可复现；
6. 至少一个非退化的、有物理解释的执行不确定性机制通过测试；
7. 信息隔离、状态连续性、Baseline 与实际有功计量一致性检查通过；
8. 支付/欠交付规则冻结前，不宣称已完成最终成本—可靠性联合优化。

**本阶段不修改 MATLAB，不将任何候选可靠性公式、分布或罚则标记为已确认算法。**
