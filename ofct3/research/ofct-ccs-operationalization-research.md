# OFCT CCS v0.2 操作化研究底稿

> 研究日期：2026-07-17
> 资料范围：原始论文、数据发布方说明、官方数据记录、作者/项目代码仓库及其许可证。
> 目的：决定 `CCS = (D × G × R × T)^(1/4)` 是否已经具备可预注册、可复现、可被否定的操作定义。
> 结论：**D 可以冻结；G 可以作为受限的功能连接量冻结；R 只能在有刺激标签的内容范式中冻结，不能跨状态数据集通用；T 的独立构念尚不可识别，不应伪冻结。因此 v0.2 不应把四项几何平均作为确认性主指标。**

> 架构校准（2026-07-22）：本研究只评估 B-01 的近端神经测量桥接，不测量或证明灵魂因子（SF）本身。SF 的现行本体定位以[本体决议 003](../ONTOLOGY-DECISION-003.md)和[底层架构 v0.3](../OFCT-core-architecture-v0.3.md)为准：它与当前宇宙共同产生，生命前处于零耦合状态。

## 1. 决策摘要

| 项目 | v0.2 决策 | 理由 |
|---|---|---|
| `D` 分化 | **冻结** | 有原始论文、作者补充代码和明确的可复现数据变换 |
| `G` 整合/连接 | **条件冻结** | `debiased squared wPLI` 可复现且有官方代码；但它只测非零相位滞后功能连接，不测因果整合 |
| `R` 循环/重现 | **仅内容范式冻结** | 时间泛化矩阵需要试次级内容标签；不能在无任务的睡眠/麻醉静息数据上计算同一构念，且不能单独证明因果反馈 |
| `T` 连续性 | **不冻结** | 候选量会与 R 的持续表征、D 的时间结构或 G 的动态连接重叠；尚无独立、跨范式可识别的操作量 |
| 四项几何平均 | **暂停确认性使用** | 状态数据与内容数据无法提供同一组 D/G/R/T；把缺失或异构构念强行填入会制造不可比较分数 |
| v0.2 主产品 | **组件级验证协议** | 分别验证 D、G 与内容范式 R；T 作为开放构念；不宣称 CCS 是 SF 读数 |

关键科学判断是：**“可计算”不等于“构念已识别”。** 当前最大问题不是缺少一个公式，而是 R、T 在不同数据类型中代表不同现象。若在结果出现前不能说明它们分别测什么、在哪些数据中存在、与其他分量如何区分，就不应为了维持四因子理论外观而冻结数值。

## 2. 可用数据集、格式与许可

### 2.1 首选状态数据：OpenNeuro `ds005620`（propofol + 自发 EEG/TMS-EEG）

- 准确名称：*A repeated awakening study exploring the capacity of complexity measures to capture dreaming during propofol sedation*。
- 固定版本：OpenNeuro `ds005620`, snapshot `1.0.0`，DOI [10.18112/openneuro.ds005620.v1.0.0](https://doi.org/10.18112/openneuro.ds005620.v1.0.0)。
- 原始论文：Bajwa 等，[Scientific Reports (2025)](https://www.nature.com/articles/s41598-025-12695-z)。
- 样本：论文报告 20 名完成者；92 段自发 EEG（清醒 40、镇静 52）和 55 段 TMS-EEG（清醒 17、镇静 38）。52 次镇静唤醒中有 24 次“有体验”、5 次“无体验”、23 次无法得到可靠报告。
- 数据树差异：OpenNeuro 当前包含 21 个 subject 目录；执行前必须用 `participants.tsv` 与论文排除记录解释第 21 个目录，不能把文件夹数直接当分析样本数。
- 格式：BIDS EEG；BrainVision `.eeg/.vhdr/.vmrk`，配套 TSV/JSON；约 83 GB。官方镜像说明见 [README](https://github.com/OpenNeuroDatasets/ds005620/blob/1.0.0/README.txt)。
- 获取：公开直接下载，无需研究申请；可经 [OpenNeuro 页面](https://openneuro.org/datasets/ds005620/versions/1.0.0)、CLI、DataLad 或公开 S3 获取。
- 许可：**存在冲突**。`dataset_description.json` 标 `CC0`，同一 snapshot 的 README 写 `CC-BY-4.0`，且没有单独 LICENSE 消除冲突。研究分析可直接进行；再分发时应采用保守做法，保留完整署名与出处，并向作者/OpenNeuro确认最终许可。
- 用途：H1 的清醒/镇静状态比较、TMS-EEG 的 PCI/PCIst 对照、以及镇静内即时体验报告的探索性分析。
- 限制：类别严重不平衡；“无法报告”不等于“无体验”；论文也发现 LZc 与 PCIst 未能区分镇静中的有/无梦报告，不能用状态标签替代体验本身。

### 2.2 独立状态数据：OpenNeuro `ds003768`（清醒/自然睡眠 EEG-fMRI）

- 准确名称：*Simultaneous EEG and fMRI signals during sleep from humans*。
- 固定版本：OpenNeuro `ds003768`, snapshot `1.0.13`，DOI [10.18112/openneuro.ds003768.v1.0.13](https://doi.org/10.18112/openneuro.ds003768.v1.0.13)。
- 数据论文：[Gu 等, Data in Brief (2023)](https://doi.org/10.1016/j.dib.2023.109059)。
- 样本与标签：33 名健康参与者；静息清醒和睡眠扫描；每 30 秒标注 `w`、N1、N2、N3，另有 `uncertain`、`unscorable`。
- 格式：BIDS 1.4.1；32 通道 MR-compatible EEG，5000 Hz，BrainVision；同步 fMRI/T1 为 NIfTI；睡眠分期 TSV；约 92.9 GB。官方镜像说明见 [README](https://github.com/OpenNeuroDatasets/ds003768/blob/1.0.13/README)。
- 获取：公开直接下载，无需申请；[OpenNeuro 页面](https://openneuro.org/datasets/ds003768/versions/1.0.13)。
- 许可：`CC0`；原则上允许再分发，学术使用仍应按官方说明引用原始论文。
- 用途：独立睡眠状态验证，适合检验 D、G 和简单基线的跨状态方向与泛化。
- 限制：EEG 在 MRI 环境中采集，梯度与心搏伪迹处理会直接改变复杂度、相位连接和时间结构；必须冻结伪迹流程，并按受试者而非 epoch 分割。

### 2.3 内容持续数据：Cogitate M-EEG

- 原始格式记录：*Cogitate MEEG raw data*，DOI [10.17617/1.WQA3-WK71](https://doi.org/10.17617/1.WQA3-WK71)。
- BIDS 记录：*Cogitate M-EEG BIDS Data*，DOI [10.17617/1.NZWP-7J89](https://doi.org/10.17617/1.NZWP-7J89)。
- 数据论文：[An open multi-center MEG-EEG dataset for studying conscious visual perception](https://www.nature.com/articles/s41597-026-07350-9)。
- 样本：公开 100 名健康成人（Birmingham 51、Peking University 49）；100 名有 MEG，4 名缺 EEG，因此完整 EEG 为 96 名。
- 模态：306 通道 MEG、64 通道 EEG、ECG/EOG、眼动、行为、静息、空房噪声与 T1 MRI；1000 Hz。
- 格式：原始 M-EEG 和 BIDS M-EEG 均以 FIF 为主；BIDS 包含 TSV/JSON 与 NIfTI。官方目录结构见 [Cogitate 数据文档](https://cogitate-consortium.github.io/cogitate-data/06_experiment1/)。
- 数据量：官方 bundle 页面列出 RAW sample 约 29 GB、完整约 740 GB；BIDS sample 约 28 GB/4 人、完整约 700 GB。[Data Bundles](https://www.arc-cogitate.com/data-bundles/)。
- 版本不确定性：官方说明文档的 `V1.3` 是文档版本，不是数据 snapshot；DOI 元数据未暴露可供预注册引用的内部 bundle 版本号与校验和。下载后必须登记 ZIP 名称、发布日期和 SHA-256。
- 获取：**需要注册**。ARC bundle 与 XNAT 是两套独立账户；需接受 ToU/GDPR 并验证邮箱。没有证据表明需人工审批，但不是匿名直链。[官方获取流程](https://cogitate-consortium.github.io/cogitate-data/05_access/)。
- 许可：页面称 `CC BY 4.0`，同时受 [Cogitate Terms of Use v1.0](https://www.arc-cogitate.com/s/Cogitate_ToU_v1.pdf) 约束。条款限制为公共研究、禁止重新识别、接收者受同一条款约束，商业/系统性使用需书面同意，并限制批准范围外披露。
- 再分发：**不要自行公开镜像原始/BIDS 数据**；团队内共享也应确保所有接收者接受同一条款。派生特征与模型参数能否公开，条款没有充分区分，应询问 `cogitate-support@ae.mpg.de`。
- 用途：H2 的内容持续、任务相关/无关比较、时间泛化 R，以及跨中心稳健性。
- 限制：全体为清醒视觉范式，不能单独检验意识水平降低；它不是 H1 状态数据。

### 2.4 暂不作为确认性主数据的来源

- [DREAM database v6](https://bridges.monash.edu/articles/dataset/The_DREAM_database/22133105) 是梦境 EEG/PSG 数据的**元数据目录**，不是统一许可下的单一原始数据包。各子数据集可开放或需向贡献者申请，许可与再分发必须逐项核验，不能把数据库的开放元数据许可外推给全部原始 EEG。
- OpenNeuro `ds002094` 是健康清醒单脉冲 TMS-EEG 数据，虽公开且适合作为管线正控制，但没有意识状态跨度，不能承担 H1。
- 既有 PCI/PCIst 大型临床数据在论文中很重要，但本次未找到同时满足公开原始 TMS-EEG、明确版本与可再分发许可的独立 DOC 数据包，不应在预注册中写成已可获取。

## 3. D/G/R/T 操作定义审计

### 3.1 D：归一化多通道 Lempel-Ziv 复杂度，可以冻结

采用 Schartner 等对自发多通道 EEG 的定义，而不是混用单通道 LZ76、PCI-LZ 或 PCIst。

固定流程：

1. 输入固定为 `channels × samples`，每段通道集合、顺序、采样率、窗长完全一致；
2. 每通道去均值并线性 detrend；
3. 计算 Hilbert analytic signal 的幅值包络；
4. 按每通道包络均值二值化：大于均值为 1，否则为 0；
5. 按时间点优先，依次连接该时间点所有通道，生成一维二值串；
6. 用作者补充代码中的 LZW 字典增长计数 `C_LZW(s)`；
7. 归一化为

   \[
   D=\frac{C_{LZW}(s)}{\operatorname{mean}_{b=1}^{50}C_{LZW}(\pi_b(s))}
   \]

   其中 `π_b` 是保持 0/1 数量不变的随机排列；50 次和随机种子必须预注册。这是相对作者单次 shuffle 的稳定性增强版，报告时应明确标注。

原始来源：[Schartner 等, PLOS ONE 2015](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0133532)，[作者 S1 Code](https://doi.org/10.1371/journal.pone.0133532.s002)。PLOS accompanying material 受 CC BY 条款覆盖，但不是专门的软件许可证；公开独立移植时应保留出处与 NOTICE。

不得混用：

- 单通道原始信号 median split；
- LZ76 的 `c/(n/log2 n)`；
- PCI 的源空间显著响应二值矩阵；
- PCIst 的 SVD + recurrence state transition。

**解释边界：**D 是信号的时空不可压缩性代理，不是“分化本身”、意识强度或 SF 测量。它对通道数、通道顺序、窗长、带宽、采样率和伪迹极敏感。

### 3.2 G：`debiased squared wPLI`，可以条件冻结

唯一推荐使用 `dwPLI²_debiased`，避免把图效率、方向性、反馈或时间预测混入连接分量。

对通道/源对 `i,j`、频率 `f` 和跨试次/片段观测 `k`，令

\[
y_k=\Im(Z_{i,k}(f)Z_{j,k}^{*}(f))
\]

则

\[
\widehat{dwPLI^2}_{ij}(f)=
\frac{(\sum_k y_k)^2-\sum_k y_k^2}
{(\sum_k |y_k|)^2-\sum_k y_k^2}.
\]

冻结要求：

- 分母为零时返回 `NaN`；边层数值不得截零、取绝对值或事后删负值；
- 预先固定五个频带、等窗长、等观测数；频带不得由标签优化；
- EEG 优先使用预注册的非邻近电极对；MEG 优先在源空间固定 atlas 后使用跨模块 parcel 对；不同传感器类型不可直接混合；
- G 为预注册边集合和频带的等权稳健均值；缩放到 `[0,1]` 只能使用优化集的 q05/q95，确认集不得重估；
- 同时报告原始 G，避免分位缩放掩盖站点漂移。

理论来源：[Vinck 等, NeuroImage 2011](https://doi.org/10.1016/j.neuroimage.2011.01.055)。官方实现锚点：[FieldTrip `ft_connectivity_wpli.m`](https://github.com/fieldtrip/fieldtrip/blob/master/connectivity/ft_connectivity_wpli.m)，FieldTrip 许可证为 [GPL-3.0-or-later](https://github.com/fieldtrip/fieldtrip/blob/master/COPYING)。

**解释边界：**G 只表示对零相位泄漏相对稳健的非零相位滞后功能连接；它不证明有效连接、因果整合、全局可用性或 SF 耦合。其值仍受源泄漏、SNR、参考方式、边数和频带影响。

### 3.3 R：只能在 Cogitate 类内容范式中冻结

R 使用 temporal generalization method，但它测量的是**内容代码跨时间的可解码稳定/重现**，不是直接测量解剖反馈回路。

定义：对每个受试者，按试次组织 `X ∈ R^(N×P×T)` 和二分类内容标签 `y`。在每个训练时间 `t_a` 用训练折拟合线性分类器，再把同一分类器应用到独立测试折的所有 `t_b`；矩阵单元为留出预测 AUC：

\[
TG(t_a,t_b)=AUC(y_{test}, f_{t_a}(X_{test,:,t_b})).
\]

数据标准化、特征处理和分类器拟合全部在交叉验证内部。来源：[King & Dehaene 2014](https://doi.org/10.1016/j.tics.2014.01.002)；具体作者组实现：[King 等 2014](https://doi.org/10.1371/journal.pone.0085791)。

但是一个标量 R 目前**不能诚实冻结为“全部非对角 AUC 的均值”**，因为非对角区域混合：

- 持续方形表征；
- 晚期重现岛；
- 时间抖动；
- 训练/测试 SNR 不对称；
- 低于机会的判别方向反转。

因此 v0.2 只冻结完整 `TG` 矩阵和三个分离的辅助量，不把它们先验合成一个 R：

- `R_reactivate`：离开预注册近对角带、连接早期显著区与晚期离散岛的超机会面积/强度；
- `R_sustain`：预注册持续时间窗内方形区域的超机会均值；
- `R_reverse`：低于 0.5 的反转面积/强度。

时间窗必须由 Cogitate 优化 phase 冻结，再原样应用 replication phase；二维搜索需 cluster permutation 或同等多重比较控制。

**不可跨数据集的原因：**`ds005620` 与 `ds003768` 的静息/状态片段没有统一刺激身份与试次内容标签，无法计算同一 TG 构念。用 PCIst、ACF 或动态连接代替只是在不同数据中重命名另一种量，不是 R 的复现。

### 3.4 T：当前不可识别，不应冻结

协议 v0.1 把 T 写成“相邻时间窗中的内容状态与系统状态连续性”，但这一表述至少混合三种不同构念：

1. 内容表征保持，已经由 `R_sustain` 测量；
2. 自发信号的自相关/内在时间尺度，与 D 使用的时序结构重叠；
3. 动态连接矩阵的相似性，与 G 的时间变化版本重叠。

候选的 autocorrelation window、指数衰减时间常数、相邻窗 RSA 或隐状态 dwell time 都可计算，但没有证据说明哪一个是 OFCT 所谓“连续性”的唯一操作量，也没有跨 Cogitate、自然睡眠、propofol/TMS-EEG 保持同一测量含义的证明。

所以 v0.2 必须把 T 标为 **construct not identified**。在以下条件满足前不得加入乘积：

- 写出与 R、D、G 的非重叠定义；
- 给出明确干预或状态改变下的方向预测；
- 在至少两个数据集上证明测量不变性；
- 与简单 ACF、谱斜率、窗间相关和 dwell time 做同参数比较；
- 预先声明什么结果会否定该 T 版本。

## 4. 与现有基线的等参数比较

所有模型使用同一受试者级外层分割、同一可见训练数据、同一预处理和同一外层测试样本。任何窗口、频带、边集合、阈值、缩放和模型超参数选择都必须放入内层；Varma & Simon 已显示在同一 CV 中选择参数并报告最小误差会产生明显乐观偏差。[原始论文](https://doi.org/10.1186/1471-2105-7-91)。

建议比较：

| 模型 | 输入 | 参数预算规则 | 所检验的问题 |
|---|---|---|---|
| 行为/任务基线 | 年龄、站点、任务、报告可得性、信号质量 | 固定协变量 | 是否只是混淆 |
| 单复杂度 | D | 与组件模型相同分类器 | 是否只是 LZc |
| 单连接 | G | 同上 | 是否只是相位连接 |
| PCIst | TMS-EEG 官方算法 | 不调成 CCS 参数量 | 是否超越已有扰动复杂度 |
| GNWT 操作基线 | 预注册晚期全局解码/点燃相关量 | 与 R 使用同一 CV 与标签 | 是否只是全局可用性 |
| 循环加工基线 | 完整 TG 矩阵的预注册持续/重现特征 | 与 CCS-content 相同特征数 | 是否只是时间泛化 |
| 随机组合负对照 | 从同一候选池抽同样数量特征 | 重复抽样，固定种子 | 组合增益是否超过搜索偶然性 |

“等参数”不是把理论压成相同公式，而是控制**可学习自由度**：相同特征数、相同超参数候选数、相同内层搜索预算、相同外层测试样本和相同缺失处理。PCI/PCIst 是独立现成算法，不应为了形式上等参数而改写其原始定义。

## 5. 最小增量效应与功效

### 5.1 不采用通用 `ΔAUC ≥ 0.01/0.02` 阈值

一手方法学研究不支持脱离基线性能、类别比例、预测相关和应用后果的通用 AUC 增量阈值。新增标记的相关结构可使同一效应产生极不相同的 ΔAUC；因此任意宣称“增加 0.01 就有意义”会制造伪精确。

v0.2 的合理做法是：

1. 冻结一个主要 estimand：独立外层测试中的**受试者级配对 log-loss/Brier 差**，AUC 为关键次要终点；
2. 先用不含确认标签的 pilot/optimization 数据估计联合分布、站点效应、重复测量相关、缺失率和模型不稳定性；
3. 由完整流程 Monte Carlo 模拟功效：每次重采样受试者、生成全部 epoch、重跑内层选择、拟合基线与扩展模型、在独立外层计算配对差；
4. 模拟必须覆盖零效应和一组候选最小效应，检查单侧 Type I error ≤ 0.05、功效 ≥ 0.80、置信区间覆盖率 ≥ 0.95；
5. 折和 epoch 不能当独立样本量；抽样单位是受试者，跨站点确认时站点也必须进入生成机制或留站点外验证。

配对固定预测 AUC 可用 [DeLong 等 1988](https://scholars.duke.edu/publication/712661) 的协方差方法作交叉校验；样本量敏感性可参照 [Obuchowski & McClish 1997](https://doi.org/10.1002/(SICI)1097-0258(19970715)16:13%3C1529::AID-SIM565%3E3.0.CO;2-H)。但二者不能覆盖完整训练流程的不确定性。

### 5.2 v0.2 可预注册的最低成功判据

由于尚无临床决策用途，先采用证据而非临床阈值：

- 主要：扩展模型相对最强预注册基线的受试者级配对 Brier/log-loss 差，95% CI 完全优于 0；
- 次要：独立测试 ΔAUC 的 95% CI 完全优于 0；
- 稳健性：方向在 `ds005620` 与 `ds003768` 一致，且不由单一站点、单一频带或少数受试者驱动；
- 校准：不得以判别提高换取明显校准恶化；报告 calibration intercept/slope；
- 失败：若 D+G 不优于最佳单分量，或只在优化集成立，则 v0.2 的组合增量主张失败。

在获得 pilot 方差之前，**不能给出可信的固定 N**。重复 CV 折数不增加独立样本量。功效模拟脚本、随机种子、零效应假阳性率和候选效应网格应随预注册公开。

## 6. 推荐的 CCS v0.2 结构

### 6.1 状态分支：`CCS-State-v0.2` 不再伪装成四分量乘积

对 `ds005620` 与 `ds003768`，确认性组件为：

\[
X_{state}=[D,G]
\]

把它称为“CCS 状态候选特征组”，不是一个新的场强标量。比较 `D+G` 与 D、G、PCIst（仅 TMS 数据）及行为/任务基线的增量效度。

### 6.2 内容分支：`CCS-Content-v0.2`

对 Cogitate，确认性对象为：

\[
X_{content}=[D,G,R_{reactivate},R_{sustain},R_{reverse}]
\]

R 只解释为时间泛化形态。分析 phase 2 冻结窗口与算法，phase 3 一次性验证；不得把 phase 3 结果用于重选窗口。

### 6.3 保留但不计算的本体论主张

任何结果最多支持“这些神经特征对意识状态/内容具有增量预测价值”。它不能直接证明：

- 当前宇宙起源时伴生整体性的 SF；
- D/G/R/T 是耦合的必要充分条件；
- CCS 测到了 SF；
- PCI、GNWT 或循环加工被 OFCT 包含或取代；
- 灵魂、转世、附体等扩展主张。

## 7. 最终冻结清单

### 可以现在冻结

- `ds005620 v1.0.0` 与 `ds003768 v1.0.13` 的版本、用途和受试者级分割；
- Cogitate 两个 DOI、注册获取、许可约束，以及下载后记录 bundle 校验和；
- D 的 Schartner 风格多通道 Hilbert-envelope LZW + shuffle normalization；
- G 的 `dwPLI²_debiased` 公式、边层不截零、优化集缩放；
- Cogitate 的完整 temporal-generalization 矩阵和 R 的三个分离描述量；
- 嵌套受试者级评估、确认数据不调参、等自由度基线、完整流程 Monte Carlo 功效。

### 不能现在冻结

- 单一跨状态/内容通用的 R；
- T 的唯一算法与时间窗；
- `CCS=(D×G×R×T)^(1/4)` 的确认性使用；
- 通用最小 `ΔAUC` 或在 pilot 前给出的固定样本量；
- 把 Cogitate 的 `V1.3` 当数据版本；
- Cogitate 原始/BIDS 数据可自由再分发的结论；
- 把 OpenNeuro `ds005620` 的冲突许可静默写成确定的 CC0 或 CC BY。

## 8. v0.2 决策

**推荐通过“组件规范 v0.2”，不通过“四项几何平均 CCS v0.2”。**

这不是缩小 OFCT 的科学目标，而是避免不可识别构念进入确认性统计。下一次版本升级必须以 T 的独立测量模型和跨数据测量不变性为前置条件；若无法建立，应永久删除 T 或承认 CCS 是范式特异的特征族，而不是宇宙尺度的单一数值。

在这一决策下，协议 001 能产生真正有风险的结论：D+G 若不能在独立数据上优于最佳单分量，则组合桥接假说失败；Cogitate 的 R 若不能在 replication phase 复现，则“内容持续/重现”分支失败。失败不能再由重命名构念、替换数据或改写公式来回避。
