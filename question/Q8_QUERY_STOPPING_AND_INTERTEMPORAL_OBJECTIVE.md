# Q8：24小时价值驱动合同选择、询价调度与日级支付

**记录日期：2026-11-30**  
**状态：Provider 申报 + DSO 设计合同 + ACCEPT/REJECT 的交互架构已确认；Query 与 Award 联合研究方向已确认；价值函数、协调算法和日级证书仍 OPEN。**  
**适用规范：**[24小时价值驱动合同发现与选择模型](../research/TSG_24H_FINITE_HORIZON_MODEL_AND_EXPERIMENT_PLAN.md)。

## 1. 当前已确认的研究背景、目标与合同交互方式

- 研究时域为连续24小时，每小时一个采购时段。
- 协调 BESS、CL、EV 三类异质资源的采购决策。
- 系统级目标为满足24小时各时段服务需求、资源物理约束及 AC 网络约束下，降低全天累计激励支付。
- 每小时独立询价、独立授标；BESS SOC、CL 剩余预算和 EV 充电任务跨小时连续演化。
- 方案 C：每小时聚合可用柔性申报与历史实际履约评价可用于 DSO 决策；真实物理能力、内部状态、私有成本和接受门槛仍不公开。询价只返回 ACCEPT/REJECT，技术未决单独记录。详见[信息结构与决策时序](../research/TSG_INFORMATION_STRUCTURE_AND_DECISION_TIMELINE.md)。
- 当前创新研究重点是：如何识别、评估和选择有价值的候选合同，而不是单纯按价格排序。
- **合同交互架构已确认：**Provider 每小时申报聚合可用柔性；DSO 结合申报和历史实际交付评价可靠性，主动设计合同数量与激励报价；Provider 只返回 ACCEPT/REJECT。申报不是绝对履约保证，也不是仅供参考；可靠性评价不等于接受概率。详细决定见[2026-12-01 交互机制确认记录](../research/2026-12-01_PROVIDER_DECLARATION_AND_DSO_DESIGNED_CONTRACT_DECISION.md)。

## 2. 必须区分的两层合同决策

### Q8.1：最终应该授标哪些合同？（Award/Selection）

输入是已经获得有效 ACCEPT 的合同集合。需要决定哪些合同组成最终采购组合，考虑：

- 当期柔性需求；
- 单 Provider 每小时最多授标一份合同；
- 资源物理可行性；
- AC 网络可行性；
- 当前支付；
- 可靠交付及短缺风险（估计和风险约束 OPEN）；
- 授标执行对后续 SOC、CL 预算和 EV 充电任务的影响；
- 对24小时累计支付的影响。

候选方向：定义合同加入当前候选集合后，对最优剩余采购成本或可行组合的边际改善。该定义依赖一个可计算的剩余时域优化问题，当前日级 Oracle 尚未完成。

### Q8.2：下一次应该询问哪份合同？（Query/Scheduling）

输入是当前公开信息、已接受合同、历史 ACCEPT/REJECT、当前聚合申报、历史履约可靠性估计和网络评估结果。需要决定下一次询问哪个 Provider 的哪份合同。

候选方向包括：

- 对最终低支付组合的潜在贡献；
- 对当前不可行/未满足需求的改善能力；
- 对 AC 网络可行性的潜在贡献；
- 对未来资源状态和剩余时域支付的影响；
- 询价后能否缩小有效支付界或改变候选组合。

**重要边界：**当前没有已确认的 Provider 接受概率先验。历史履约率不等于接受概率。因此不能直接用未经建模的 ACCEPT 概率计算期望 Query Value。可以研究基于有效上下界、最坏情况改善、乐观候选组合或其他不依赖概率先验的评分。

### Q8.3：论文核心算法应如何联合两层决策？（研究方向已确认，具体方法 OPEN）

作者已选择联合研究合同发现与最终授标：

- Query/Scheduling：DSO 主动设计候选合同和报价，选择下一次询问哪个 Provider 的哪份合同；
- Award/Selection：从已获得有效 ACCEPT 的合同中选择最终授标组合；
- 两层通过同一个24小时累计激励支付目标、同一信息集和跨时段资源状态转移协调。

“联合”不代表把询价和授标混成同一个变量：询价本身不消耗资源、不产生授标支付；只有授标并执行才改变 BESS SOC、CL 预算和 EV 任务。仍需研究 Award Value、Query Value 的严格定义及协调算法。不得把尚未实现的候选机制写成当前贡献。

## 3. 报价更新与询价调度必须分开

- **个体报价更新器：**决定同一 Provider—同一合同在 REJECT 后如何更新下一次报价。
- **全局询价调度器：**决定下一次询问谁、询问哪份合同及其顺序。
- 其他 Provider 的反馈可以影响全局询价优先级，但不能直接改变当前 Provider 的报价金额。
- ACCEPT 锁定该合同当期报价；不得对同一份已接受合同继续降价。
- 资源状态只因实际授标执行而变化，询价、拒绝和未授标不消耗物理资源。

个体报价更新函数、全局调度评分、报价域和最小价格分辨率仍需设计与公平消融。

## 4. 单小时询价停止与全天支付评价

- 单小时 GAP 只能评价当前固定状态下的局部采购质量，不能证明全天累计支付最优。
- 单小时搜索可在达到经确认的局部质量条件、有效查询机会耗尽或其他经作者确认的操作规则下停止。
- 全天在完成第24小时后结束，不使用长期稳态停止条件。
- 失败采购、服务不足或 AC 越限不能作为低支付成功结果。

## 5. 日级 Oracle 与支付界

逐小时局部下界不能直接相加作为日级下界。候选方向：

- 离线全信息日级 Oracle：联合优化24小时合同选择和资源状态转移，作为理想参考。
- 日级松弛下界：必须从同一跨24小时耦合模型构造，并证明放松后的可行域包含原问题可行域。
- 日级 AC 可行上界：必须来自一条完整24小时、每小时需求达标、资源物理可行且逐小时 AC 验证通过的实际轨迹。

日级 Oracle、下界、上界及其可计算性仍 OPEN；当前代码没有实现日级全局最优证书。

## 6. 日末边界（OPEN）

- BESS 第25个状态及日末 SOC 的运行含义；
- CL 剩余日内预算如何解释；
- 跨越24:00的 EV 会话如何保留未完成充电任务；
- 是否需要终端约束或终端价值。

不得未经运行依据强制循环 SOC，也不得擅自假设 CL 预算恢复。

## 7. 最接近的文献对照

- Essayeh et al. (2025), “Optimising flexibility procurement in local flexibility markets under stochastic availability of participants,” *Sustainable Energy, Grids and Networks*. DOI: [10.1016/j.segan.2025.102061](https://doi.org/10.1016/j.segan.2025.102061)。已知报价和随机可用性下的 Provider 组合选择。
- Charalampopoulos et al. (2025), “A Competitive Posted-Price Mechanism for Online Budget-Feasible Auctions,” ACM EC. DOI: [10.1145/3736252.3742668](https://doi.org/10.1145/3736252.3742668)。私有成本和二元反馈下的在线 posted-price 采购。
- Laur et al. (2020), “Optimal Procurement of Flexibility Services within Electricity Distribution Networks,” *European Journal of Operational Research*. DOI: [10.1016/j.ejor.2018.11.031](https://doi.org/10.1016/j.ejor.2018.11.031)。DSO 多阶段柔性采购。

这些论文是对比入口，不代表已经证明研究空白。需要逐篇全文精读并比较模型和算法。
