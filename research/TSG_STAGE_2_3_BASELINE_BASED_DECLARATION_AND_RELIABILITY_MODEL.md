# Stage 2.3：Baseline-based Flexibility Declaration & Actual Delivery Reliability

**日期：2026-12-10｜版本：v1.5（申报物理资格与风险受限Award修订）**  
**关联规范：**[24小时有限时域主模型](TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md)、[Information Structure & Decision Timeline](TSG_INFORMATION_STRUCTURE_AND_DECISION_TIMELINE.md)、[动态参与阈值](动态阈值.md)、[2026-12-10统一24小时模型与采购流程](2026-12-10_UNIFIED_24H_MODEL_AND_PROCUREMENT_WORKFLOW.md)。  
**状态：**Baseline式聚合申报、按实际交付量结算、申报作为本小时询价物理资格承诺、动态参与阈值已确认；Baseline reconciliation、计量误差、交付可靠性估计器和相关参数仍OPEN。  
**边界：**本文件只定义 Baseline、申报、实际交付计量和可靠性数据接口，不定义 Query/Award 算法，不修改 MATLAB 代码。

## 1. Stage 2.3 目标与当前决定

本阶段要回答：Provider 如何形成可审计的 Baseline 和聚合柔性申报；DSO 如何依据 Baseline 与执行后计量识别实际交付量；如何利用历史交付记录评价 Provider 的交付表现，同时不获取其内部真实状态和私有成本。

### 1.1 已确认的服务产品与结算原则

采用**基线式、单方向向上有功柔性合同**。每个1小时采购时段，Provider 接受 DSO 设计的合同数量 \(q_{ij,t}\) 和单位交付价格 \(\lambda_{ij,t}\)，并承担按合同数量履约的义务。

执行阶段可能因 PCS 降额/故障、生产受限或 EV 车辆会话变化而少交付。令 \(d_{ij,t}^{ver}\) 为按冻结 Baseline 和执行后计量规则认可的实际交付量，则：

\[
\boxed{
P_t
=
\sum_{i,j}\lambda_{ij,t}^{award}
d_{ij,t}^{ver}\Delta t
}
\]

当前规则：
- 按认可的实际交付量支付；
- 未交付部分不支付；
- 不设置独立备用容量待命费；
- 不按“未激活但可用容量”支付；
- 不设置额外少交付罚款或违约乘数；
- DSO 不在授标后任意把合同数量改小；
- 资源状态按实际执行动作更新。

此前按核验可用备用容量 \(A^{ver}\) 支付的规则已于2026-12-09废止，不得在本文件或主模型中继续使用。

### 1.2 当前研究的信息边界

- Provider在本地生成Baseline和柔性申报；DSO只接收聚合PCC P/Q与聚合向上柔性申报。申报对本小时询价物理资格具有约束力。
- DSO 不直接获取设备级 SOC、CL 剩余预算、EV 逐车电量/离站任务、真实执行能力、私有成本或动态参与阈值。
- DSO 设计合同数量和单位交付价格；Provider 只返回 ACCEPT/REJECT。
- Provider对申报合格合同，根据预计交付量、直接成本和外部机会损失计算动态参与条件；净收益严格大于零时ACCEPT。
- 历史实际交付记录可用于交付可靠性评价，但不等于 ACCEPT 概率。
- 主实验采用理想化网络假设，不考虑 AC 潮流、电压和线路约束。

## 2. 统一功率符号、合同与实际交付定义

内部设备模型可以使用各资源原有正值负荷/充电/放电变量；DSO 接口统一采用净注入为正。

| 符号 | 含义 |
|---|---|
| \(P_{i,t}^{base,inj}\), \(Q_{i,t}^{base,inj}\) | Provider 聚合 PCC Baseline |
| \(\bar Q_{i,t}^{decl}\) | Provider 申报的当小时最大向上柔性功率 |
| \(q_{ij,t}\) | DSO 设计的合同要求交付功率 |
| \(\lambda_{ij,t}\) | 单位实际交付价格 |
| \(Q_{i,t}^{exec,\omega}\) | 执行场景下真实最大可交付能力 |
| \(d_{ij,t}^{true,\omega}\) | 合同真实实际交付量 |
| \(d_{ij,t}^{ver,\omega}\) | Baseline/计量规则认可的实际交付量 |
| \(u_t^\omega\) | 系统级实际服务缺口 |

合同候选暂按申报范围生成：

\[
0<q_{ij,t}\le\min(Q_i^{reg},\bar Q_{i,t}^{decl}).
\]

执行阶段真实交付：

\[
d_{ij,t}^{true,\omega}
=
x_{ij,t}\min\{q_{ij,t},Q_{i,t}^{exec,\omega}\}.
\]

第一版理想化聚合计量基准：

\[
d_{ij,t}^{ver,\omega}=d_{ij,t}^{true,\omega}.
\]

更完整模型应通过事前冻结 Baseline 和执行后 PCC 计量计算 \(d^{ver}\)，并处理 Baseline reconciliation、测量误差和计量质量。

系统实际交付总量与服务缺口：

\[
D_t^{ver,\omega}=\sum_{i,j}d_{ij,t}^{ver,\omega},
\qquad
u_t^{service,\omega}=[F_t^{req}-D_t^{ver,\omega}]_+.
\]

Provider 少交付量和系统服务缺口是不同指标，必须分别记录。

## 3. Baseline 方法：Nominal Forecast-based Baseline

### 3.1 文献依据与选择

当前主模型采用**名义预测基线（nominal forecast-based baseline）**，不以简单历史平均作为第一版主方法。

- Ottesen, Haug and Nygård (2020), *A Framework for Offering Short-Term Demand-Side Flexibility to a Flexibility Marketplace*, Energies 13(14), 3612, DOI: [10.3390/en13143612](https://doi.org/10.3390/en13143612)。提出 Baseline 由无柔性调用预测、过去调用的 shift effects 和内部柔性使用计划构成，并采用滚动更新。
- Essayeh, Savelli and Morstyn (2025), *Optimising flexibility procurement in local flexibility markets under stochastic availability of participants*, Sustainable Energy, Grids and Networks 44, 102061, DOI: [10.1016/j.segan.2025.102061](https://doi.org/10.1016/j.segan.2025.102061)。使用名义 Baseline，由 FSP 计算并提交给 DSO；用历史申报与交付记录评价可靠性。
- Lind et al. (2024), *Baseline methods for distributed flexibility in power systems considering resource, market, and product characteristics*, Utilities Policy 86, 101688, DOI: [10.1016/j.jup.2023.101688](https://doi.org/10.1016/j.jup.2023.101688)。指出 Baseline 方法应根据资源、产品、市场时序、数据可用性、计算责任和完整性选择。
- Ziras, Heinrich and Bindner (2021), *Why baselines are not suited for local flexibility markets*, Renewable and Sustainable Energy Reviews, DOI: [10.1016/j.rser.2020.110357](https://doi.org/10.1016/j.rser.2020.110357)。指出基线式产品存在透明度、操纵和持续 DER 调度兼容性问题，因此必须明确审计规则和适用边界。

### 3.2 Baseline 生成接口

Provider 在本地资源管理模型中生成 Baseline，并向 DSO 提交**聚合并网点** \(P/Q\)，不暴露设备级计划或状态。当前采购只使用有功基线；无功基线作为辅助记录，为未来网络扩展保留。

统一表达（各项采用相同净注入符号）：

\[
P_{i,t}^{base}
=
\widehat P_{i,t}^{no\ flex}
+S_{i,t}^{past}
+P_{i,t}^{internal}.
\]

其中：
- \(\widehat P_{i,t}^{no\ flex}\)：没有本地柔性调用时的原始功率预测；
- \(S_{i,t}^{past}\)：此前柔性执行造成的能量转移、恢复或反弹影响；
- \(P_{i,t}^{internal}\)：Provider 在本地市场调用前已安排的内部运行计划。

\(Q_{i,t}^{base}\) 由相应设备模型、已登记功率因数或允许的无功模型得到；当前主实验采购算法不使用 Q。

**生成时点与冻结：**
1. Provider 在当小时询价/报价前，使用当时可用的私有状态和预测生成当前小时 Baseline。
2. Baseline 和申报能力随同一版本号/时间戳提交；Gate Closure 后冻结当前小时 Baseline。
3. DSO 看到报价或授标结果后，Provider 不得追溯修改当前小时 Baseline。
4. 当前小时执行完成后，Provider 根据实际状态、先前调用的 shift effects 和新预测，重新生成下一小时 Baseline。
5. 未来小时 Baseline 若提前提交，只能标记为 provisional forecast；每小时滚动更新，不得把未来实际状态泄漏给 DSO。

**仿真实现建议：**Baseline 由 Provider-side 物理仿真器计算，但 DSO-side 算法只接收聚合 P/Q 输出。离线评估器可保存隐藏的 no-call counterfactual baseline，用于评估 Baseline 误差；该真值不能进入在线 DSO 决策。

### 3.3 Baseline 防操纵与误差

- Baseline 生成算法、预测窗口、输入来源和版本在实验前固定；不允许针对某个报价或授标结果事后调高/调低。
- 保存每小时申报 Baseline、冻结时间戳、实际 P/Q、历史无调用计量和预测版本。
- 通过无调用时段或独立试验日对 Baseline 做事后审计；模拟环境中比较 DSO 可见 Baseline 与隐藏的真实 no-call counterfactual。
- 记录 Baseline error，不能把它全部算成 Provider 交付失败，也不能忽略它对计量和结算的影响。
- 参考 DOE/FERC, *Measurement and Verification for Demand Response* (2013)：基线测量服务于结算与项目影响评估，计量误差会影响付款和响应预测。报告链接：[DOE/FERC M&V report](https://www.energy.gov/documents/napdr-mvpdf)。

离线仿真评价可定义：

\[
e_{i,t}^{base}
=
P_{i,t}^{base,decl}-P_{i,t}^{base,true},
\]

其中 \(P^{base,true}\) 是模拟器隐藏的 no-call counterfactual，仅用于评价 Baseline 质量，不供 DSO 在线使用。

## 4. 三类资源如何映射到统一 Baseline 产品

### 4.1 BESS

当前模型：基线充电计划 \(p_{i,t}^{ch,0}\)，基线放电为零；实际交付量 \(d_{i,t}^{B}\) 表示额外放电。若以净注入为正：

\[
P_{i,t}^{base,inj}=-p_{i,t}^{ch,0},
\qquad
P_{i,t}^{act,inj}=-p_{i,t}^{ch,0}+d_{i,t}^{B}.
\]

因此理想计量下 \(d_{i,t}^{raw}=d_{i,t}^{B}\)。

SOC 按实际放电量更新：

\[
SOC_{i,t+1}=SOC_{i,t}
+
\frac{\eta_i^{ch}p_{i,t}^{ch,0}\Delta t}{E_i^{bat}}
-
\frac{d_{i,t}^{B}\Delta t}{\eta_i^{dis}E_i^{bat}}.
\]

当前主模型把 BESS 向上柔性定义为额外放电；基线充电时暂不提供额外放电。减少基线充电本身也可能形成向上柔性，但当前变量/约束尚未纳入，不能悄悄计入申报能力。

### 4.2 CL

令 \(b_{i,t}^{0}\) 为生产 Baseline，\(d_{i,t}^{CL}\) 为实际交付的负荷削减量：

\[
P_{i,t}^{base,inj}=-b_{i,t}^{0},
\qquad
P_{i,t}^{act,inj}=-(b_{i,t}^{0}-d_{i,t}^{CL}).
\]

因此理想计量下 \(d_{i,t}^{raw}=d_{i,t}^{CL}\)。

申报物理上界由当前模型计算：

\[
Q_{i,t}^{CL,true}\le
\min\left\{
P_i^{service,max},\alpha_i b_{i,t}^{0},B_{i,t}/\Delta t
\right\}.
\]

当前24小时开发假设为削减预算只消耗不恢复，暂不含生产反弹；若引入反弹/工序转移，必须同时修改未来 Baseline 和状态转移。

### 4.3 EV Aggregator

逐车 Baseline 充电功率 \(p_{v,t}^{0}\)，实际功率：

\[
p_{v,t}^{act}=p_{v,t}^{0}-d_{v,t}.
\]

聚合并网点基线/实际净注入（忽略其他聚合负荷）：

\[
P_{i,t}^{base,inj}=-\sum_v p_{v,t}^{0},
\qquad
P_{i,t}^{act,inj}=-\sum_v(p_{v,t}^{0}-d_{v,t}).
\]

因此理想计量下：

\[
d_{i,t}^{raw}=\sum_v d_{v,t}.
\]

每辆车仍须满足额定功率、容量、连接窗口和离站目标。当前小时削减的充电能量必须通过 Provider 内部重新安排剩余充电计划；下一小时 Baseline 要反映这部分 shift/rebound effect。DSO 只看到聚合 Baseline P/Q，不获得逐车轨迹。当前不建模 V2G。

## 5. Provider 申报与随机实际交付能力

定义：
- \(Q_i^{reg}\)：公开登记服务功率上界；
- \(Q_{i,t}^{pre}\)：Provider 在询价时，根据当前私有状态与当时预测计算的私有可履约能力估计；
- \(\bar Q_{i,t}^{decl}\)：Provider 提交给 DSO 的申报上限；
- \(Q_{i,t,\omega}^{exec}\)：执行时在实际外生场景 \(\omega\) 下实现的最大可交付能力；
- \(q_{ij,t}\)：DSO 生成并询价的合同要求交付功率。

申报是Provider根据当前私有状态、资源计划和当时预测形成的本小时物理资格承诺，不是DSO测得的设备真值，也不是执行阶段足额交付保证：

\[
0\le\bar Q_{i,t}^{decl}\le Q_i^{reg},
\qquad
0<q_{ij,t}\le\bar Q_{i,t}^{decl}.
\]

Provider内部必须确保申报范围内的合同在本小时冻结状态下具备物理承接资格。因此，对所有 \(0<q_{ij,t}\leq\bar Q_{i,t}^{decl}\) 的合格合同，Query阶段不允许再以已知物理能力不足为由REJECT。申报不保证Award后不发生随机少交付。

询价时能力与执行时能力分开：

\[
Q_{i,t,\omega}^{exec}
=
g_i(s_{i,t},\xi_{i,t}^{\omega}),
\]

\[
d_{i,t}^{true,\omega}
=
\min\{q_{i,t}^{award},Q_{i,t,\omega}^{exec}\}.
\]

执行阶段的随机物理事件可能导致 \(Q^{exec}\) 低于 Provider 询价时的估计，因而出现少交付。第一版不增加 Provider 间共同随机因子。

**不确定性建模要求：**
- BESS：PCS 降额/故障；同时受 SOC、功率和效率约束。
- CL：生产状态变化影响生产基线、最低运行功率和剩余削减预算。
- EV：到离站时间变化、用户退出、充电需求和连接车辆数量变化。
- 预测误差、Baseline 误差和执行能力偏差必须分别记录，不能全部合并为一个随机折减系数。

## 6. 实际交付与可靠性数据库

### 6.1 每次有效执行至少记录

- Provider ID、资源类型、小时和场景 ID；
- Baseline 数值、版本号、冻结时间戳；
- 申报柔性 \(\bar Q^{decl}\)；
- 合同数量 \(q^{award}\) 和锁定单位价格 \(\lambda^{award}\)；
- 执行场景下真实能力 \(Q^{exec}\)（仅仿真器/离线评估可见）；
- 真实交付 \(d^{true}\) 和认可交付 \(d^{ver}\)；
- 少交付量、Baseline error、计量质量；
- 当小时系统需求、系统总交付和服务缺口；
- 执行后的 BESS SOC、CL预算、EV逐车任务（Provider/仿真器内部）。

### 6.2 必须分开的评价指标

合同交付比例：

\[
r_{i,t}^{del}
=
\frac{d_{i,t}^{ver}}{q_{i,t}^{award}},
\quad q_{i,t}^{award}>0.
\]

少交付量：

\[
u_{i,t}^{under}
=
[q_{i,t}^{award}-d_{i,t}^{ver}]_+.
\]

系统服务缺口：

\[
u_t^{service}
=
[F_t^{req}-\sum_i d_{i,t}^{ver}]_+.
\]

前两项评价某个 Provider 是否完成其合同；第三项评价系统是否满足需求。Provider 少交付不必然导致系统缺口，其他 Provider 可能补足；系统缺口也不能直接归因于某一个 Provider。

### 6.3 可靠性指标与估计器

历史实际交付比例可作为 Provider 交付表现的描述性指标，或在样本量、选择偏差和条件变量处理后用于研究未来交付能力估计。它不是 ACCEPT 概率，也不是 Provider 私有参与阈值。

未授标、REJECT、技术未决不是零交付样本。历史样本由既往授标策略选择，存在选择偏差；可靠性估计应考虑合同大小、资源类别、时段和可观察条件。冷启动、预资格测试、独立历史模拟日和在线更新仍 OPEN。

## 7. 与动态参与阈值及有限反馈的衔接

当前参与规则以[动态参与阈值](动态阈值.md)为准。对已通过申报资格筛选的合同，Provider内部计算预计交付量 \(\hat d\)、直接成本和外部机会损失：

\[
ACCEPT\iff
\lambda_{ij,t}\hat d_{ij,t}\Delta t
>
C_{ij,t}^{dir}(\hat d_{ij,t})+\Theta_{ij,t}^{out}.
\]

严格大于，等于门槛时REJECT。三类资源直接成本统一按预计履约动作 \(\hat d\) 计算；EV成本差分采用 \(J_{EV}^{op,*}(\hat d)-J_{EV}^{op,*}(0)\)，其无合同参考计划仍待明确。

由于申报已经确定本小时物理资格，合格合同的REJECT表示经济参与条件不满足；技术错误、超时或数值未决单独记录。DSO不观察预计交付量、成本或机会价值。

实际结算收入为：

\[
R_{ij,t}^{settle,\omega}
=
\lambda_{ij,t}^{award}d_{ij,t}^{ver,\omega}\Delta t.
\]

固定Provider、合同数量、小时和冻结状态，且预计交付量/成本不随报价变化时，REJECT报价给出 \(\tau^{eff}\geq\lambda_R\)，ACCEPT报价给出 \(\tau^{eff}<\lambda_A\)，价格区间端点为 \([\lambda_R,\lambda_A)\)。

## 8. 每小时时序

1. Provider 生成并冻结 Baseline P/Q 与聚合柔性申报；
2. DSO 计算当小时柔性需求并读取历史实际交付记录；
3. DSO 生成候选合同数量与单位交付价格；
4. Provider对申报合格合同按预计交付量、直接成本和外部机会损失判断经济参与条件，返回ACCEPT/REJECT；
5. DSO依据已接受合同进行风险受限Award：在允许的规划场景缺额比例内，最小化有限场景平均实际交付支付；
6. 授标后揭示随机执行事件，Provider 按合同履约；
7. 根据冻结 Baseline 和执行后计量获得 \(d^{ver}\)；
8. 按 \(d^{ver}\) 结算，并记录服务缺口；
9. Provider 按实际执行动作更新物理状态，进入下一小时。

## 9. 当前一致性检查

- 不得将合同数量 \(q\) 当成实际交付量 \(d^{ver}\)；
- 不得将申报量 \(\bar Q^{decl}\) 当成真实执行能力 \(Q^{exec}\)；
- 不得把少交付量与系统服务缺口混为一谈；
- 不得对未交付部分支付；
- 不得恢复按核验可用备用容量支付或独立待命费；
- 不得设置额外少交付罚款，除非作者另行确认；
- 不得在授标后由 DSO 任意改小合同数量；
- 不得将历史交付率解释为 ACCEPT 概率；
- 不得把 Provider 私有参与阈值输入 DSO 在线算法；
- 不得使用未来真实状态或执行事件做在线决策。

## 10. Stage 2.3 实验与验收清单

1. **Baseline 冻结：**验证 Baseline 在询价前生成，报价/授标后不能追溯修改。
2. **计量一致性：**理想场景下验证 \(d^{ver}=d^{true}\)，并单独报告 Baseline error。
3. **少交付：**测试合同足额交付、部分交付和零交付；支付只随认可实际交付量变化。
4. **系统缺口：**验证 Provider 少交付与系统缺口分别计算。
5. **状态更新：**BESS、CL、EV 状态按实际执行动作更新。
6. **信息隔离：**DSO 不读取隐藏状态、私有成本、参与阈值和未来随机实现。
7. **历史可靠性：**未授标、REJECT、技术未决不作为零交付样本。
8. **公平比较：**所有采购算法使用相同 Baseline、初始状态、Provider 私有参数和外生场景。

## 11. 文献适用边界

Baseline 方法没有对所有资源和市场都通用的最优形式；本研究采用 Provider 侧名义预测基线，必须保留适用边界和误差审计。Essayeh et al. (2025) 可用于随机执行能力和历史交付可靠性评价的对照，但不能把其支付规则误称为本研究规则。本研究的实际交付支付决定以作者2026-12-09明确选择为准。

## 12. 仍需作者继续确认的事项

- Baseline 的具体预测输入、滚动窗口和 no-call counterfactual 构造；
- Baseline reconciliation 和计量误差模型；
- BESS/CL/EV 实际交付能力参数及其数据来源；
- Provider 的 \(\psi_{i,t}\)、\(h_i\)、\(R^{part}\)、\(C^{part}\) 具体形式；
- 交付可靠性估计器、冷启动和选择偏差处理；
- 超额交付是否设置需求/结算上限；
- 服务缺口的下一小时滚动修正规则；
- Query、Award 和停止规则（由作者后续讨论）。

## 13. Stage 2.3 完成标准

当 Baseline 生成与冻结规则、实际交付计量接口、三类资源映射、实际交付历史数据库、动态参与阈值接口和信息权限均有可执行数学定义，并通过离线一致性检查后，Stage 2.3 才算完成。完成文档不等于代码已实现或实验已验证。


## 9. 2026-12-10申报与采购流程修订

本文件关于申报可靠性的旧表述应按以下规则解释：

- \(\bar Q_{i,t}^{decl}\) 是本小时询价物理资格承诺上限；DSO只生成 \(q\leq\bar Q_{i,t}^{decl}\) 的合同。
- 申报范围内合同在本小时Query阶段不得因已知物理不可履约而REJECT；经济参与条件决定ACCEPT/REJECT。
- Award后执行场景仍可能使真实交付能力低于合同数量，实际交付少于合同量仍允许。
- 申报不是实际交付保证，历史实际交付率仍用于描述/评估执行表现，不是ACCEPT概率。
- Award采用有限场景缺额比例约束；风险容忍值待定。完整数学定义见[统一24小时模型与采购流程](2026-12-10_UNIFIED_24H_MODEL_AND_PROCUREMENT_WORKFLOW.md)。
