# 2026-12-07：Provider 级动态有效接受价格上下界

**状态：核心研究方向已确认；集合递推、边界有效性和询价评分仍 OPEN。未修改 MATLAB。**

> **2026-12-07 备用容量产品修订：**主模型已改为备用容量预订产品，按经核验的可用备用容量支付；未激活但可用仍支付。本文原先的 \(\tau^{econ}=(C+\kappa)/(q\Delta t)\) 是旧的按合同能量/数量结算口径，**不能直接作为新产品的接受价格阈值或价格界**。新阈值必须考虑经核验可用容量的条件分布、备用保持成本、预期激活成本及可能的激活补偿；相关概率/集合与公式仍 OPEN。本文保留 Provider 级相容集合和 ACCEPT/REJECT 更新的研究方向，但须按新产品重推。

## 1. 上下界对象

**当前主实验边界：**合同备用保持可行集合仅由 Provider 自身资源约束决定；不包含并网节点位置或 AC 网络可行性。网络约束属于实验完成后的扩展。

核心上下界仍是每个 Provider 对每份候选合同、每个小时的**状态相关有效备用容量接受价格**。不为 Provider 设置全天固定区间。

维护与 DSO 当前信息相容的联合集合：

\[
\mathcal B_{i,t}^{(r)}\subseteq\mathcal S_i\times\Theta_i,
\]

其中 \(s_{i,t}\) 是动态物理状态，\(\theta_i\) 是私有经济参数。私有参数是否日内固定、物理状态如何随激活和备用保持义务变化，按主模型假设处理；相关性存在时保留联合集合，不随意拆成独立区间。

对合同 \(c=(i,j,t,q)\)，\(q\) 表示预订备用容量，\(\mathcal F_{ij,t}^{res}\) 表示 Provider 当前能够保持该备用容量的物理状态集合。新产品下的候选有效接受价格阈值为：

\[
\tau_{ij,t}^{res,eff}
=
\inf\left\{\lambda:
\mathbb E_\omega[
\lambda A_{ij,t}^{ver,\omega}\Delta t
+R_{ij,t}^{act,\omega}
-C_{ij,t}^{hold}
-C_{ij,t}^{act,\omega}
\mid s,\theta
]\ge\kappa_i
\right\}.
\]

其中 \(R^{act}\) 是可能的激活补偿；是否设置仍 OPEN。若没有激活补偿，激活成本仍需纳入 Provider 的净收益条件。该阈值依赖条件可用容量分布/不确定集合，且可能还依赖备用保持约束；具体概率模型、成本函数和有效价格界尚未推导。

在上述阈值定义可计算、确定性且关于 \(\lambda\) 单调的前提下，合同级价格界候选为：

\[
\underline\tau_{ij,t}^{res,(r)}
=
\inf_{(s,\theta)\in\mathcal B_{i,t}^{(r)}
\cap(\mathcal F_{ij,t}^{res}\times\Theta_i)}
\tau_{ij,t}^{res,eff}(s,\theta),
\]

\[
\overline\tau_{ij,t}^{res,(r)}
=
\sup_{(s,\theta)\in\mathcal B_{i,t}^{(r)}
\cap(\mathcal F_{ij,t}^{res}\times\Theta_i)}
\tau_{ij,t}^{res,eff}(s,\theta).
\]

若交集为空，表示当前所有相容状态下该合同均无法保持备用容量。若只有部分相容状态物理可行，价格区间仅描述“备用保持物理可行条件下”的经济门槛范围，不能单独保证 ACCEPT。

## 2. ACCEPT/REJECT 更新

在确定性接受规则成立时，反馈按联合集合更新：

\[
\mathcal B^{A}
=
\left\{(s,\theta)\in\mathcal B:
s\in\mathcal F_{ij,t}^{res},\
\mathbb E_\omega[
\lambda A_{ij,t}^{ver,\omega}\Delta t
+R_{ij,t}^{act,\omega}
-C_{ij,t}^{hold}
-C_{ij,t}^{act,\omega}
\mid s,\theta
]\ge\kappa_i
\right\},
\]

\[
\mathcal B^{R}=\mathcal B\setminus\mathcal B^{A}.
\]

- 若该合同在所有相容状态下均可保持备用，REJECT 才能用于收紧该备用产品的经济接受价格范围；ACCEPT 表示该报价满足相应净收益条件。
- 若备用物理可行性不确定，REJECT 可能来自物理不可行或经济收益不足，不能直接收紧经济价格下界。
- 上述集合更新依赖确定性、单调接受规则及正确的备用保持/可用性/成本模型；若接受行为随机化，必须另建概率模型。
- 新的结算规则改变 Provider 的收入和接受条件，旧式 \(\lambda q\Delta t\ge C+\kappa\) 不能直接沿用。

## 3. 动态更新

- Query、REJECT 和未授标不改变物理状态。
- 只有实际执行后，才按 BESS SOC、CL 剩余预算、EV 逐车任务的状态方程传播状态集合。
- 私有参数集合通过有效反馈持续更新；下一小时结合新状态集合，为新合同重新计算价格界。
- 不同小时、不同合同数量或状态变化后的价格区间不能直接沿用；历史反馈应通过参数/联合信息集合传递，而非机械复制旧区间。

## 4. 如何使用

**Query：**优先考虑潜在最低接受价格较低、区间仍有不确定性，且对服务需求和未来资源状态有用的合同。若物理可行性已确认，报价低于价格下界意味着确定经济拒绝；报价达到上界意味着经济接受条件满足。具体排序先作为启发式，不在没有接受概率时声称期望信息价值。

**Award：**价格界不替代授标优化。只从已 ACCEPT 合同中选择，使用已锁定的备用容量报价，并联合考虑经核验可用容量分布、逐小时服务缺口机会约束、允许超额预订、每小时授标限制及实际激活后的未来资源状态。

## 5. 与日级总支付上下界的区别

Provider 级价格界是当前核心的询价信息工具；24小时总支付 LB/UB 是另一层可选的全局最优性评价/剪枝证书。二者可在后续研究中衔接，但不能混为同一种上下界，也不能用日级支付界替代 Provider 价格区间。

**下一步：**推导 BESS、CL、EV 的合同物理可行集合和价格界计算式；验证 ACCEPT/REJECT 集合更新的覆盖性；再设计并评估 Bound-guided Query 规则。