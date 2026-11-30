# 2026-11-30 当前研究范围清理报告

**清理分支：** cleanup-24h-contract-value-20261130  
**清理基线：** f82b3f08cbabe6d22ac66eb4f13082f98a1170ff  
**范围：** 仅清理 gpt- 文档仓库；未修改 Flexibility MATLAB 代码、数据或实验产物。

## 1. 当前研究范围

- 研究时域：连续24小时，每小时一个采购时段。
- 研究对象：BESS、CL、EV 三类异质柔性资源。
- 系统级目标：满足24小时逐时段服务需求、资源物理约束和 AC 网络约束下，降低全天累计激励支付。
- 当前核心研究问题：有限反馈下，如何发现、评估和选择有价值的候选合同。
- 必须区分最终授标组合选择（Award/Selection）与下一次询价对象选择（Query/Scheduling）；是否联合成为主算法仍为 OPEN。
- 不把24小时、异质资源建模或已知报价下的普通最低成本组合优化单独宣称为创新。
- 现有 R3/v0.3 代码和结果只作为历史实现/实验基线，不代表新价值驱动算法已实现。

## 2. 从当前文件树删除的文件

| 删除文件 | 删除原因 |
|---|---|
| research/TSG_DESIGN_REVIEW_2026-11-29.md | 主体仍以长期 Episode、A2 稳态停止和旧 Rolling M-Cert 为前提；与当前24小时有限时域定义冲突。当前仍适用的报价/询价/日级问题已迁入24小时模型和 Q8。 |
| research/TSG_Rolling_M_Cert_Research_Framework.md | 早期 Rolling M-Cert 研究框架索引，已不再代表当前合同价值研究主线。 |
| research/TSG_Rolling_M_Cert_Unified_Framework.md | 原 v0.6 统一规范仍以 A2 长期稳态为主，并以 Rolling M-Cert 为核心；已由当前24小时价值驱动合同选择模型取代。 |
| research/修改意见.md | 旧数学模型修改意见索引，内容已被旧统一框架吸收，且不再对应当前核心研究问题。 |

删除仅作用于本清理分支。旧文件及历史内容仍可从 Git 提交历史恢复。

## 3. 更新的文件

- README.md：重写当前研究入口，突出24小时、全天累计激励支付和价值驱动合同发现/选择。
- REPOSITORY_GOVERNANCE.md：将24小时价值驱动合同选择模型设为唯一现行研究定义。
- research/TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md：更新为 v0.2，加入合同价值研究主线、Award/Query 两层决策、Essayeh et al. (2025) 最近似对照，并标记新算法尚未实现。
- research/TSG_Dynamic_Participation_Cost_Model.md：重写为当前24小时 Provider 私有成本与状态相关接受门槛子模型。
- question/Q8_QUERY_STOPPING_AND_INTERTEMPORAL_OBJECTIVE.md：改为合同价值、询价调度、停止规则和日级支付 OPEN 问题。
- question/README.md：新增合同价值定义、Award/Query 决策和概率先验等 P0 问题。
- idea.md：保留 DP/MDP/POMDP 未来想法，改为链接当前24小时研究定义。
- research/P0_R_Resource_Timeseries_Preparation.md、research/R1_Dynamic_A_Model_Freeze.md、research/R2_Dynamic_A_Data_Design.md：明确标记为历史开发记录。
- research/R3_Closure_Plan.md、research/R3_Model_Remediation_Amendment.md、research/R3_RESOURCE_REMEDIATION_REPORT.md、research/R3_RESOURCE_VALIDATION_REPORT.md、research/R3_V03_INTEGRATION_REPORT.md：明确标记为历史实现/实验记录，保留失败、网络越限和证据边界。

## 4. 保留的文件及原因

- research/TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md：唯一现行研究定义。
- research/TSG_Dynamic_Participation_Cost_Model.md：Provider 私有成本与接受门槛仍直接影响合同价值判断。
- question/README.md、question/Q8_QUERY_STOPPING_AND_INTERTEMPORAL_OBJECTIVE.md：记录当前尚未决定的合同价值、询价和日级优化问题。
- idea.md：此前明确要求保留的未来数学方法，不作为当前算法。
- P0/R1/R2/R3 历史记录：保留可复现的物理模型、数据和不利实验事实，不作为当前算法创新证据。

## 5. 尚未替作者决定的事项

1. “有价值合同”究竟以最终授标组合的边际价值为主，还是以询价信息/决策价值为主，或联合研究。
2. 若定义 Query Value，是否引入接受概率模型；当前没有已确认的概率先验。
3. 是否采用日级前瞻协调、何种 Oracle/有效界以及终端状态处理。
4. 合同粒度、报价域、价格更新函数和全局询价评分仍需后续研究。

本次清理没有把上述 OPEN 事项写成已确认算法，也没有修改 MATLAB 代码。
