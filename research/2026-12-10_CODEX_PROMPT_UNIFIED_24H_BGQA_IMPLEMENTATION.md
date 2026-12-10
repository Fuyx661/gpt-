# Codex提示词：将Flexibility代码统一到2026-12-10版24小时数学模型与采购流程

你是一名熟悉MATLAB、电力系统柔性采购、BESS/CL/EV资源建模、有限反馈优化和组合优化的高级研究软件工程师。

请直接审查并修改代码仓库：

- 代码仓库：\`Fuyx661/Flexibility\`
- 研究规范仓库：\`Fuyx661/gpt-\`
- 当前唯一流程主依据：\`research/2026-12-10_UNIFIED_24H_MODEL_AND_PROCUREMENT_WORKFLOW.md\`
- 24小时数学主模型：\`research/TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md\`
- 单小时采购流程：\`research/询价采购.md\`
- Query/Award机制：\`research/2026-12-10_BOUND_GUIDED_QUERY_AWARD_MECHANISM.md\`
- Provider参与模型：\`research/动态阈值.md\`
- Provider价格界：\`research/2026-12-07_PROVIDER_LEVEL_DYNAMIC_ACCEPTANCE_PRICE_BOUNDS.md\`
- 信息结构：\`research/TSG_INFORMATION_STRUCTURE_AND_DECISION_TIMELINE.md\`
- Stage 2.3申报与计量：\`research/TSG_STAGE_2_3_BASELINE_BASED_DECLARATION_AND_RELIABILITY_MODEL.md\`

如代码仓库中存在与以上规范冲突的旧实现，以最新统一流程为目标，但不得猜测未冻结的研究决定。先只读审计，再修改；不得直接重写整个BGQA。

---

## 一、任务目标

将现有MATLAB实现调整为以下运行逻辑：

**每小时Provider申报物理资格 → DSO生成候选合同 → Provider依据私有经济条件返回ACCEPT/REJECT → 上下界引导Query → 风险受限Award → 随机执行 → 实际交付核验与支付 → 更新BESS/CL/EV状态 → 下一小时重新采购。**

本任务不修改每小时需求 \(F_t^{req}\) 的来源。把它视为现有外部模块提供的输入；不得擅自重写预测/修正模块。

本任务不加入Bellman/DP、POMDP/HMM、CVaR、AC潮流或新的日级前瞻优化器。

## 二、必须遵守的三项作者决定

### 决定1：Award采用方案B——允许有限服务风险

Award不再要求所有规划场景都满足需求。

对当前小时规划场景集 \(\Omega_t\)，令 \(N_t=|\Omega_t|\)，定义：

\[
u_t^\omega(x)=
\left[F_t^{req}-\sum_c d_{c,t}^{ver,\omega}(x)\right]_+.
\]

缺额场景比例：

\[
r_t(x)=
\frac{1}{N_t}\sum_{\omega\in\Omega_t}
\mathbf 1\{u_t^\omega(x)>0\}.
\]

Award目标：

\[
\boxed{
\begin{aligned}
\min_x\quad&
\frac{1}{N_t}\sum_{\omega\in\Omega_t}P_t^\omega(x)\\
\mathrm{s.t.}\quad&
r_t(x)\leq\epsilon_t^{risk},\\
&x_c\leq a_c,\quad\forall c,\\
&\sum_{c\in\mathcal A_{i,t}}x_c\leq1,\quad\forall i,\\
&x_c\in\{0,1\}.
\end{aligned}
}
\]

其中：

\[
P_t^\omega(x)=
\sum_c\lambda_c^{locked}d_{c,t}^{ver,\omega}(x)\Delta t.
\]

实现要求：

1. 优化目标是有限规划场景的平均实际交付支付，不是最坏场景支付最大化。
2. 服务风险约束是有限场景中出现任何正缺额的场景比例不超过 \(\epsilon_t^{risk}\)。
3. \(\epsilon_t^{risk}\) 数值尚未确定，不能自行填入看似合理的默认值。
4. 若当前正式配置缺少风险容忍值，正式Runner应返回清楚的配置不完整状态；单元测试可使用显式标记的合成测试值。
5. 规划场景未校准为真实概率时，只能称为设计场景缺额比例，不能称为真实缺额概率。
6. 缺额场景中的缺额大小仍需逐场景记录和报告。
7. 不允许偷偷把旧的 \(\max_\omega P_t^\omega\) 鲁棒目标保留下来。

### 决定2：Provider申报采用方案A——申报确定本小时物理资格

Provider提交本小时具有约束力的申报上限：

\[
0\leq\bar Q_{i,t}^{decl}\leq Q_i^{reg}.
\]

候选合同必须满足：

\[
0<q_{ij,t}\leq\min(Q_i^{reg},\bar Q_{i,t}^{decl}).
\]

实现要求：

1. 申报范围内合同在本小时冻结状态下已经通过物理资格审查。
2. Query/Award期间不更新物理状态，因此合格合同不能再因询价时已知的物理能力不足而返回物理REJECT。
2a. 申报范围内的正合同量同时表示Provider当前内部预计交付量为正；若内部预计交付量为零，该数量不得获得申报资格。DSO不需要、也不能读取预计交付量的具体数值。
3. 对合格合同，REJECT只表示经济参与条件不满足。
4. 技术错误、超时、求解失败、协议异常必须使用UNRESOLVED/ERROR等独立状态，不得转换成REJECT。
5. 申报是询价阶段的物理资格承诺，不是执行阶段足额交付保证。Award后随机设备、生产或车辆事件仍可能导致少交付。
6. 不得把申报上限等同于执行场景下的真实能力；两者分别建模。
7. 删除或重构由外部随意填写的 positive_delivery_confirmed 布尔值。正交付资格应由有效申报域和合同资格检查得到，不能读取Provider私有预测来伪造DSO可见信息。
8. 当前模型把申报视为可信承诺；不新增虚报罚款，也不建模战略性虚报。

### 决定3：24小时采用方案A——逐小时序贯采购

每小时只解决当前小时采购问题：

- 当前小时使用当前需求、申报、反馈、合同池和当前资源状态。
- 不提前优化未来小时合同组合。
- 不读取未来真实执行场景。
- 执行后按真实执行动作更新资源状态，再进入下一小时。
- 24小时累计实际支付是全天评价指标，不是已证明的日级全局最优。

\[
s_{t+1}=f(s_t,d_t^{true,\omega},w_t^\omega),
\qquad
J_{24}^{\omega}=\sum_{t=1}^{24}P_t^{settle,\omega}.
\]

不得增加Bellman、DP、POMDP或日级滚动时域优化器。

---

## 三、合同量、预计交付量、实际交付量必须分开

代码必须显式区分：

- \(q_{ij,t}\)：DSO合同要求量；
- \(\hat d_{ij,t}\)：Provider内部预计交付量；
- \(d_{ij,t}^{true,\omega}\)：执行后真实交付量；
- \(d_{ij,t}^{ver,\omega}\)：最终认可交付量。

不得把这些变量复用成同一个字段。

Provider参与判断使用 \(\hat d\)，合同义务仍然是完整 \(q\)，最终支付使用 \(d^{ver}\)。

\[
0<\hat d_{ij,t}\leq q_{ij,t}
\]

对合格合同，若内部预计交付量为零，则不得产生有限有效接受价格；该合同不得用于严格价格界更新。

## 四、Provider动态参与模型

严格按 \`research/动态阈值.md\` 实现：

\[
\Theta_{ij,t}^{out}
=
\left[
V_{i,t}^{out}(s_{i,t})
-
V_{i,t}^{out}(s_{i,t}^{A})
\right]_+.
\]

\[
\boxed{
ACCEPT\iff
\lambda_{ij,t}\hat d_{ij,t}\Delta t
>
C_{ij,t}^{dir}(\hat d_{ij,t})+\Theta_{ij,t}^{out}
}
\]

有效接受价格：

\[
\tau_{ij,t}^{eff}
=
\frac{C_{ij,t}^{dir}(\hat d_{ij,t})+\Theta_{ij,t}^{out}}
{\hat d_{ij,t}\Delta t}.
\]

等于门槛时REJECT，必须使用严格大于号。

三类资源直接成本必须对应同一个预计履约动作 \(\hat d\)：

- BESS：按预计放电能量计算退化成本；SOC机会价值与退化成本不得重复计算。
- CL：按预计削减能量计算生产损失；剩余预算价值不得与直接生产损失重复计算。
- EV：直接成本采用
  \[
  C_{EV}^{dir}=J_{EV}^{op,*}(\hat d)-J_{EV}^{op,*}(0).
  \]
  两次优化必须使用相同车辆集合、外生电价、剩余规划时域和服务约束，不包含DSO合同收入。

EV无合同参考充电计划尚未最终冻结。不得静默硬编码 frozen_current_baseline 或 optimized_no_service。应要求显式配置；正式运行缺失时报告 MODEL_SPEC_INCOMPLETE。合成单元测试可以明确指定测试参考策略。

不得为了让程序运行而随意构造外部机会价值函数、设备成本参数、交付比例或接受概率。没有参数时使用明确的未完成状态，不得回退到旧合成模型。

## 五、价格上下界和反馈语义

在同一Provider、同一合同数量、同一小时和同一冻结状态下，若 \(\hat d\)、直接成本和机会损失不随报价变化，则参与规则关于报价单调。

严格端点必须实现为：

\[
REJECT(\lambda_R)\Rightarrow\tau^{eff}\geq\lambda_R,
\]

\[
ACCEPT(\lambda_A)\Rightarrow\tau^{eff}<\lambda_A.
\]

所以区间为：

\[
\boxed{\lambda_R\leq\tau^{eff}<\lambda_A}.
\]

REJECT端点包含等号，ACCEPT端点不包含等号。不要沿用反向端点 \((\lambda_R,\lambda_A]\)。

因为申报已确定本小时物理资格，合格合同的有效REJECT是经济反馈。以下记录不得用于价格界更新：

- 技术错误；
- 超时；
- 优化器失败；
- 申报资格无效；
- 合同ID/状态快照不一致；
- \(\hat d=0\)；
- 不能证明同一合同条件下接受规则单调的反馈。

价格界必须按Provider—合同数量—小时维护；状态变化后重新建立，不能跨小时机械继承。

Query、ACCEPT和未授标合同不能消耗资源或更新物理状态。ACCEPT锁定该合同报价但不预留资源；同一Provider可以接受多个备选数量，最终Award每小时最多选其中一份。

不要在本次任务中自行发明新的Minimax Regret报价公式、固定升价步长或报价策略。保留现有已实现报价更新逻辑，并在报告中说明其与研究文档的差异。

## 六、Award、Query上下界和停止规则必须同口径

Query组合成本LB、可行Award上界UB和最终Award必须使用完全相同的：

- 当前小时需求；
- 有限规划场景集；
- 缺额场景比例风险约束；
- 锁定价格；
- 认可实际交付支付定义；
- Provider独占授标约束。

UB必须来自满足风险约束的可行Award组合。

LB必须是同一风险受限Award问题的有效乐观松弛，并提供数学解释或测试证明其确实不高于原问题最优值。

只有在LB有效且LB >= UB时才允许剪枝。

**关键要求：**旧的最坏场景支付最大化/所有场景必须满足需求的鲁棒目标，与本轮选择的有限场景平均支付+缺额比例约束不是同一个问题。不得直接沿用旧max-over-scenarios下界公式或证明。

如果无法构造有效LB：

- 禁止用启发式分数冒充严格下界；
- 关闭严格成本剪枝；
- 标记 BOUND_UNCERTIFIED；
- 保留候选组合或采用明确的穷举基准；
- 不得报告 CERTIFIED 或严格最优。

停止规则：

1. 已有满足风险约束的可行Award方案，且所有剩余候选组合均被有效LB证明不能改善当前方案，才可按成本界正常停止。
2. 没有可行方案时，不得按成本界停止；继续询问仍可能满足风险约束的候选合同。
3. 有限候选合同/报价动作耗尽后，记录 NO_FEASIBLE_FOUND；只有严格穷尽并证明有限域无可行组合，才可报告该域内 INFEASIBLE。
4. 技术/计算中断单独报告。
5. 不预设固定总Query预算。

## 七、Execution与Settlement

Award后才揭示真实执行场景。

真实交付量由各资源自己的物理执行模型计算。简单聚合能力模型可采用：

\[
d_{i,t}^{true,\omega}
=
\min\{q_{i,t}^{award},Q_{i,t}^{exec,\omega}\}.
\]

EV必须尊重逐车连接、充电功率、能量和离站约束，不得使用违反车辆约束的聚合快捷公式。

第一版理想化核验：

\[
d_{i,t}^{ver,\omega}=d_{i,t}^{true,\omega}.
\]

支付：

\[
\boxed{
P_t^{settle,\omega}
=
\sum_i\lambda_{i,t}^{award}d_{i,t}^{ver,\omega}\Delta t
}
\]

保留既有规则：

- 未交付部分不支付；
- 不设备用容量待命费；
- 不设额外少交付罚款；
- 超额交付的全部认可实际交付量进入支付，不自动按需求截断；
- Provider少交付量与系统服务缺口分开记录；
- BESS SOC按实际放电量更新；
- CL预算按实际削减量更新；
- EV逐车电量和后续任务按实际充电功率更新。

Query、REJECT、ACCEPT和未授标合同不改变资源状态。

少交付后是否在同一小时重启第二轮Query，研究文档已标记为尚待作者单独确认的流程默认项。若当前代码与“不重启、记录缺口后进入下一小时”的建议不一致，先在报告中指出差异，不得将建议写成已确认决定并擅自改动。不得自动把本小时缺口等量累加为下一小时欠账；下一小时需求仍由外部需求模块提供。

## 八、24小时状态传递与日末边界

每小时执行后：

- 更新BESS SOC；
- 更新CL剩余削减预算；
- 更新EV逐车电量、连接状态和未完成充电任务；
- 进入下一小时，重新申报、重新生成合同和重新计算参与条件。

不得每小时重置资源状态。不得在当前小时Query/Award时读取未来真实执行场景。

EV跨越24:00的未完成会话任务必须保留到下一日状态，不得直接删除。当前算法不做日级前瞻优化，日末终端价值尚未冻结；如代码需要该配置而研究规范未提供，应报告OPEN，不得自行增加终端奖励或惩罚。

## 九、代码审计和修改范围

重点检查但不限于：

- src/devices/pa_bgqa_participation.m
- src/devices/pa_seq_provider.m
- src/scenario/pa_bgqa_config.m
- src/scenario/pa_bgqa_model_status.m
- src/scenario/pa_bgqa_resource_fixture.m
- src/scenario/pa_bgqa_resource_config.m
- src/contracts/pa_bgqa_bounds.m
- Query调度器、Award组合求解器、执行器、Settlement、状态更新和24小时Runner
- 相关测试与测试配置

允许修改必要接口、Provider成本函数、申报资格检查、风险受限Award、组合界和测试。

禁止：

- 重写整个BGQA；
- 改变用户未修改的已确认研究规则；
- 重新引入备用容量支付；
- 添加少交付罚款；
- 让DSO读取Provider私有预计交付量或成本；
- 引入接受概率先验；
- 增加Bellman/DP/POMDP；
- 用合成参数冒充真实数据；
- 为了测试通过而放松物理约束；
- 将未确认建议写成作者已确认决定。

## 十、必须新增/更新的测试

至少测试：

1. 候选合同必须满足 \(q\leq\bar Q^{decl}\)。
2. 申报范围内合格合同不会因为已知物理不可行而返回经济REJECT。
3. Award后随机故障/降额仍可造成少交付。
4. Query不改变BESS、CL、EV物理状态。
5. ACCEPT不预留资源；多个备选合同中最终最多授标一份。
6. 合同量q、预计交付量d_hat、真实交付量d_true、核验交付量d_ver互不混淆。
7. 三类Provider成本都基于预计履约动作；EV使用J(d_hat)-J(0)。
8. 严格等于参与门槛时REJECT。
9. REJECT/ACCEPT价格区间端点为 [lambda_REJECT, lambda_ACCEPT)，且只对同合同、同状态成立。
10. 技术未决不更新价格界。
11. Award按有限场景平均实际支付最小化，而不是最坏场景支付最大化。
12. Award允许的缺额场景比例不超过显式配置的epsilon_risk。
13. 缺额场景比例与支付GAP容差使用不同配置字段。
14. 只有有效LB和满足风险约束的UB才能剪枝。
15. 无有效LB时不报告CERTIFIED。
16. 全部认可超额交付量按现行规则支付，不自动截断需求。
17. BESS、CL、EV按真实执行动作更新状态。
18. 连续24小时状态传递，不重置资源。
19. 改变未来真实执行扰动不影响此前在线决策。
20. DSO日志不泄漏Provider私有预计交付量、成本或机会价值。

所有合成测试参数必须明确标注为测试数据，不代表真实设备或市场参数。

## 十一、最终报告

生成：

\`BGQA_UNIFIED_24H_WORKFLOW_IMPLEMENTATION_REPORT.md\`

报告必须说明：

1. 原有代码流程和实际调用链。
2. 本轮逐项修改的文件和函数。
3. 申报资格如何传入候选合同和Query。
4. 三类Provider如何计算预计交付、直接成本、外部机会损失和参与反馈。
5. Query价格界的端点、适用条件和信息隔离。
6. 新Award目标与风险约束如何实现。
7. 组合LB/UB是否有数学有效性证明；若无，是否已关闭严格剪枝。
8. 执行、实际交付、支付和状态更新是否一致。
9. 24小时是否真正逐小时序贯运行。
10. 每个测试的PASS/FAIL及失败原因。
11. 尚未冻结的参数/规则如何阻止正式运行，是否有静默默认值。
12. 与研究规范仍有冲突的地方。

最终状态只能选择：

- **A：**流程结构和代码逻辑已实现；风险受限Award及组合界均有有效实现/证明；所有关键测试通过。
- **B：**主要流程已接入，但仍有未完成模块或需要显式配置的研究参数。
- **C：**只有接口或部分实现，主流程仍不完整。

不得仅凭测试通过就宣称数学模型有效。先审计，再修改，最后完整运行回归测试。
