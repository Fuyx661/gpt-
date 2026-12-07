# GPT 对话知识库

用于保存与 GPT 交流中产生的有价值内容，将重要讨论沉淀为可检索、可复用的个人知识。

## 当前 TSG 研究主线

**研究背景：**协调 BESS、CL、EV 三类异质资源在连续24个小时内的采购决策，降低全天累计激励支付。

**当前核心研究问题：**在 Provider 每小时申报聚合可用柔性、DSO 利用历史履约评价可靠性（方案 C），但真实物理能力、履约成本和接受门槛不公开、询价仅返回 ACCEPT/REJECT 的条件下，如何发现、评估和选择有价值的候选合同。

- **唯一现行研究定义：**[24小时价值驱动合同发现与选择：数学模型和实验方案](research/TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md)。24小时、1小时粒度、全天累计激励支付目标，以及“Provider 申报 + DSO 设计合同 + ACCEPT/REJECT + Query/Award 联合研究”已确认；具体价值函数、协调算法、日级前瞻和证书仍为 OPEN。
- **2026-12-07 Provider 级动态接受价格上下界（当前核心方向）：**[Provider 级动态有效接受价格上下界](research/2026-12-07_PROVIDER_LEVEL_DYNAMIC_ACCEPTANCE_PRICE_BOUNDS.md)。为每个 Provider 的每份合同、每个小时，根据隐藏状态/私有参数相容集合计算状态相关价格界；用 ACCEPT/REJECT 更新集合，指导询价；授标仍基于已接受合同的实际报价。集合覆盖性与资源级公式仍 OPEN。
- **2026-12-06 日级总支付上下界（辅助/独立层）：**[日级上下界四项缺口的处理方案](research/2026-12-06_DAILY_BOUND_GAP_RESOLUTION.md)。W&S、非预见性松弛和完整可行策略仍可用于研究全局支付证书，但不是当前 Provider 级询价价格界的替代物；严格日级 UB 仍 OPEN。
- **2026-12-06 统一研究路线综合评审与修订：**[24小时部分可观测动态采购——统一研究路线评审与修订稿](research/2026-12-06_UNIFIED_RESEARCH_ROUTE_REVIEW_AND_AMENDMENT.md)。整合 Markov、Set-Membership、Bellman、日级上下界及 OCP；修正标准 POMDP 与无概率集合估计的冲突，并明确期望目标/鲁棒目标仍需作者决定。
- **2026-12-03 文献精读与策略价值上下界设计：**[日级策略价值上下界的文献精读与统一设计](research/2026-12-03_POLICY_VALUE_BOUNDS_LITERATURE_REVIEW.md)。基于 Laur、Shapiro、Brown、Feng、Lovejoy 等文献，明确以非预见策略的剩余成本价值为上下界对象；W&S/信息松弛提供下界候选，可执行非预见策略提供上界候选。严格日级上界仍需可行补救或风险约束。
- **2026-12-03 统一日级支付界研究记录（历史方向）：**[统一日级支付上下界：同时服务最优性评价与 Query/Award 决策](research/2026-12-03_UNIFIED_DAILY_PAYMENT_BOUNDS_QUERY_AWARD_FRAMEWORK.md)。该记录保留全局剩余成本界的研究问题；2026-12-07 已明确 Provider 级动态接受价格界才是当前询价核心，两类界分层处理。
- **2026-12-01 交互机制决定：**[Provider 申报 + DSO 设计合同 + 联合询价与授标](research/2026-12-01_PROVIDER_DECLARATION_AND_DSO_DESIGNED_CONTRACT_DECISION.md)。明确申报的可靠性语义、合同由谁设计、ACCEPT 后是否自动授标，以及哪些算法事项仍待研究。
- **Stage 2.3（方案 A + C）：**[Baseline-based Flexibility Declaration & Reliability Modeling](research/TSG_STAGE_2_3_BASELINE_BASED_DECLARATION_AND_RELIABILITY_MODEL.md)。已选择基线式向上柔性产品；名义预测基线、申报、计量和可靠性接口已细化，基线责任方、可靠性估计器、欠交付结算仍 OPEN。
- **信息结构与决策时序（方案 C）：**[Information Structure & Decision Timeline](research/TSG_INFORMATION_STRUCTURE_AND_DECISION_TIMELINE.md)。每小时聚合申报与历史履约评价已确认；具体可靠性估计、申报机制、风险约束和结算仍为 OPEN。
- **Provider 私有成本子模型：**[24小时采购中的私有成本与状态相关接受门槛](research/TSG_Dynamic_Participation_Cost_Model.md)。成本公式和参数仍需审计与校准。
- **OPEN 问题：**[24小时价值驱动合同选择的待决事项](question/README.md)，包括最终合同组合选择、下一次询价对象选择、日级 Oracle 和终端边界。
- **最接近的合同组合研究：**Essayeh et al. (2025), [Optimising flexibility procurement in local flexibility markets under stochastic availability of participants](https://doi.org/10.1016/j.segan.2025.102061)。必须进行逐项对比，不得把已知报价下的最低成本组合选择本身作为创新。
- **未来方法想法：**[idea.md](idea.md) 保留有限时域 DP、MDP/POMDP 等备选工具；[马尔可夫专题讨论](idea/马尔可夫/README.md) 记录 Markov、HMM、POMDP 与24小时柔性采购的适用性；这些不是当前已选算法。

## 历史实现与实验记录

以下文件保留早期资源建模、数据准备和 R3/v0.3 MATLAB 验证证据。它们是历史实现/实验记录，不是当前价值驱动合同选择算法的实现证明：

- [R3 综合验证与问题修复](research/R3_Closure_Plan.md)
- [R3 v0.3 集成报告](research/R3_V03_INTEGRATION_REPORT.md)
- [R3 资源修复报告](research/R3_RESOURCE_REMEDIATION_REPORT.md)
- [R3 资源验证报告](research/R3_RESOURCE_VALIDATION_REPORT.md)
- [资源时序准备历史记录](research/P0_R_Resource_Timeseries_Preparation.md)
- [R1 资源模型历史记录](research/R1_Dynamic_A_Model_Freeze.md)
- [R2 数据设计历史记录](research/R2_Dynamic_A_Data_Design.md)

## 仓库治理

- [仓库研究规范与内容治理规则](REPOSITORY_GOVERNANCE.md)：当前唯一研究定义以24小时价值驱动合同选择模型为准；旧方案只能作为历史证据。
- 只有作者明确确认的事项才能标为 CONFIRMED；研究设想、模型公式和算法方案必须区分 PROVISIONAL、OPEN、IMPLEMENTED 和 VERIFIED。
- 失败样本、网络违规和不利结果必须保留；不能把采购失败导致的低支付当成算法优势。
- 本轮清理记录：[2026-11-30 当前研究范围清理报告](research/2026-11-30_RESEARCH_SCOPE_CLEANUP.md)。
- **代码阶段审批闸门：**只有作者明确确认数学模型可行并授权后才进入 MATLAB 代码阶段；“继续讨论”或“写入 GitHub”不构成代码授权。详见 [仓库治理规则第8节](REPOSITORY_GOVERNANCE.md#8-作者确认闸门模型确认前禁止进入代码阶段)。
- **最新 EV 模型评阅：**[M1-EV 执行分配与跨日状态模型评阅](idea/马尔可夫/06_M1-EV执行分配与跨日状态模型评阅.md)。该方案仍为 PROVISIONAL，尚待作者评阅确认。
