# Semantic ID 方法图谱 · 2026-12-04

SIGIR / RecSys 选题调研 · [入围方法与实验设计](IDEAS.md) · [决策日志](LOG.md)

本轮从上一轮主图谱的 23 篇和补充查新的 8 篇继续。新增 7 篇主记录，现有 30 篇主记录（均为文档计数）。**最值得试的 CF 注入位置是树中子分支的 token 编号。** [AST] 已在每个父节点内编号，[REGER] 已按用户历史估计对子分支的偏好。两者相交后留下一个具体决策：已有树上，哪些父节点的子分支应该共用一个可学习的输出行？两条独立备选是在更新时按查询分配旧前缀概率，以及跨域时按目标域证据借用转移。

## 问题、例子和度量

生成式召回把“用户下一步会选哪个物品”写成一个短序列预测问题。Tokenizer 给每个物品分配若干离散 token，推荐器从用户历史逐位预测目标 SID，同一前缀可以通往多个物品。内容相近、经常前后出现、跨域可替换，是三种不同的关系。它们都可能影响前缀分组，来源和用途却不同。[TIGER] [GrIS] [GenCDSR]

举例（虚构）：咖啡机滤芯和吸尘器滤网分别处在两个父节点下，用户都可能在看过维修教程后需要它们。若这两条局部分支共用一个输出 token，模型在高频分支学到的偏好可能帮助低频分支。判断是否有进展，要看同一内容树、同一批用户、同一解码预算下，真实物品能否排得更靠前。

主指标用固定候选目录的 **item-level Recall@10 和 nDCG@10**（K 为实验设计）。前者问真实物品是否进入前列，后者也看排位。每个历史只有一个目标时，item-level Hit@K 与 Recall@K 相同。把目标无法编码或无法服务的查询保留在全量分母，另报可服务子集和覆盖率。跨域分别看目标域单训、等步数混训和宏平均；时间更新分别看既有物品和首次出现物品。前缀存活率、旧 SID 变更率和碰撞率帮助解释结果。若同条 SID 对应多件物品，命中 token 序列不能直接算命中目标物品。[Faithful] [SIDScope] [Cold-start]

## 文献图谱

下表的年份取出版记录或明确标出的预印本记录。实证数字后标出 (paper)、(abstract) 或 (search summary)；年份、模型名中的数字和指标下标属于书目信息或定义。代码列“已读”表示打开过对应 README，仅证明有公开材料。带 † 的文章链接由索引返回，正文未通过该链接打开，相关结论按实际读到的摘要、出版方或检索片段标注。未核实代码不代表没有发布。检索覆盖 arXiv、OpenReview、GitHub、出版方、网页索引及 Semantic Scholar 定向检索。Semantic Scholar 站内检索与 API 没有返回可核实的直接记录，因此没有单独依赖其索引作判断。

### 跨域迁移与共享词表

| 论文与年份 | 怎么做 | 主要结果与适用范围 | 代码 |
|---|---|---|---|
| [Learning Vector-Quantized Item Representation for Transferable Sequential Recommenders][VQ-Rec] · WWW 2023 | 把文本量化为离散索引，用索引查可学习向量；目标域微调用可微置换学习对应关系。 | 在跨域及跨平台任务中改善迁移。它预测物品表示，提供了“索引名字可重新对齐”的重要先例。(abstract) | [已读](https://github.com/RUCAIBox/VQ-Rec) |
| [NineRec: A Benchmark Dataset Suite for Evaluating Transferable Recommendation][NineRec] · TPAMI 2024 在线版 | 用原始多模态内容和多域交互建立源域预训练、目标域评测的基准。 | 提供跨域架构可比较的迁移结果及从原始内容学习的基线；评测单元可以是完整目标域。(abstract) | [已读](https://github.com/westlake-repl/NineRec) |
| [From IDs to Semantics: A Generative Framework for Cross-Domain Recommendation with Adaptive Semantic Tokenization][GenCDR] · AAAI 2026 | 同时路由通用与域专用的物品编码器和推荐器，解码时限制到目标域的前缀树。 | 在 Sports 上 R@10 为 0.0403，TIGER 为 0.0397；同一表的 N@10 则分别为 0.0262 和 0.0287。整体改善不能替代逐域、逐指标核对。(paper，§实验，主表) | [已读](https://github.com/hupeiyu21/GenCDR) |
| [Tokenize Once, Recommend Anywhere: Unified Item Tokenization for Multi-domain LLM-based Recommendation][UniTok] · AAAI 2026 | 用共享专家、域专用专家和互信息校准训练一个可用于多个域的 tokenizer。 | 在 Amazon 各类目及 Yelp 上给出统一 tokenizer 的结果，并报告向未见域泛化。已提供语义平衡和共享参数的直接基线。(paper) | [已读](https://github.com/jackfrost168/UniTok) |
| [Empowering Cross-Domain Sequential Recommendation with Hybrid Tokenization and Serial-Parallel Decoding][GenCDSR]† · RecSys 2026 | 将跨域协同关系写入分层共享和专用 SID，同时用串并行解码缩短推理。 | 报告平均准确率改善 1.5%、推理延迟降低 85.1%（abstract，作者原口径）；两处改动同时影响整体结果。 | [已读，有 T5 入口](https://github.com/Applied-Machine-Learning-Lab/RecSys2026_GenCDSR) |
| [UniGCRec: Unified User-Item Quantization for Generative Cross-Domain Recommendation][UniGCRec] · KDD 2026 | 在同一离散空间量化跨域用户画像与物品，以用户码为条件选择可转移信息。 | 作者报告在低重叠的多域基准上改善目标域预测；使用多域用户历史，复现时需要核对用户连接方式。(abstract，作者机构页) | [已读，仅公开节选](https://github.com/anonymous-gitlab/UniGCRec) |

### 内容、协同信号与分层编码

| 论文与年份 | 怎么做 | 主要结果与适用范围 | 代码 |
|---|---|---|---|
| [Recommender Systems with Generative Retrieval][TIGER] · NeurIPS 2023 | 量化内容向量，训练序列模型生成下一物品的 SID。 | 在作者的基准及无历史物品实验中优于所比较模型，是内容 tokenizer 的起点。(abstract) | [第三方复现，已读](https://github.com/superkosat/TIGER) |
| [Learnable Item Tokenization for Generative Recommendation][LETTER] · CIKM 2024 | 将语义重建、协同对齐和码字多样性结合，并为推荐器加入排序引导目标。 | 作者在两类推荐器、三个数据集报告整体改善（abstract）。单独归因给 CF 需要固定多样性损失与下游训练目标。 | [已读](https://github.com/HonghuiBao2000/LETTER) |
| [CoFiRec: Coarse-to-Fine Tokenization for Generative Recommendation][CoFiRec] · 2025 预印本 | 分层编码类别、细粒度属性和协同特征，再由粗到细生成。 | 多个数据集及骨干上胜过作者所选基线，说明把不同信号分配到不同位置本身已有直接对照。(abstract) | [已读](https://github.com/YennNing/CoFiRec) |
| [Neither Black nor White: Balancing Semantic and Collaborative Signals with Graph-Informed Semantic IDs (GrIS)][GrIS]† · CIKM 2026 | 将带物品内容的协同图逐层划分，比较 RecDMoN 和带图重建的 RQ-GAE。 | RecDMoN 在 Amazon Beauty、Sports、Toys 占优；MIND 上 HSTU、Yelp 上谱方法更强（search summary，主表）。作者报告 Hit@10 最大相对提升 52%（abstract）。 | [已读](https://github.com/hirc-airecs/graph-informed-sids) |
| [Bridging the Gap: An End-to-End Framework for Decoupled Alignment in Dynamic Semantic ID Generation][Decoupled Alignment]† · SIGIR 2026 | 将多模态内容和 CF 各自拆成共享、私有成分，再分层融合并动态更新码本。 | 支付宝短视频的离线实验和线上 A/B 均报告提升；只换融合结构就很难构成独立贡献。(abstract) | 未核实公开实现 |
| [FORGE: Forming Semantic Identifiers for Generative Retrieval in Industrial Datasets][FORGE] · KDD 2026 | 在工业商品目录上比较 SID 构造策略，并开发训练推荐器前可计算的评估指标。 | 代理指标与推荐表现相关；作者还报告淘宝交易笔数提升 0.35%（abstract，线上 A/B）。目录规模和目标与小型离线召回不同。 | [已读](https://github.com/selous123/al_sid) |

### 码本更新与模型兼容

| 论文与年份 | 怎么做 | 主要结果与适用范围 | 代码 |
|---|---|---|---|
| [Drift-Aware Continual Tokenization for Generative Recommendation][DACT] · 2026 | 估计物品协同漂移，区别更新不同物品，并按前缀层次重新分配代码。 | 在 Amazon Beauty、Tools、Toys 的分期实验中改善持续推荐；同时提供更新规则与漂移置信度，后者可以单独检验校准程度。(paper) | [已读](https://github.com/HomesAmaranta/DACT) |
| [Mitigating Collaborative Semantic ID Staleness in Generative Retrieval][Staleness] · SIGIR 2026 | 重算协同 SID 后按历史分配对齐词表，让旧推荐器继续微调。 | 在 Beauty、VK-LSVD、Yambda 的严格时间切分上改善高截断召回，推荐器训练计算量较全量重训约低 8–9 倍（abstract）；论文的 LETTER-style 直接量化 SASRec 向量，与原版 LETTER 的损失不同。(paper) | [已读](https://github.com/iskbaga/semantic-id-alignment) |

### 评测、碰撞与解码

| 论文与年份 | 怎么做 | 主要结果与适用范围 | 代码 |
|---|---|---|---|
| [Generative Recommendation with Semantic IDs: A Practitioner’s Handbook][GRID] · 2025 预印本 | 用模块化训练管线替换 tokenizer、生成器和训练组件。 | 相同框架下，多项常被省略的架构选择显著影响下游结果；适合控制骨干和预算。(abstract) | [已读](https://github.com/snap-research/GRID) |
| [Cold-Starts in Generative Recommendation: A Reproducibility Study][Cold-start] · 2026 | 分开比较用户冷启动、物品冷启动与暖启动，控制标识和模型类型。 | 真正未见的物品比未见用户更难；在其测试中，文本标识在物品冷启动上胜过学得的语义码，在其他设置有取舍。(paper，§5.1) | [已读](https://github.com/zhangzhen-research/ColdGenrec) |
| [Faithful Evaluation of Semantic-ID Tokenizers for Generative Recommendation][Faithful] · CIKM 2026 | 比较 SID 命中和物品命中，提出碰撞校正评估和无碰撞重分配。 | 作者报告 SID 级 Hit@10 相对物品级最高膨胀 103.36%（abstract），足以改变 tokenizer 的两两排名。早期预印本标题为 *How Reliable Are Semantic-ID Tokenizer Comparisons…*，属同一篇。 | [已读](https://github.com/Nishikata97/CollisionGenRec) |
| [SIDInspector: A Mapping-First Diagnostic Resource for Semantic-ID Tokenizers][SIDInspector]† · 2026 预印本 | 只给定物品到码的映射就能检查邻域、热门度分配、碰撞和前缀开销。 | 在相同物品集的公开导出中发现很不同的别名率；提供学习推荐器前的诊断依据。(abstract) | [已读](https://github.com/jdding/sidinspector) |
| [SIDScope: A Diagnostic Resource for Semantic-ID Interfaces in Generative Recommendation][SIDScope]† · 2026 预印本 | 对齐不同版本的映射，检查候选暴露、最终物品以及模型交接。 | 前缀一致性在使用前缀检索时更能指示曝光；修复映射后，继承的生成器仍可能失效。(abstract) | [已读](https://github.com/jdding/SIDscope) |
| [Understanding Semantic IDs: From Item Representation to Item Selection in Generative Recommendation][Item selection] · 2026 预印本 | 从近邻保持到 beam 淘汰逐步分析，并让个性化物品排名参与前缀筛选。 | 在作者的重分配压力测试中，物品分数可帮新路径存活到末个语义位，但冻结模型未学过重分配的碰撞后缀，最终物品召回仍为零。(paper，§6.4) | 未核实公开实现 |
| [Where Beam Search Loses Top-Ranked Items: First-Step Coverage in Generative Recommendation][First-step coverage]† · 2026 预印本 | 用模型自己的全目录排名定位 beam 第一次漏掉精确 top-K 的位置。 | 在所测 TIGER 配置中，漏掉的精确 top-10 路径全部首先丢在首位（abstract）；这是对模型排名的搜索保真度，不等于用户真实目标召回。 | 未核实公开实现 |
| [What Makes a Good Semantic ID for Generative Recommendation? A Reproducibility Study][Good SID]† · 2026 预印本 | 在统一骨干上比较 SID 的构造、码本组织与长度。 | RQ-VAE 和 OPQ 的相对表现随数据集改变，某一设计的收益不能简单外推。(abstract) | 未核实公开实现 |
| [Codebook-Based Semantic IDs in Generative Recommendation: Enabling Interface, Emerging Bottleneck][SID bottleneck]† · 2026 预印本 | 从目标错配、物品身份共享、时间漂移和服务约束复盘现有工作。 | 作者综合既有证据，指出 SID 的效用会随模型容量、目录规模和交互密度改变。属于研究议程文章，无独立方法胜负。(abstract) | [作者配套资料，链接未打开](https://github.com/dalibra/sid-generative-recsys) |

### 本轮新增的主记录

| 论文与年份 | 具体操作 | 主要结果与边界 | 代码状态 |
|---|---|---|---|
| [Not All Branches Are Equal: Adaptive Semantic ID Construction for Generative Recommendation][AST] · 2026 预印本 | 用文本嵌入自顶向下建树，按 silhouette 选分支数；变体要求子节点获得最低交互质量。每层有独立词表，节点内用子分支序号。 | 在作者的 Amazon 类目实验中较强基线有改善；研究的是分组与树结构，§4.1–4.2 给出子节点编号规则。(paper) | 未核实作者实现 |
| [REGER: Modeling inter-item Relations with Semantic IDs for Generative Recommendation][REGER] · 2026 预印本 | 语义近邻预训练、历史物品边界注意力，以及将教师物品偏好按当前合法子分支蒸馏。 | Beauty、Sports、Toys 上强教师改善排名；附录显示较弱教师可改善较深截断的召回，同时损害较浅截断的指标。(paper，§4.3 与附录) | 未核实作者实现，正文列出的若干仓库属于基础方法 |
| [Differentiable Semantic ID for Generative Recommendation][DIGER] · SIGIR 2026 | 通过可微量化用推荐监督更新 SID，加入 Gumbel 噪声并随不确定度衰减，以减少早期塌缩。 | 作者报告优于固定索引和若干联合学习对照；可作为允许改变分组的强方法。(abstract) | [作者仓库与配置](https://github.com/junchen-fu/DIGER)，Beauty、Instruments、Yelp |
| [Semantic IDs Are Interfaces: Stability-Constrained Evolution for Continual Generative Recommendation][SCOPE] · 2026-12-01 预印本 | 在已有候选码上，按排序收益、历史频次与头部约束选择本次部署的改码。 | Tools 组件分析中 SCOPE-rank 的 nDCG@10 为 0.0212，DACT 为 0.0201；support-weighted churn 分别为 0.050 与 0.286，属于同表同协议的数值。(paper，表 6) | [正文提供的匿名仓库](https://anonymous.4open.science/r/SCOPE-anon)，未运行 |
| [Hierarchical Conditional Transition Memory for Generative Recommendation][HCTM] · 2026-12-02 预印本 | 编码端查物品内部 token 对；解码端以最近完整历史物品的前缀取后继记忆，再用条件门控融合。 | 作者报告在 Beauty、Sports、Toys 上改善排名及收敛，实验沿用相应 SID 设置；不等于已验证跨域投影。(paper，§7、附录 D) | 论文标明 [GRID 基础管线](https://github.com/snap-research/GRID)，专用实现未核实 |
| [MuSID-KD: Multigranularity Knowledge Distillation for Generative Recommendation with Semantic IDs][MuSID-KD] · 2026 预印本 | 按 SID 前缀聚合候选物品概率，再用成对排名影响分配各位置的蒸馏监督。 | 作者报告轻量学生的推荐、前缀边际及成对排序对齐改善，在线学生结构沿用原设计。(paper) | [作者匿名仓库](https://anonymous.4open.science/r/m7k2-review-83f9/)，未运行 |
| [BASG: A Behavior-Augmented Semantic Generalization Framework for Zero-Shot Cross-Domain Sequential Recommendation][BASG] · 2026 | 从文本预测源域学得的物品行为属性，行为专家和语义模型各自打分，在源域确定静态融合系数。 | Amazon 跨类目和 Steam 跨平台评估检验零样本迁移，论文报告行为分量可补充语义分量；本文候选允许目标域校准，结果须按各自协议解释。(paper，§3、实验与结论) | [作者仓库](https://github.com/Zihao-Pan-666/BASG) |

## 本轮优先复用的五项有代码的方法

按各自覆盖的机制选取。跨文献的任务、目录和截断点不同。

| 方法与代码 | 作者基准 | 与新方案的比较 |
|---|---|---|
| [DIGER] · [代码](https://github.com/junchen-fu/DIGER) | Beauty、Instruments、Yelp（仓库配置） | 比较让推荐损失改变分组，与固定树后仅对齐标签；严格归因仍靠同一树内对照。 |
| [GrIS] · [代码](https://github.com/hirc-airecs/graph-informed-sids) | Amazon Books、Beauty、Sports、Toys；另有 Yelp、MIND（上轮 search summary 与仓库） | 代表通过图结构改分组的 CF 注入；可在其中一个固定导出的树上附加新编号。 |
| [Staleness] · [代码](https://github.com/iskbaga/semantic-id-alignment) | Beauty、VK-LSVD、Yambda（paper） | 新旧码一一对应和标准 warm start 的直接参照。 |
| [DACT] · [代码](https://github.com/HomesAmaranta/DACT) | Beauty、Tools、Toys（paper） | 提供漂移感知候选映射，可固定该映射再比较首位输出头；[SCOPE] 是额外的部署策略对照。 |
| [GenCDR] · [代码](https://github.com/hupeiyu21/GenCDR) | Amazon Sports–Clothing、Phones–Electronics；Douban Books–Movies（paper） | 域适配和合法目标域解码的代表。跨域候选还需强于使用同样目标数据的本域转移基线。 |

## 已有证据、失效例子与尚待实现的决策

| 已做到 | 会遇到的具体情况（假设） | 拟加入的决策；尚未验证 |
|---|---|---|
| [AST] 依内容决定分支并赋局部编号；[REGER] 的教师在固定树上提供条件偏好。 | 两个父节点都有同类购买动机，恰好使用不同的局部编号；低频节点难以学准那行输出。 | 用多个共同历史条件下的偏好变化决定跨父节点的标签匹配。验证相对频次排序的增量。 |
| [Staleness] 可对齐索引；[DACT] 可改码；[SCOPE] 可选择部署哪批候选码；[MuSID-KD] 可蒸馏分组概率。 | 同一个旧前缀拆成多个新前缀。看到设备评测与看到维修教程的用户应获得不同分配。 | 让输出头按历史把旧概率分给有目录交集的新分支，并单独学习未被旧目录覆盖的部分。 |
| [HCTM] 可按历史查转移；[BASG] 可传递源域行为属性；[VQ-Rec] 可适配离散索引。 | 不同域的部分行为转移相似，另一些由域内热门度或内容差异主导。 | 在目标词表中投影有向转移，剔除源边际，逐起点决定是否借用。目标域无可靠内容对应是实际限制。 |

## 查新追加阅读（不计入主图谱）

下表沿用上一轮的候选字母，对应[当时的候选和淘汰记录](https://github.com/haowu1937/recsys_01/blob/ab61f0b344095505e7a8887fea8ec628702165bd/IDEAS.md)。

| 近邻工作 | 对本项目的影响 |
|---|---|
| [Hierarchical Quantization with Domain-Adaptive Sparse Routing for Generative Cross-Domain Recommendation][HD-Rec]† · 2026 预印本 | 已有全局粗码本、可路由细码本、跨粒度一致性，并报告优于包括 GenCDR 在内的比较方法。“共享粗码、私有细码”不宜独立立项。(abstract / search summary) |
| [Universal Item Tokenization for Transferable Generative Recommendation][UTGRec] · 2025 预印本 | 已有多模态内容、共现对齐、树状码本及未见域适配。新域迁移增益和保留旧域质量是两个可分别测量的结果。(abstract) [代码，已读](https://github.com/zhengbw0324/UTGRec) |
| [Don’t Rewrite the SID Map: Topology Preservation for Generative Retrieval in Dynamic E-Commerce Search][Topology preservation]† · 2026 预印本 | 电商搜索已实测重映射、继承模型和不同 beam；作者报告较宽 beam 会掩盖部分损失。C 只保留“精确评分会否改变更新策略排序”。(abstract) |
| [ReSID: Rethinking Long-Tail Retrieval in Generative Recommendation through Item Reachability][ReSID]† · 2026 预印本 | 研究长尾物品可达性和近似匹配候选。提示 C 要分别统计目标未进入候选、进入后得分低两种情况。(search summary) |
| [On the Instability of Embeddings for Recommender Systems: The Case of Matrix Factorization][MF instability] · ACM SAC 2021 | 固定数据、重置矩阵分解初始化即可改变邻域，低频物品尤其明显。E 必须区分训练随机性和有限交互造成的采样波动。(paper) |
| [Effects of the Bipartite Structure of a Network on Performance of Recommenders][Bipartite null]† · 2018 卷期 | 在经典推荐中改变二部图连接结构来研究推荐器。B 的贡献取决于能否解释 tokenizer 到最终召回的传递效应；随机图对照本身是已有工具。(search summary) |
| [How to Index Item IDs for Recommendation Foundation Models][Indexing]† · 2023 预印本 | 在 P5 上比较随机、序列、协同、语义和混合索引。A 需要在同一映射上只改变跨域对应，避免退化成跨索引方案比较。(abstract) |
| [From a Static Multi-Level Small Semantic Codebook to a Dynamic Single-Level Large Semantic Codebook for Generative Recommendation][Dynamic single-level]† · 2026 预印本 | 已有按曝光衰减、移动平均中心和改码惩罚更新大码本的工作。E 要检验噪声校准的增益，D 要隔离另一域的损失，单纯曝光加权更新不足以区分已有方案。(abstract) |

### Also checked · 本轮等价机制与相邻命名

| 来源 | 对新颖性的约束、结果与代码 |
|---|---|
| [OptST: Optimizing Semantic Tokenization for LLM-Enhanced Recommendation][OptST] · 2026 | 用近恒等低秩变换适配码本，并根据交互选择前缀深度，作者报告 CTR AUC 提升 (paper)。排除只按置信度截短 SID。[作者给出的代码](https://github.com/chchchchc1023/wsdm27-optst) |
| [Enhancing Cross-Tokenizer Knowledge Distillation with Contextual Dynamical Mapping][CDM] · ACL Findings 2025 | 利用上下文改进语言模型的序列与词表映射，作者报告相对跨 tokenizer 蒸馏基线有改善 (abstract)。上下文相关映射已有先例，本文新增的对象是用共同物品定义支持集的在线预测头。代码未核实。 |
| [A hinge-loss based codebook transfer for cross-domain recommendation with non-overlapping data][Hinge] · 2022 | 以共聚类构造源域评分码本并通过 hinge loss 迁移，作者报告用于无重叠用户/物品的稀疏推荐 (abstract)。群组关系转移已有先例；方向性与目标域选择是本轮候选需要证明的增量。代码未核实。 |
| [Modeling Domain and Feedback Transitions for Cross-Domain Sequential Recommendation](https://arxiv.org/abs/2408.08209) · 2024 预印本 | 按反馈类型加权图边并建模域和反馈转移，作者报告推荐改善 (abstract)。本项目从两个域各自的域内序列估计前缀对，不要求跨域用户轨迹或负反馈标签。代码未核实。 |
| [Joint Optimization of Tree-based Index and Deep Model for Recommender Systems](https://proceedings.neurips.cc/paper/2019/hash/1c6a0198177bfcc9bd93f6aab94aad3c-Abstract.html) · NeurIPS 2019 | 联合改进预测模型与树，作者报告优于比较方法 (abstract)。把监督引入树索引已有先例；本轮候选保留每个节点的成员，仅调整哪一行输出参数被共享。代码未核实。 |
| [Transfer learning in cross-domain sequential recommendation](https://doi.org/10.1016/j.ins.2024.120550) · 2024 | TJAPL 将域内、跨域用户偏好及行为序列转移纳入建模，作者报告跨域顺序推荐改善 (paper)。它可利用用户不同域的行为；候选三只用域内群组转移和共同内容空间。代码未核实。 |
| [Pctx: Tokenizing Personalized Context for Generative Recommendation](https://arxiv.org/abs/2510.21276) · 2025 预印本 | 历史条件化可让同一物品产生多个 SID，作者报告 NDCG 改善 (abstract)。首选方法部署的是全局固定的一物一条唯一路径。[作者代码](https://github.com/YoungZ365/Pctx) |

上述文献与主表中的 [SCOPE]、[AST]、[REGER]、[HCTM]、[MuSID-KD]、[DIGER]、[GenCDR] 共同覆盖候选等价操作。检索词、来源可达性及选择记录见 [LOG.md](LOG.md)；“尚未找到同一操作”限于本轮检索范围。

**已有项目边界。** NineRec 公开记录已经比较过混域、域平衡采样、共享词表与分布正则化。QB、TN 与 Bili 的变化方向并不一致。旧增量项目也研究过固定 target 后的历史重编码损伤。新选题将这些实验当作参照；原有 anchored warm start 可作为更新比较项。上述项目记录只用于划定重叠范围。[NineRec 结果](https://github.com/haowu1937/disid_git/blob/main/results/ninerec_results.md) · [迁移结果及表中域标签](https://github.com/haowu1937/disid_git/blob/main/results/amazon_results.md) · [增量项目规格](https://github.com/haowu1937/incre-update-sids/blob/vibe-dev/docs/RESEARCH_SPEC.md)

[VQ-Rec]: https://arxiv.org/abs/2210.12316
[NineRec]: https://arxiv.org/abs/2309.07705
[GenCDR]: https://arxiv.org/html/2511.08006v1
[UniTok]: https://arxiv.org/html/2511.12922v1
[GenCDSR]: https://arxiv.org/abs/2607.28659
[UniGCRec]: https://www.microsoft.com/en-us/research/publication/unigcrec-unified-user-item-quantization-for-generative-cross-domain-recommendation/
[TIGER]: https://arxiv.org/abs/2305.05065
[LETTER]: https://arxiv.org/abs/2405.07314
[CoFiRec]: https://arxiv.org/abs/2511.22707
[GrIS]: https://arxiv.org/abs/2610.01533
[Decoupled Alignment]: https://doi.org/10.1145/3805712.3808454
[FORGE]: https://arxiv.org/abs/2509.20904
[DACT]: https://arxiv.org/html/2603.29705v1
[Staleness]: https://arxiv.org/html/2604.13273v1
[GRID]: https://arxiv.org/abs/2507.22224
[Cold-start]: https://arxiv.org/html/2603.29845v1
[Faithful]: https://arxiv.org/abs/2605.25330
[SIDInspector]: https://arxiv.org/abs/2606.10375
[SIDScope]: https://arxiv.org/abs/2608.18779
[Item selection]: https://arxiv.org/html/2607.24995v1
[First-step coverage]: https://arxiv.org/abs/2611.01072
[Good SID]: https://arxiv.org/abs/2609.24430
[SID bottleneck]: https://arxiv.org/abs/2611.40864
[HD-Rec]: https://arxiv.org/abs/2608.06997
[UTGRec]: https://arxiv.org/abs/2504.04405
[Topology preservation]: https://arxiv.org/abs/2610.26105
[ReSID]: https://arxiv.org/abs/2611.16404
[MF instability]: https://giovannigabbolini.github.io/files/NNMF_preprint.pdf
[Bipartite null]: https://www.sciencedirect.com/science/article/pii/S0378437117311299
[Indexing]: https://arxiv.org/abs/2305.06569
[Dynamic single-level]: https://arxiv.org/abs/2608.21012
[AST]: https://arxiv.org/abs/2611.11549
[REGER]: https://arxiv.org/abs/2610.37584
[DIGER]: https://arxiv.org/abs/2601.19711
[SCOPE]: https://arxiv.org/html/2612.01572v1
[HCTM]: https://arxiv.org/html/2612.03251v1
[MuSID-KD]: https://arxiv.org/abs/2610.35218
[BASG]: https://www.mdpi.com/2504-2289/10/10/344
[CDM]: https://aclanthology.org/2025.findings-acl.419/
[OptST]: https://arxiv.org/abs/2611.07523
[Hinge]: https://doi.org/10.1016/j.is.2022.102002
