# R3 v0.3 当前代码修复与再验收

2026-11-30，Asia/Shanghai。本轮执行附件指定的 [v0.3 / 7bb1f69](https://github.com/Fuyx661/gpt-/blob/7bb1f69c9bb306f4c8af4a00aea95082c74a27ec/research/TSG_Rolling_M_Cert_Unified_Framework.md)，不是重新冻结研究方向，也不开展正式算法优越性研究。

实现及全部新证据：[Flexibility c815ff3ffba8a1a93cf144e548a124bb39e78b9f](https://github.com/Fuyx661/Flexibility/blob/c815ff3ffba8a1a93cf144e548a124bb39e78b9f/artifacts/r3_v03_acceptance_20261130/R3_V03_ACCEPTANCE_REPORT.md)。起点为 f7e91314eeb4e3f22199369fa9114227f106c1e7。两个仓库均使用独立分支 `r3-v03-reacceptance-20261130`，未合并 main。gpt- 分支以 88d144d532b0305c46a919cbbdacd8221306346f 为基础，保留运行期间新增的 Q8 及索引；v0.6 统一框架 blob 没有改变。

## 本轮实际修复

1. main 后续合入的认证容量、二元网格入口与旧四状态回归共用 legacy 名称，导致旧资源状态和逐时段测试失败。新增 `pa_seq_historical_config / legacy_classified_v1` 显式历史入口，保留名义合同域、固定 Q、确认和历史门槛规则；当前默认二元入口及 v0.3 共同反馈适配器分别回测。历史拒绝原因没有进入 v0.3 在线策略。
2. 当前 v0.3 主闭环首个种子因统一结果结构缺少 `network_cert_count` 中止；实际未使用的严格网络认证计数及额度明确填 0，并新增 M/B3 汇总接口和真实接受查询关联检查。没有加入新的网络认证器或重新设计采购顺序。
3. 新实验不再把 base_commit 写死为历史提交；补齐 S0/S1/S2 逐时段公开候选合同和离线有效接受价格记录，保留不可履约合同及空价格。
4. 首次六项回归为四 PASS、两 FAIL，首次闭环和包装脚本异常均留档；原始 main 的资源状态五个子项另行重现并保存，修改分支对应检查通过。详见 [REPAIRS](https://github.com/Fuyx661/Flexibility/blob/c815ff3ffba8a1a93cf144e548a124bb39e78b9f/artifacts/r3_v03_acceptance_20261130/REPAIRS.md)。

上述是已有 R1/R2/v0.3 实现的兼容与可复现性修复，不能重复计算为新的模型或算法贡献。

## 实际验证

环境为 MATLAB R2025b 25.2.0.2998904、MATPOWER 8.1 和 Optimization Toolbox。

- 六项指定回归全部实际运行并通过；v0.3 物理、信息、价格/Oracle、ACN、因果性、二元/冻结协议专项通过。T18 论文编译和页面审查仍 NOT_VERIFIED。
- dynamic_A + r2_seeded、public_upper、time_shift、grid_common_v3。20 种子 × S0/S1/S2 × 24 个 1 h 时段，8,640 条资源、17,280 条车辆记录，720 次离站检查；独立残差统计未发现物理违规。
- 20 种子 × M/B3 × 24 h，40 个新闭环、960 期全部执行完成。M 仍为现有 master_default 顺序，B3 为共享协议的固定顺序。
- 20 个固定当前状态、2/4/10 档、两种顺序及 network_only 审查共 140 次；960 个记录状态重放公开预测/FNA/合同域，并额外实际重跑 seed 1 的 M/B3 两个完整闭环，一致性检查通过。
- 35,375 次主闭环询价未发现重复档位或在线原因标签泄漏；44 份 MAT 无损归档。源码、工具和产物哈希已核对到实际提交字节。

| 方法 | 无需采购 | 需采购且成功 | 采购失败 | 实际电压违规 | 累计承诺支付 | 查询数 |
| --- | --- | --- | --- | --- | --- | --- |
| M | 188 | 178 | 114 | 177 | 212.701006 | 17,469 |
| B3 | 188 | 178 | 114 | 177 | 212.701006 | 17,906 |

支付为合成货币。运行完成、采购成功、实际安全和证书通过分别统计；未按结果调整负荷、容量、经济系数、电压界或报价域。当前逐期支付、交付、查询及证书标签与历史同配置的 960 条记录一致，不能写成采购结果改善或算法优势。

主闭环逐轮残差共 36,323 条，其中只有 2,276 条对应获全局数值认证的离线 Oracle；其余比较使用私有需求松弛，U 依靠真实接受和 AC 可行见证构造，不冒充所有轮次均与精确 P* 比对。

## 证据与适用范围

完整 [报告、图表和复现命令](https://github.com/Fuyx661/Flexibility/blob/c815ff3ffba8a1a93cf144e548a124bb39e78b9f/artifacts/r3_v03_acceptance_20261130/R3_V03_ACCEPTANCE_REPORT.md)；[参数登记](https://github.com/Fuyx661/Flexibility/blob/c815ff3ffba8a1a93cf144e548a124bb39e78b9f/artifacts/r3_v03_acceptance_20261130/resource_parameter_registry.csv)；[新批次网络失败诊断](https://github.com/Fuyx661/Flexibility/blob/c815ff3ffba8a1a93cf144e548a124bb39e78b9f/artifacts/r3_v03_acceptance_20261130/network_failure_diagnosis.csv)；[manifest](https://github.com/Fuyx661/Flexibility/blob/c815ff3ffba8a1a93cf144e548a124bb39e78b9f/artifacts/r3_v03_acceptance_20261130/manifest.json)。旧报告、旧根目录参数/诊断及历史原始证据保留。

S0/S1/S2 使用私有权限验证资源执行，不是在线采购政策。同能量经济比较固定 1 kWh；不可履约时有限成本和价格留空，扩展门槛为正无穷。参数仍为来源分类明确的开发设计；本轮没有重新运行独立价格校准或核实全部原始文献，不宣称市场校准完成。

默认 FNA 总量是声明服务目标；其单期证书不能外推为仅满足电压的最小支付证明。普通 PF 失败不证明全域 AC 不可行，诊断未决样本保留。单期界和 24 h 累计支付不构成 v0.6 全周期证书。

本附件范围的修复与综合验收已完成。仍未完成：完整 Minimax Rolling M-Cert、v0.3 Provider 最终二元端点迁移、严格 AC 不可行认证、正式经济/数据校准及共享充电设施；v0.6 的恢复、稳态、有限停止、跨期合同身份及全周期证书保持原有研究状态。没有自行冻结这些定义。
