# GPT 对话知识库

用于保存与 GPT 交流中产生的有价值内容，将重要讨论沉淀为可检索、可复用的个人知识。

## 当前 TSG 研究主线

**研究背景：**协调 BESS、CL、EV 三类异质资源，在连续24小时、1小时粒度下开展逐时柔性合同采购。Provider 自主申报聚合柔性，DSO 设计合同数量和单位交付价格，Provider 只返回 ACCEPT/REJECT；执行阶段可能发生随机少交付，资源状态跨小时演化。

**当前核心研究问题：**在 Provider 真实物理状态、私有成本和参与阈值不公开的条件下，DSO 如何利用有限 ACCEPT/REJECT 反馈发现和选择合同，在满足逐时柔性需求的同时降低24小时累计实际交付支付。

- **唯一现行数学模型：**[24小时有限时域柔性采购模型](research/TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md)。
- **2026-12-09 正式决定（优先适用）：**[按实际交付量结算与 Provider 动态参与阈值](research/2026-12-09_ACTUAL_DELIVERY_SETTLEMENT_AND_DYNAMIC_PARTICIPATION_THRESHOLD.md)。支付统一按认可的实际交付量计算；不再按核验可用备用容量支付，不支付未交付部分，不设独立待命费或额外少交付罚款。Provider 根据当前私有参数计算动态参与阈值，并判断参与收益减成本是否严格大于该阈值。
- **超额采购：**保留此前允许总授标量超过当期需求的方向。按当前实际交付结算规则，已授标合同的全部认可实际交付量进入支付；超额交付是否设置需求/结算上限仍 OPEN。
- **Provider 参与与价格界：**[Provider 级动态接受价格上下界](research/2026-12-07_PROVIDER_LEVEL_DYNAMIC_ACCEPTANCE_PRICE_BOUNDS.md)。每个 Provider、合同数量和小时的有效接受边界需与动态参与阈值及实际交付支付模型一致；DSO 只能从 ACCEPT/REJECT 反馈学习，不能直接读取阈值。
- **随机场景：**[24小时随机执行场景设置](research/场景设置.md)。BESS PCS 正常/降额/故障三状态 Markov；CL 生产正常/受限两状态 Markov；EV 使用完整车辆会话块重采样。场景参数和权重仍需数据校准。
- **三类资源参数处理：**[参数提取与数据处理规范](research/参数.md)。分别规定 M5BAT、工业负荷/需求响应数据和 ACN-Data 的清洗、状态识别、参数估计及验证流程；目前数据处理与数值校准仍 OPEN。
- **信息结构与决策时序：**[Information Structure & Decision Timeline](research/TSG_INFORMATION_STRUCTURE_AND_DECISION_TIMELINE.md)。Provider 申报、DSO 设计合同、二元反馈、授标、执行、实际交付核验和状态更新严格分开。
- **单小时采购流程：**[询价采购](research/询价采购.md)。Query、Award、Execution、Settlement 是不同阶段；Query/Award 算法与停止规则仍待作者继续讨论。
- **Provider 私有成本模型：**[动态参与成本与阈值](research/TSG_Dynamic_Participation_Cost_Model.md)。参与阈值按 Provider 当前参数动态计算；具体收益、成本和阈值函数及校准仍 OPEN。
- **2026-12-08 Bellman 决定：**当前实验不使用 Bellman/DP；Markov 物理/随机状态转移继续保留。实验完成后再评估 Bellman。
- **主实验网络边界：**采用理想化网络假设，不考虑节点位置、AC 潮流、电压或线路约束；网络扩展延期。
- **Query/Award：**作者已确认研究下一次询价对象选择与最终授标组合选择，但具体价值定义、排序、停止规则和算法尚未冻结；本次 2026-12-09 更新没有替作者作出决定。
- **日级支付上下界：**作为后续辅助理论研究；必须基于实际交付支付目标重新定义和证明，不能沿用旧备用容量支付公式。
- **最接近的合同组合研究：**Essayeh et al. (2025), [Optimising flexibility procurement in local flexibility markets under stochastic availability of participants](https://doi.org/10.1016/j.segan.2025.102061)。用于对照随机可用性与成本—可靠性采购，不代表其支付规则与本研究相同。
- **Bellman / HMM / POMDP：**不属于当前主算法；Markov 只用于资源随机运行状态转移。

## 早期资源建模与数据准备

以下文档记录较早阶段的资源模型和数据设计，不构成当前算法的实现或验证证据：

- [资源时序准备历史记录](research/P0_R_Resource_Timeseries_Preparation.md)
- [R1 资源模型历史记录](research/R1_Dynamic_A_Model_Freeze.md)
- [R2 数据设计历史记录](research/R2_Dynamic_A_Data_Design.md)

## 仓库治理

- [仓库研究规范与内容治理规则](REPOSITORY_GOVERNANCE.md)：当前唯一研究定义以24小时实际交付结算的柔性合同采购模型为准；历史规则必须明确标记为 SUPERSEDED。
- 只有作者明确确认的事项才能标为 CONFIRMED；研究设想、模型公式和算法方案必须区分 PROVISIONAL、OPEN、IMPLEMENTED 和 VERIFIED。
- 失败样本、服务缺口和不利结果必须保留；不能把采购失败导致的低支付当成算法优势。
- 只有作者明确确认数学模型可行并授权后才进入 MATLAB 代码阶段；写入 GitHub 不构成代码授权。
