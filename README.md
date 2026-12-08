# GPT 对话知识库

用于保存与 GPT 交流中产生的有价值内容，将重要讨论沉淀为可检索、可复用的个人知识。

## 当前 TSG 研究主线

**研究背景：**协调 BESS、CL、EV 三类异质资源在连续24小时内预订向上有功备用柔性容量；在随机可用性和有限反馈下控制逐小时服务缺口风险，降低全天累计期望备用容量支付。

**当前核心研究问题：**在 Provider 每小时申报聚合可用柔性、真实执行能力/私有成本/接受门槛不公开且询价仅返回 ACCEPT/REJECT 的条件下，DSO 如何通过有限反馈选择备用容量合同，允许按可靠性需要超额预订，并按经核验的实际可用容量支付（未激活但可用仍支付），从而降低24小时期望支出并控制服务缺口风险。

- **唯一现行研究定义：**[24小时价值驱动备用容量合同发现与选择：数学模型和实验方案](research/TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md)。24小时、1小时粒度、Provider 申报 + DSO 设计备用合同 + ACCEPT/REJECT + Query/Award 联合研究已确认；允许超额预订，按经核验可用容量支付，日级目标为期望备用容量支付，服务缺口采用逐小时机会约束框架。风险参数、核验、激活结算、具体算法、日级前瞻和证书仍 OPEN。
- **2026-12-08 Bellman 决定：**当前实验不使用 Bellman/DP 递推；Markov 物理/随机状态转移继续保留。Bellman 是否用于后续跨时段决策，待当前实验完成后重新评估。详见[决定记录](research/2026-12-08_BELLMAN_DEFERRED_UNTIL_AFTER_EXPERIMENT.md)。
- **主实验网络边界（2026-12-07）：**采用理想化网络假设，不考虑节点位置、AC 潮流、电压或线路约束；网络感知采购与最终 AC 验证延期至核心实验完成后，见[实验完成后的扩展方向](idea/实验完成后的扩展方向.md)。
- **2026-12-07 Provider 级动态接受价格上下界（当前核心方向）：**[Provider 级动态有效接受价格上下界](research/2026-12-07_PROVIDER_LEVEL_DYNAMIC_ACCEPTANCE_PRICE_BOUNDS.md)。为每个 Provider 的每份备用容量合同、每个小时，根据隐藏状态/私有参数相容集合计算状态相关接受价格界；用 ACCEPT/REJECT 更新集合，指导询价。由于支付改为按经核验可用容量结算，原接受阈值和价格界公式必须重推，集合覆盖性与资源级公式仍 OPEN。
- **2026-12-06 日级总支付上下界（辅助/独立层）：**[日级上下界四项缺口的处理方案](research/2026-12-06_DAILY_BOUND_GAP_RESOLUTION.md)。W&S、非预见性松弛和完整可行策略仍可用于研究全局支付证书，但不是当前 Provider 级询价价格界的替代物；严格日级 UB 仍 OPEN。
- **2026-12-06 统一研究路线综合评审与修订：**[24小时部分可观测动态采购——统一研究路线评审与修订稿](research/2026-12-06_UNIFIED_RESEARCH_ROUTE_REVIEW_AND_AMENDMENT.md)。该文保留 Markov、Set-Membership、Bellman、日级上下界及 OCP 的历史理论评议；其中 Bellman 方案已于2026-12-08 明确延期至当前实验完成后再评估，不属于当前实验算法。
- **2026-12-03 文献精读与策略价值上下界设计：**[日级策略价值上下界的文献精读与统一设计](research/2026-12-03_POLICY_VALUE_BOUNDS_LITERATURE_REVIEW.md)。基于 Laur、Shapiro、Brown、Feng、Lovejoy 等文献，明确以非预见策略的剩余成本价值为上下界对象；W&S/信息松弛提供下界候选，可执行非预见策略提供上界候选。严格日级上界仍需可行补救或风险约束。
- **2026-12-03 统一日级支付界研究记录（历史方向）：**[统一日级支付上下界：同时服务最优性评价与 Query/Award 决策](research/2026-12-03_UNIFIED_DAILY_PAYMENT_BOUNDS_QUERY_AWARD_FRAMEWORK.md)。该记录保留全局剩余成本界的研究问题；2026-12-07 已明确 Provider 级动态接受价格界才是当前询价核心，两类界分层处理。
- **2026-12-07 备用容量采购决定：**[随机可用性下的24小时备用柔性容量采购决定](research/2026-12-07_STOCHASTIC_AVAILABILITY_RESERVE_CAPACITY_PROCUREMENT_DECISION.md)。记录允许超额预订、按经核验可用容量支付、未激活但可用仍支付、实际激活与状态更新分离，以及尚待解决的核验和风险参数。
- **Stage 2.3（方案 A + C）：**[Baseline-based Flexibility Declaration & Reliability Modeling](research/TSG_STAGE_2_3_BASELINE_BASED_DECLARATION_AND_RELIABILITY_MODEL.md)。已细化基线式向上备用容量、申报、可用性核验、激活计量和历史可靠性接口；未激活容量核验、可靠性估计器和激活结算仍 OPEN。
- **信息结构与决策时序（方案 C）：**[Information Structure & Decision Timeline](research/TSG_INFORMATION_STRUCTURE_AND_DECISION_TIMELINE.md)。每小时聚合申报、历史可用性评价、预订量/可用量/激活量分离已确认；可用容量核验、风险参数和激活结算仍 OPEN。
- **Provider 私有成本子模型：**[24小时采购中的私有成本与状态相关接受门槛](research/TSG_Dynamic_Participation_Cost_Model.md)。成本公式和参数仍需审计与校准。
- **OPEN 问题：**[24小时价值驱动合同选择的待决事项](question/README.md)，包括最终合同组合选择、下一次询价对象选择、日级 Oracle 和终端边界。
- **最接近的合同组合研究：**Essayeh et al. (2025), [Optimising flexibility procurement in local flexibility markets under stochastic availability of participants](https://doi.org/10.1016/j.segan.2025.102061)。必须进行逐项对比，不得把已知报价下的最低成本组合选择本身作为创新。
- **未来方法想法：**[idea.md](idea.md) 保留 DP、MDP/POMDP 等备选工具；Bellman 明确列为实验完成后的待定选项，不进入当前实验。[马尔可夫专题讨论](idea/马尔可夫/README.md)中的 Markov 物理状态建模继续保留。

## 早期资源建模与数据准备

以下文档记录较早阶段的资源模型和数据设计，不构成当前价值驱动合同选择算法的实现或验证证据：

- [资源时序准备历史记录](research/P0_R_Resource_Timeseries_Preparation.md)
- [R1 资源模型历史记录](research/R1_Dynamic_A_Model_Freeze.md)
- [R2 数据设计历史记录](research/R2_Dynamic_A_Data_Design.md)

## 仓库治理

- [仓库研究规范与内容治理规则](REPOSITORY_GOVERNANCE.md)：当前唯一研究定义以24小时随机可用性备用容量合同选择模型为准；旧方案只能作为历史证据。
- 只有作者明确确认的事项才能标为 CONFIRMED；研究设想、模型公式和算法方案必须区分 PROVISIONAL、OPEN、IMPLEMENTED 和 VERIFIED。
- 失败样本、网络违规和不利结果必须保留；不能把采购失败导致的低支付当成算法优势。
- 本轮清理记录：[2026-11-30 当前研究范围清理报告](research/2026-11-30_RESEARCH_SCOPE_CLEANUP.md)。
- **代码阶段审批闸门：**只有作者明确确认数学模型可行并授权后才进入 MATLAB 代码阶段；“继续讨论”或“写入 GitHub”不构成代码授权。详见 [仓库治理规则第8节](REPOSITORY_GOVERNANCE.md#8-作者确认闸门模型确认前禁止进入代码阶段)。
- **最新 EV 模型评阅：**[M1-EV 执行分配与跨日状态模型评阅](idea/马尔可夫/06_M1-EV执行分配与跨日状态模型评阅.md)。该方案仍为 PROVISIONAL，尚待作者评阅确认。
