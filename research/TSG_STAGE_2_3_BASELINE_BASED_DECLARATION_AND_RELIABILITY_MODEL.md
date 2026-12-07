# Stage 2.3：Baseline-based Flexibility Declaration & Reliability Modeling

**日期：2026-12-02｜版本：v1.3（2026-12-07 备用容量采购修订；模型设计，未实现）**  
**用户已确认：**采用方案 A——基线式柔性服务产品；沿用方案 C——Provider 每小时申报聚合可用柔性，DSO 根据历史实际履约评价可靠性；DSO 主动设计合同并获得 ACCEPT/REJECT；Query 与 Award 联合研究。  
**关联规范：**[24小时有限时域模型](TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md)、[Information Structure & Decision Timeline](TSG_INFORMATION_STRUCTURE_AND_DECISION_TIMELINE.md)、[Provider 私有成本模型](TSG_Dynamic_Participation_Cost_Model.md)、[2026-12-07 备用容量采购决定](2026-12-07_STOCHASTIC_AVAILABILITY_RESERVE_CAPACITY_PROCUREMENT_DECISION.md)。  
**重要边界：**本文件细化服务产品、基线、申报、备用容量、可用性核验和可靠性接口，不修改 MATLAB 代码。2026-12-07 已确认：采用备用容量预订产品，允许按可靠性需要超额预订；对经核验的实际可用备用容量支付，即使未激活也支付；资源状态按实际激活量更新。未激活容量的核验方式、执行扰动分布、激活支付和风险参数仍 OPEN。当前主实验采用理想化网络假设，不建 AC 潮流、不使用节点电压/线路约束；Baseline Q 和实际 Q 可留档，但不参与当前采购决策。网络感知与 AC 验证延期至[实验完成后的扩展方向](../idea/实验完成后的扩展方向.md)。

## 1. Stage 2.3 目标与当前决定

本阶段要回答：Provider 以什么参考计划申报柔性，DSO 如何观察和核验预订备用容量的可用性，如何从历史记录评价 Provider 的可用性/履约表现，同时不获取 Provider 的内部真实状态和私有成本。

### 1.1 已确认的服务产品与结算原则

采用**基线式、单方向向上有功备用容量产品**。每个1小时采购时段，Provider 承诺预留相对于事前 Baseline 的向上有功柔性能力。

- 交付时段：每小时一个独立产品，\(\Delta t=1\) h。
- 合同数量 \(q_{ij,t}\)：预订备用功率，单位 kW；不是已经激活的能量。
- 实际可用容量 \(A_{i,t}^{true,\omega}\)：执行场景下真正能够提供的预订容量部分。
- 经核验可用容量 \(A_{i,t}^{ver,\omega}\)：按合同 M&V 规则认可并用于容量结算的数量。
- 实际激活量 \(z_{i,t}^{\omega}\)：DSO 为满足当期需求实际调用的柔性功率，满足 \(z\le A^{ver}\)，且 \(A^{ver}\le A^{true}\)。
- 方向：仅向上柔性；向下柔性、无功辅助服务和多小时连续产品不在当前范围。

**已确认支付原则：**按经核验的可用备用容量支付：

\[
C_{i,t}^{res,\omega}
=
\lambda_{i,t}^{res}A_{i,t}^{ver,\omega}\Delta t.
\]

只要预订容量真实可用，即使没有被激活，也应获得容量预订支付；预订但未能核验可用的部分不获得该部分容量支付。不能按合同预订量无条件全额支付，也不能只按激活量支付。

允许总预订容量高于当期需求，不设固定超额比例；实际激活量只需满足服务需求，不因预订量较大而自动激活全部容量。当前每小时产品是即时功率服务，未满足的 \(u_t\) 不自动结转为下一小时额外需求；下一小时仍使用其自身服务目标，并可利用历史履约信息调整采购。

Baseline 仍是无本次柔性调用时的参考运行计划。实际激活交付按冻结 Baseline 与执行后计量功率的偏差计算；但该激活计量不能单独证明未激活备用容量可用。未激活容量必须另有可审计核验机制。

激活支付/激活成本补偿、额外违约罚款及未激活容量核验程序仍 OPEN；本节确认的是基础容量支付口径。

## 1.2 当前研究的信息边界

DSO 在当小时询价前获得：
1. Provider 身份、类型、节点、公开额定参数和登记服务功率上界；
2. Provider 提交的聚合 Baseline 有功/无功功率 $P_{i,t}^{base},Q_{i,t}^{base}$；
3. Provider 提交的聚合向上柔性能力 $\bar Q_{i,t}^{decl}$；
4. 截至当时可用的历史申报、授标、计量和履约记录；
5. 负荷/DG预测和 FNA 需求。

DSO 不获得初始或实时 BESS SOC、CL 生产/剩余预算、EV 逐车 SOC/到离站任务、内部调度、真实可履约能力、私有成本，也不接收由这些私有状态汇总的初始状态摘要。Provider 根据内部模型生成每小时 Baseline 与柔性申报；DSO 仅获得聚合接口值。申报不是状态披露或履约保证。聚合计量不能恢复绝对 SOC、CL 剩余预算或 EV 逐车任务。

## 2. 统一功率符号、备用可用性与激活交付定义

统一采用**净有功注入配电网为正**的符号约定。对 Provider \(i\)：

- \(P_{i,t}^{base,inj}\)：无本次柔性调用时的并网点基线净注入功率；
- \(P_{i,t}^{act,inj}\)：执行后的并网点实际净注入功率；
- \(\overline P\)：该1小时的时间平均功率。

实际激活计量偏差：

\[
d_{i,t}^{raw}
=
\left[
\overline P_{i,t}^{act,inj}
-
\overline P_{i,t}^{base,inj}
\right]_+,
\qquad [x]_+=\max(0,x).
\]

合同授标备用容量：

\[
q_{i,t}^{award}=\sum_jq_{ij,t}x_{ij,t}.
\]

执行场景下的真实可用备用容量：

\[
A_{i,t}^{true,\omega}
=
\min\{q_{i,t}^{award},Q_{i,t}^{exec,\omega}\}.
\]

经合同约定的可用性核验程序认可的容量：

\[
0\le A_{i,t}^{ver,\omega}\le A_{i,t}^{true,\omega}.
\]

若仿真实验采用理想、无误差的核验接口，可令 \(A^{ver}=A^{true}\)；但 DSO 只能获得聚合核验结果，不能获得 Provider 的设备级状态。真实市场或更完整模型必须说明未激活容量如何通过遥测、测试/抽查或其他可审计程序验证。

实际激活量 \(z_{i,t}^{req,\omega}\) 为 DSO 请求的向上柔性；认可的激活交付量为：

\[
d_{i,t}^{credit,\omega}
=
\min\{z_{i,t}^{req,\omega},d_{i,t}^{raw,\omega}\}.

其中 \(z^{req}\) 是 DSO 发出的激活请求，\(d^{credit}\) 是计量认可的实际激活交付量。资源状态转移应使用实际激活交付量（理想计量下可记为 \(z^{act}=d^{credit}\)），不能使用未必完全执行的请求量 \(z^{req}\)。主模型中的 \(z_{i,t}^{\omega}\) 指实际激活并交付的量。
\]

**必须分开三种用途：**
- \(A^{ver}\)：备用容量支付与可用性评价依据；未激活但核验可用的容量仍可获得支付。
- \(d^{credit}\)：实际激活服务的计量与履约评价依据；未激活容量不能用 \(d^{credit}=0\) 认定不可用。
- \(d^{raw}\)：基线偏差计量值，不自动等于无测量误差的真实因果响应；Baseline 预测误差也可能进入该偏差。

容量支付不再使用 \(d^{credit}\) 替代 \(A^{ver}\)。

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

当前模型：基线充电计划 $p_{i,t}^{ch,0}$，基线放电为零；实际激活量 $z_{i,t}^{B}$ 表示额外放电。备用合同预订量 $q_{i,t}^{B,award}$ 与实际激活量分开。若以净注入为正：
$$
P_{i,t}^{base,inj}=-p_{i,t}^{ch,0},
\qquad
P_{i,t}^{act,inj}=-p_{i,t}^{ch,0}+z_{i,t}^{B}.
$$
因此在当前适用范围内 $d_{i,t}^{raw}=z_{i,t}^{B}$（忽略测量误差）。

SOC 按主模型更新：
$$
SOC_{i,t+1}=SOC_{i,t}
+\frac{\eta_i^{ch}p_{i,t}^{ch,0}\Delta t}{E_i^{bat}}
-\frac{z_{i,t}^{B}\Delta t}{\eta_i^{dis}E_i^{bat}}.
$$

**边界：**当前主模型把 BESS 向上柔性定义为额外放电；基线充电时暂不提供额外放电。减少基线充电本身也可能形成向上柔性，但当前变量/约束尚未纳入，不能悄悄计入申报能力；是否扩展为独立动作留作后续模型审查。

### 4.2 CL

令 $b_{i,t}^{0}$ 为生产 Baseline，$z_{i,t}^{CL}$ 为实际激活的削减量；预订备用容量 $q_{i,t}^{CL,award}$ 与实际削减量分开：
$$
P_{i,t}^{base,inj}=-b_{i,t}^{0},\qquad
P_{i,t}^{act,inj}=-(b_{i,t}^{0}-z_{i,t}^{CL}).
$$
所以：
$$
d_{i,t}^{raw}=z_{i,t}^{CL}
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
p_{v,t}^{act}=p_{v,t}^{0}-z_{v,t}.
$$
聚合并网点基线/实际净注入（忽略其他聚合负荷）：
$$
P_{i,t}^{base,inj}=-\sum_v p_{v,t}^{0},\qquad
P_{i,t}^{act,inj}=-\sum_v(p_{v,t}^{0}-z_{v,t}).
$$
因此：
$$
d_{i,t}^{raw}=\sum_v z_{v,t}.
$$

每辆车仍须满足额定功率、容量、连接窗口和离站目标。当前小时削减的充电能量必须通过 Provider 内部重新安排剩余充电计划；下一小时 Baseline 要反映这部分 shift/rebound effect。DSO 只看到聚合 Baseline P/Q，不获得逐车轨迹。当前不建模 V2G。

## 5. Provider 申报与随机可用能力模型

定义：
- \(Q_i^{reg}\)：公开登记服务功率上界；
- \(Q_{i,t}^{pre}\)：Provider 在询价时，根据当前私有状态与当时预测计算的私有备用可履约能力估计；
- \(\bar Q_{i,t}^{decl}\)：Provider 提交给 DSO 的申报上限；
- \(Q_{i,t,\omega}^{exec}\)：执行时在实际外生情景 \(\omega\) 下实现的最大可交付能力；
- \(q_{ij,t}\)：DSO 生成并询价的合同预订备用功率。

申报定义为 Provider 根据当前私有状态、资源计划和当时可获得预测所形成的**当小时最大1小时向上备用柔性估计**，不是 DSO 测得的真值，也不是无条件保证：

\[
0\le\bar Q_{i,t}^{decl}\le Q_i^{reg},
\qquad
0<q_{ij,t}\le\bar Q_{i,t}^{decl}.
\]

不假设 \(\bar Q_{i,t}^{decl}=Q_{i,t}^{pre}\)，也不将申报值当作严格物理可行性证明。Provider 接受判断使用其私有备用保持可行域和经济收益条件；ACCEPT/REJECT 继续保持二元反馈。

**询价时能力与执行时能力必须分开：**

\[
Q_{i,t,\omega}^{exec}
=
g_i(s_{i,t},\xi_{i,t}^{\omega}),
\]

\[
A_{i,t}^{true,\omega}
=
\min\{q_{i,t}^{award},Q_{i,t,\omega}^{exec}\}.
\]

Provider 在询价时可能认为当前状态支持预订 \(q\)，但接受合同后至执行前可能发生设备可用性、生产条件或车辆连接等扰动，导致 \(Q^{exec}\) 低于原估计。实际激活量满足：

\[
0\le z_{i,t}^{\omega}\le A_{i,t}^{ver,\omega}.
\]

DSO 不直接观察 \(Q^{pre}\)、\(Q^{exec}\) 或内部状态，只观察申报、反馈、核验后的聚合可用容量和执行后的聚合计量。未激活备用容量的核验不能由实际激活计量自动推出，需独立 M&V 规则。

**不确定性建模要求：**申报与实际可用能力的差异必须来自可解释、可复现的物理/运行不确定性，而不是任意给申报量乘统一随机系数。
- BESS：设备可用率、逆变器降额或执行故障；同时受 SOC、功率和备用保持裕度约束。
- CL：生产计划偏差、临时工艺约束、基线负荷和可用削减范围变化。
- EV：到离站时间变化、用户退出、充电设备不可用或实际连接车辆数量变化。

预测误差、Baseline 误差、备用可用性误差和激活跟踪误差必须分别记录。若所有状态和外生条件确定且合同必然足额可用，可靠性机制会退化；正式实验必须建立有物理解释的 forecast/realization 分离场景。

## 6. 可用性与激活履约数据库

### 6.1 每次有效执行/核验至少记录

| 字段 | 含义 |
|---|---|
| provider_id / resource_type | Provider 身份与资源类型 |
| hour / scenario / seed | 时间、场景和随机种子 |
| \(P^{base},Q^{base}\) | 冻结的聚合 Baseline |
| \(\bar Q^{decl}\) | 当小时申报能力 |
| \(q^{award}\) | 预订备用容量 |
| \(\lambda^{res,award}\) | 锁定的备用容量报价 |
| \(A^{true}\) | 仿真器内部真实可用容量（仅离线评价） |
| \(A^{ver}\) | 激活前 M&V 核验后可供 DSO 调用并可结算的备用容量 |
| availability_test / telemetry_quality | 核验方式与质量 |
| \(z^{req}\) | DSO 实际激活请求 |
| \(d^{raw},d^{credit}\) | 实际激活原始计量偏差和认可交付 |
| \(r^{avail}\) | 经核验可用容量/预订容量 |
| \(r^{act}\) | 激活请求下的实际跟踪比例 |
| baseline_error | 仅离线可计算的 Baseline 误差 |
| measurement_quality | 计量有效性/缺测标记 |
| observable_conditions | 可观测的外生运行条件 |

未授标、REJECT、技术未决不是零可用性样本。未激活但经过有效核验的备用容量可以作为可用性样本；未激活且未核验的容量不能当作可用或不可用。

### 6.2 两类评价指标必须分开

备用可用性比例：

\[
r_{i,t}^{avail}
=
\frac{A_{i,t}^{ver}}{q_{i,t}^{award}},
\quad q_{i,t}^{award}>0.
\]

激活跟踪比例（仅当激活请求 \(z_{i,t}^{req}>0\)）：

\[
r_{i,t}^{act}
=
\min\left(1,\frac{d_{i,t}^{credit}}{z_{i,t}^{req}}\right).
\]

前者评价 Provider 是否保持了预订备用容量，后者评价被调用时是否按要求执行。二者不能混用。若 Provider 未被激活，不能把激活交付记为0并据此判定其备用不可用。

### 6.3 可靠性指标与估计器

第一版建议保留每次核验事件的连续可用比例、样本数和核验方式，可报告：
- 平均可用比例与激活跟踪比例；
- 完全可用、部分可用和不可用事件比例；
- 可用比例经验分布/分位数；
- 有效核验样本数和未核验比例；
- 申报能力测试覆盖率；
- 按资源类型、合同规模和运行条件分组的校准表现。

Essayeh et al. (2025) 使用历史事件评价履约表现，并对新资源开展 trial/simulated events。其文中成功/失败分类阈值仅是该研究示例，不应未经论证成为本研究硬约束。

**建议的实现顺序：**
1. 第一版先用经验记录、均值/分位数和样本数描述可用性，不假设正态分布。
2. 样本量足够后，再比较滚动窗口、指数加权、Beta-Binomial 或经验场景方法。
3. 只有在估计器校准通过后，才将保守分位数或概率模型放入机会约束；不得把历史平均可用率直接称为保证容量。
4. 历史数据存在授标选择偏差；不能对未测试合同任意外推。

可用性可靠性不是 ACCEPT 概率，也不是 Provider 的私有接受价格阈值。

### 6.4 冷启动

新 Provider 没有历史记录时，可通过独立 trial/simulated events 建立初始可用性记录；训练日与正式测试日严格分离，不得利用正式测试日未来交付数据预先初始化可靠性。

## 7. 与有限反馈和24小时采购的衔接

### 7.1 三类信息仍严格分离

| 信息 | 产生方 | DSO 可见性 | 用途 |
|---|---|---|---|
| Baseline P/Q | Provider 本地模型，聚合提交 | 询价前可见 | 有功基线用于激活计量；Q 留档供未来网络扩展 |
| \(\bar Q^{decl}\) | Provider 本地模型 | 询价前可见 | 候选备用合同生成 |
| ACCEPT/REJECT | Provider | 每次询价后可见 | 接受门槛/合同搜索 |
| \(q^{award},\lambda^{res,award}\) | DSO 授标 | 授标后双方可见 | 预订备用容量与锁定价格 |
| \(A^{true}\) | Provider 内部执行模型 | DSO 不直接可见；仅仿真器/离线评价可见 | 真实可用容量，不直接进入在线 DSO 决策 |
| \(A^{ver}\) | 合同核验/M&V 接口 | 激活前向 DSO 提供聚合核验值 | 激活上限与备用容量结算 |
| \(z^{req},z^{act}\) | DSO 激活指令与 Provider 执行 | 执行时/执行后可见 | 激活量与实际服务 |
| \(P^{act},Q^{act}\) | PCC 计量 | 执行后可见 | 有功用于激活交付计量；Q 留档，不作当前 AC 验证 |
| 私有 \(s,\vartheta,C^{hold},C^{act}\) | Provider | 不可见 | 本地备用可行性与接受判断 |

一次 REJECT 仍可能来自物理或经济原因，不能解释为单纯价格拒绝。历史履约可靠性不能替代价格学习。DSO 只更新合法观测历史，不把累计交付量当作绝对剩余状态，也不将仿真器私有真值输入在线决策。

### 7.2 每小时时序细化

1. Provider 根据内部真实状态和当前预测生成当小时 Nominal Baseline P/Q。
2. Provider 根据同一状态与预测计算并提交当小时 \(\bar Q^{decl}\)。
3. DSO 锁定聚合 Baseline 与申报，计算 FNA 需求，并用过去已核验历史评价可用性。
4. DSO 在申报域内生成备用容量合同和备用报价并询价；Provider 返回 ACCEPT/REJECT。
5. DSO 从 ACCEPT 合同中选择预订组合；允许总预订量超过需求，按预订成本与服务可靠性权衡。
6. 执行阶段按真实资源状态和外生扰动计算 \(A^{true}\)，再在激活前按合同核验规则获得 \(A^{ver}\)；DSO 只使用认可的聚合核验结果决定激活，仿真器私有真值不直接输入 DSO 策略。
7. DSO 在实际可用容量内决定激活量 \(z\)，并按冻结 Baseline 计量实际激活交付；多余可用容量不必激活。
8. 对 \(A^{ver}\) 结算备用容量费用，即使未激活但核验可用也支付；未核验可用的部分不支付。记录激活跟踪结果。
9. Provider 按实际激活量更新 BESS SOC、CL 预算、EV 电量/剩余任务，并生成下一小时新 Baseline 和申报。

询价和未授标不改变物理状态。预订备用容量建立保持义务，但不能直接按预订量扣减能量或预算。备用保持对未来运行的影响需通过资源可行域和成本体现。

### 7.3 与全天目标的边界

主目标已明确为24小时累计期望备用容量支付，基础结算按经核验可用容量 (A^{ver}) 计算；未激活但核验可用的容量仍支付。激活支付/激活成本补偿、额外欠交付罚款和未激活容量核验细则仍 OPEN，且必须与 Provider 接受阈值一致。

当前主实验不设置事前或事后 AC 检查。主模型已采用逐小时服务缺口机会约束，因此随机可用性场景必须考虑同一小时不同 Provider 的相关性以及跨小时状态相关性；逐小时可靠性不自动等于全天联合可靠性。网络安全验证仅在核心实验完成后的扩展中开展。

## 8. 当前代码模型的一致性检查

依据当前24小时研究定义中的资源物理约束与状态演化要求：
- BESS 已有基线充电计划与额外放电变量；当前不把减少基线充电计为采购柔性。
- CL 已有时变生产 Baseline、削减比例和剩余预算约束；当前24小时预算只消耗不恢复，暂不建反弹。
- EV 已有逐车会话、基线充电与离站能量要求；执行后重排剩余充电任务，未来 Baseline 必须反映已发生的充电削减。
- 当前主实验采用系统级聚合需求，不建立节点功率平衡或网络潮流；Baseline Q、功率因数及无功规则仅作为扩展数据保存，不参与采购算法。
- 备用容量支付依据激活前核验的有功可用容量 (A^{ver})；实际激活交付则基于冻结的有功 Baseline 与实际 PCC 有功功率偏差计量。两种计量口径不能混用。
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
- 全天备用容量支付、未核验容量比例及激活支付（若另设）；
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

### Q21：备用容量如何结算？（2026-12-07 已部分确认）

**已确认基础规则：**按经核验的实际可用备用容量支付；即使未激活，只要保持可用且通过核验，也获得容量预订支付；预订但未核验可用的部分不支付。公式见第1.1节。仍 OPEN：未激活容量的核验方法、核验误差/成本、是否另设激活支付及额外违约罚款。任何激活支付或罚款都必须与 Provider 的预期收益和接受价格门槛同步建模。Essayeh et al. (2025) 的随机可用性和履约折减思想可供参考，但本研究选择的可用容量支付规则是本研究自己的合同产品设定，不应声称是该文原样采用的规则。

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
8. 未激活备用容量核验、激活支付/补偿和风险参数冻结前，不宣称已完成最终成本—可靠性联合优化。

**本阶段不修改 MATLAB，不将任何候选可靠性公式、分布或罚则标记为已确认算法。**
