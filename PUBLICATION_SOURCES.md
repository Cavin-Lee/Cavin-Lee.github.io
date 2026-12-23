# 论文全文来源记录

核查日期：2026-11-01。此次从 Google Scholar 的 83 条记录逐条比对，新增 3 条 CPSI 2026 记录，更新 1 条 MRI→PET 论文的年份与卷号，并为原有条目补充 21 份全文。当时共 54 篇关联本地全文，29 篇待补。

## 2026-11-29 更新

- 完整读取 [Google Scholar 个人主页](https://scholar.google.com/citations?user=XEfV8mkAAAAJ&hl=en&pagesize=100&sortby=pubdate)，共 91 条：新增 6 篇 SMC 2026 会议论文、STWave 和 TopoGCL，共 8 条。以 citation_for_view 逐条比对，原有 83 条均保留，未发现题名、作者、年份、发表信息实质变化。新记录保留 Scholar 题名；SMC 会议全称由官方会议日程核实，缺失页码不补写。PhysDec-SB 搜索结果中的演示文稿没有当作论文全文上传。
- 本次新增 STWave 出版全文；目前 55 篇有本地全文、36 篇待补。
- STWave：[出版社](https://advanced.onlinelibrary.wiley.com/doi/10.1002/advs.77240)、[PubMed](https://pubmed.ncbi.nlm.nih.gov/42615345/)、[PMC 元数据](https://pmc-oa-opendata.s3.amazonaws.com/PMC13487875.2/PMC13487875.2.json)、[原始 PDF](https://pmc-oa-opendata.s3.amazonaws.com/PMC13487875.2/PMC13487875.2.pdf)。核对十位作者、题名、DOI 10.1002/advs.77240；PMC 第 2 版、CC BY、非作者手稿、非撤稿。原始 17 页，6,316,364 字节，MD5 f89d538bdd78359005f6597b32c38e9c；公开副本 [2026-stwave.pdf](assets/papers/2026-stwave.pdf) 保持 17 页及可检索文字，等比例置于 A4，仅重压内嵌图片，4,636,099 字节。图表、正文及版权许可保留。
- 对新增论文及旧待补条目检索了出版社、作者实验室、arXiv、PMC、OpenReview、SSRN 等可用来源。检索到的 Robust support vector machine based on sample screening 在 OpenReview 下载端要求访问验证；SSRN 两条记录及部分 Wiley/OUP/Elsevier 页面也未取得可核对 PDF，仍保留待补。未将摘要、目录、幻灯片、相似题名文章或下载错误页当作全文。
- 现有条目中，Scholar 与出版方的正式卷期/出版年份有差异时，本次保留 Scholar 记录，不据搜索摘要批量改写。后续需要核对原文后单独修订。

## 2026-11-29 全量待补检索

按用户追加要求逐一核查全部 36 篇待补论文，并尝试 56 个下载入口，本轮未再取得匹配的正文 PDF。每篇的 DOI/来源及受限情况见 [逐篇检索记录](FULLTEXT_SEARCH_AUDIT.md)。另核查本机论文材料目录的 35 份 PDF，其中 13 份成功读取、22 份在限时内未能读取（云端占位文件）；成功读取的材料未发现匹配待补题名。当前仍为 91 条发表记录、55 篇全文、36 篇待补。

## 版本与处理说明

- 以下每份 PDF 均核对题名、作者，以及 DOI、arXiv 编号或期刊记录；本地文件为 A4 副本，保留正文、公式、页数与可检索文字。体积较大的论文仅压缩内嵌图片，未重写论文内容。每份文件小于 5,000,000 字节。
- 原始 Scholar 题名和发表信息保留在 `data.js` 与 `scholar-publications.json`；全文中的标点、大小写、连字符或 Editorial 前缀可能略有不同。作者预印本与出版版本分别标明。
- 疲劳检测的两条 Scholar 记录分别保留：旧题名使用 arXiv:2507.16859v1（2025-07-21），期刊记录关联相同四位作者、新题名的 v5（2026-06-17）作者预印本，不把 v1 当成最终出版版。
- KoLA 保留 Scholar 的原始记录和未填写年份状态；所关联的 arXiv PDF 首页注明 ICLR 2024。
- PMC 来源：NIH NLM NCBI PubMed Central Article Datasets，2026-11-01 访问 [官方开放数据说明](https://registry.opendata.aws/ncbi-pmc/)；各条元数据均为非撤稿、非作者手稿、CC BY 的公开出版版本。原文的作者、版权和许可信息保留在 PDF 内。归档副本对应本次核查日期，不保证反映来源后续更新。

## 本次补充的全文

| 论文 | 本地文件 | 原始下载来源 | 版本 | 大小（字节） |
| --- | --- | --- | --- | ---: |
| Universum Inspired Graph Contrast Learning for Major Depressive Disorder Identification: In Functional Brain Network View | [scholar-01.pdf](assets/papers/scholar-01.pdf) | [原始 PDF](https://pmc-oa-opendata.s3.amazonaws.com/PMC13592228.1/PMC13592228.1.pdf?md5=78e1010ff01f0c817e3858520866055f) | PMC published article; CC BY; DOI 10.1002/cns.71158 | 2352401 |
| Multi-Source Multi-View Graph Domain Adaptation with Hyperbolic Residual Encoding for Cross-Site MDD Identification from rs-fMRI | [scholar-02.pdf](assets/papers/scholar-02.pdf) | [原始 PDF](https://arxiv.org/pdf/2607.29531) | arXiv preprint | 2756127 |
| Enhancing Fatigue Detection Through Heterogeneous Multisource Data Integration and Cross-Domain Modality Imputation | [scholar-04.pdf](assets/papers/scholar-04.pdf) | [原始 PDF](https://arxiv.org/pdf/2507.16859) | arXiv v5 (2026-06-17), author preprint of the TCSS record; same title and four authors | 3829937 |
| Hierarchical neighbor integration graph attention network for autism spectrum disorder diagnosis | [scholar-05.pdf](assets/papers/scholar-05.pdf) | [原始 PDF](https://pmc-oa-opendata.s3.amazonaws.com/PMC13430121.1/PMC13430121.1.pdf?md5=702258d83e6ded6ce1c81bde92144d7b) | PMC published article; CC BY; DOI 10.3389/fpsyt.2026.1846996 | 3223101 |
| Identification of Major Depressive Disorder Using Multiple Functional Connection Patterns | [scholar-07.pdf](assets/papers/scholar-07.pdf) | [原始 PDF](https://pmc-oa-opendata.s3.amazonaws.com/PMC13239831.1/PMC13239831.1.pdf?md5=0014ca0fe540112c622fa85d5c779d79) | PMC published article; CC BY; DOI 10.1002/cns.70951 | 2321759 |
| Electrocardiographic Alterations Combined with Hematological, Biochemical, and Metabolic Profiles Predict Prognosis in Kawasaki Disease | [scholar-08.pdf](assets/papers/scholar-08.pdf) | [原始 PDF](https://pmc-oa-opendata.s3.amazonaws.com/PMC13300364.1/PMC13300364.1.pdf?md5=e5f763a2da9a52ef36f85f096d9649e2) | PMC published article; CC BY; DOI 10.3390/jcdd13060228 | 2260474 |
| Partial domain adaptation enables cross domain cell type annotation between scRNA-seq and snRNA-seq | [scholar-09.pdf](assets/papers/scholar-09.pdf) | [原始 PDF](https://journals.plos.org/ploscompbiol/article/file?id=10.1371/journal.pcbi.1014223&type=printable) | Published article | 2827859 |
| Quantitative susceptibility mapping shows alterations of brain iron content in children with autism spectrum disorder: a whole-brain analysis | [scholar-20.pdf](assets/papers/scholar-20.pdf) | [原始 PDF](https://bmcpsychiatry.biomedcentral.com/counter/pdf/10.1186/s12888-025-07235-y) | Published article | 1543621 |
| Leveraging multi-source and heterogeneous signals for fatigue detection | [scholar-22.pdf](assets/papers/scholar-22.pdf) | [原始 PDF](https://arxiv.org/pdf/2507.16859v1) | arXiv v1 (2025-07-21), original Scholar title | 743217 |
| The hidden Markov model reveals the changes in brain dynamics among patients with end-stage renal disease under different dialysis methods | [scholar-26.pdf](assets/papers/scholar-26.pdf) | [原始 PDF](https://cpsi.agist.org/index.php/cpsi/article/download/34/15) | Published article | 2329299 |
| The characteristic patterns of individual brain susceptibility networks underlie Alzheimer’s disease and white matter hyperintensity-related cognitive impairment | [scholar-36.pdf](assets/papers/scholar-36.pdf) | [原始 PDF](https://www.nature.com/articles/s41398-024-02861-8.pdf) | Published article | 4755857 |
| Altered intra-and inter-network connectivity in autism spectrum disorder | [scholar-41.pdf](assets/papers/scholar-41.pdf) | [原始 PDF](https://pmc-oa-opendata.s3.amazonaws.com/PMC11210244.1/PMC11210244.1.pdf?md5=a136a187bb4214ec2bd42d0c1542ae12) | PMC published article; CC BY; DOI 10.18632/aging.205913 | 1907922 |
| Machine learning models using symptoms and clinical variables to predict coronary artery disease on coronary angiography | [scholar-42.pdf](assets/papers/scholar-42.pdf) | [原始 PDF](https://www.termedia.pl/Journal/-35/pdf-52672-10?filename=machine%20learning%20(1).pdf) | Published article | 1678747 |
| New insights into the disorder of brain connectivity in schizophrenia | [scholar-50.pdf](assets/papers/scholar-50.pdf) | [原始 PDF](https://pmc-oa-opendata.s3.amazonaws.com/PMC10497853.1/PMC10497853.1.pdf?md5=bdcc23dea5b643d6e9d9ebd7e3b6a676) | PMC published article; CC BY; DOI 10.3389/fnimg.2023.1266695 | 145088 |
| Clinical application of machine learning methods in psychiatric disorders | [scholar-53.pdf](assets/papers/scholar-53.pdf) | [原始 PDF](https://www.frontiersin.org/articles/10.3389/fpsyt.2023.1209615/pdf) | Published article | 149260 |
| Jacobian norm for unsupervised source-free domain adaptation | [scholar-56.pdf](assets/papers/scholar-56.pdf) | [原始 PDF](https://arxiv.org/pdf/2204.03467) | arXiv preprint | 584989 |
| Machine learning-derived multimodal neuroimaging of presurgical target area to predict individual's seizure outcomes after epilepsy surgery | [scholar-57.pdf](assets/papers/scholar-57.pdf) | [原始 PDF](https://pmc-oa-opendata.s3.amazonaws.com/PMC8814443.1/PMC8814443.1.pdf?md5=11ae89d66ecc6a2dbf1796551f626136) | PMC published article; CC BY; DOI 10.3389/fcell.2021.669795 | 2093126 |
| Morphological, structural, and functional networks highlight the role of the cortical-subcortical circuit in individuals with subjective cognitive decline | [scholar-62.pdf](assets/papers/scholar-62.pdf) | [原始 PDF](https://www.frontiersin.org/articles/10.3389/fnagi.2021.688113/pdf) | Published article | 3718219 |
| Leave zero out: Towards a no-cross-validation approach for model selection | [scholar-64.pdf](assets/papers/scholar-64.pdf) | [原始 PDF](https://arxiv.org/pdf/2012.13309) | arXiv preprint | 700553 |
| Group similarity constraint functional brain network estimation for mild cognitive impairment classification | [scholar-68.pdf](assets/papers/scholar-68.pdf) | [原始 PDF](https://pmc-oa-opendata.s3.amazonaws.com/PMC7076152.1/PMC7076152.1.pdf?md5=9959493157269fa76c1a75f3bce8bc1c) | PMC published article; CC BY; DOI 10.3389/fnins.2020.00165 | 2670892 |
| Kola: Carefully benchmarking world knowledge of large language models, 2024 | [scholar-78.pdf](assets/papers/scholar-78.pdf) | [原始 PDF](https://arxiv.org/pdf/2306.09296) | arXiv copy; first page identifies ICLR 2024 conference paper; Scholar record has no separate year | 4943283 |

## 新增发表记录与校正

| 记录 | 依据 |
| --- | --- |
| Anatomy-Preserving Schrodinger Bridge for Unpaired MRI Quality Enhancement | [IEEE 11734653](https://ieeexplore.ieee.org/abstract/document/11734653/)，CPSI 2026，1-6 |
| Fixed-Target Reuse of Sensor-Disjoint Human-Sensing Data via Bridge-Guided Signal-Format Conversion | [IEEE 11734614](https://ieeexplore.ieee.org/abstract/document/11734614/)，CPSI 2026，1-6 |
| A Speckle Mutual Information-Based Network for Imaging Through Dynamic Scattering Media | [IEEE 11734628](https://ieeexplore.ieee.org/abstract/document/11734628/)，CPSI 2026，1-7 |
| Cross-modal medical image generation from MRI to PET using robust generative adversarial network | [出版社记录](https://www.sciencedirect.com/science/article/pii/S0957417425029033)：Expert Systems with Applications 297，129287，2026；DOI 中的 2025 不等于卷期年份 |

## 仍待补全文

本次未取得另外 29 篇可核对并下载的全文，详见 [待补清单](missing-papers.md)。已检查公开出版社页面、开放仓库和可检索预印本；部分仅有摘要或下载入口返回访问限制。搜索到的目录、会议日程、综述引用、补充材料及相似题名文章未当作论文全文关联。

后续可优先补查：IEEE CPSI/ICCSI/BigData/ICIST/NTCI 会议论文、Neurocomputing/Neural Networks/Expert Systems with Applications 等出版社版本、Cerebral Cortex 的三篇文章、SSRN 4836784 和 4898772，以及中文图像增强论文。OpenReview 的 Robust support vector machine based on sample screening 已找到题名和作者匹配的公开记录，但本次下载受限，仍列为待补。

## 后续维护

新增全文时延续本记录，核对具体版本并追加来源；文件编号沿用原始材料编号，与后续 Scholar 排序位置无关，不应据当前列表序号重命名。未经核对，不合并 Scholar 中不同题名或不同发表状态的记录。

## 2026-12-15 用户提供全文

用户提供五份原始 PDF，逐篇核对题名、作者、页数和现有记录；公开副本均保持正文可检索，转为 A4 且小于 5,000,000 字节。未改写作者、正文、图表、版权和许可。

| 论文 | 公开副本 | 核对与版本 |
| --- | --- | --- |
| Trusted Multi-View Learning for MCI Diagnosis via Multi-Scale Brain Functional Connectivity | [全文](assets/papers/2026-trusted-multiview-mci.pdf) | 用户作者稿，6 页。Feng、Zhang、Qiao、Chen、Xu、Xu、Li、Kostoglotov Andrey Aleksandrovich；新增记录。核对 [Scholar 专属记录](https://scholar.google.com/citations?view_op=view_citation&user=XEfV8mkAAAAJ&citation_for_view=XEfV8mkAAAAJ:KxtntwgDAa4C)、[Crossref 元数据](https://api.crossref.org/works/10.1109/CPSI70510.2026.11734660)及[学校会议报道](https://www.sdjzu.edu.cn/jsjkx/info/1002/2187.htm)，CPSI 2026，1–6，DOI 10.1109/CPSI70510.2026.11734660。 |
| Robust Identification of Subjective Cognitive Decline under Noisy Labels via Self-Adaptive Sample Selection | [全文](assets/papers/2026-scd-self-adaptive-sample-selection.pdf) | 用户文件 SMC(0627).pdf，作者稿，6 页，Li、Qin、Zhai、Xu、Zhou、Chae、Tang，与 Scholar 记录匹配；补充缺失全文。 |
| Incorporating Negative Node Information in Graph Transformer for MDD Diagnosis | [全文](assets/papers/2025-negative-node-graph-transformer-mdd.pdf) | 用户文件 2025360361.pdf，IEEE PDFExpress 认证稿，6 页，Song、Qin、Li；原件约 6.1 MB，去除嵌入但仅使用空格的完整 CJK 字体冗余字形，保留 glyph ID、正文与图表。 |
| Universum Inspired Graph Contrast Learning for Autism Spectrum Disorder Identification | [全文](assets/papers/scholar-31.pdf) | 用户提供 IEEE 出版版，6 页，Qin、Xu、Li，DOI 10.1109/ICCSI62669.2024.10799329；更新已有同论文副本，不重复新增。 |
| Universum Inspired Graph Contrast Learning for Major Depressive Disorder Identification: In Functional Brain Network View | [全文](assets/papers/scholar-01.pdf) | 用户提供 Wiley 开放出版版，19 页，Qin 等，CNS Neuroscience & Therapeutics 32:e71158，DOI 10.1002/cns.71158，CC BY；更新既有 PMC 同论文副本。 |

此次只补充一个经核实的新 Scholar 记录，其余 91 条未全量重新采集；历史检索记录 FULLTEXT_SEARCH_AUDIT.md 保留原日期与原结果，当前缺失清单为 34 篇。

### 同日追加材料、压缩包与出版版本

| 论文 | 公开副本 | 核对与版本 |
| --- | --- | --- |
| PhysDec-SB: Physics-Guided Pseudo-Label Decoupling and Schrödinger Bridge for Unpaired Underwater Image Enhancement | [全文](assets/papers/2026-physdec-sb.pdf) | 用户提供的 6 页作者版本，文件内题名为 Physics-Guided Latent Decoupling and Schrödinger Bridge for Unpaired Underwater Image Enhancement。作者 Song、Li、Lu、Zhou、Chae 与 Scholar 相同，正文明确同一 PhysDec-SB 框架；保留 Scholar 原题名并注明文件内题名差异，未冒充出版社最终版。公开副本去除私人电话。 |
| BridgeNAF-CT: Image-Unpaired Low-Dose CT Enhancement via Multi-Step Stochastic Refinement and Structural Contrastive Learning | [全文](assets/papers/2026-bridgenaf-ct.pdf) | 用户提供 ICICIC 2026 会议稿，8 页，Song、Lu、Li，首页有会议名称和 2026 年 11 月 20–23 日；收录作者会议稿，原件 Received/accepted 为 XXX，未补写正式发表日期、页码或 DOI。Scholar 当前未找到对应条目，留空链接，未虚构 citation ID。 |
| Robust support vector machine based on sample screening | [全文](assets/papers/2024-robust-svm-sample-screening.pdf) | 论文.zip 中 28.pdf，8 页作者稿，Guo、Li、Hu，与原有 Scholar 记录核对后补充。 |
| An Improved Efficient Algorithm for Spiking Neural Network Through Dataset Distillation | [全文](assets/papers/snn-dataset-distillation-ssrn-4836784.pdf) | 论文.zip 中 45.pdf，36 页 SSRN 预印本，Sisi Chen、Xiaofeng Chen、Wenming Cao、Weikai Li，SSRN 4836784；保留未同行评审水印与预印本状态。仅压缩内嵌图片并去除私人电话，不改正文。 |
| MVSSL-GT: A Graph Transformer Method with Multi-View Contrastive Self-Supervised Learning | [全文](assets/papers/2025-mvssl-gt.pdf) | 用户提供 IEEE 出版版，6 页，Lu、Tian、Li，DOI 10.1109/CPSI66656.2025.11343950；补充原有记录。 |
| Multi-view comparative self-supervised graph learning for neuro-disease diagnosis using functional brain networks | [全文](assets/papers/scholar-33.pdf) | 用户提供 IEEE 出版版，6 页，Tian、Xu、Li，DOI 10.1109/ICCSI62669.2024.10799414；更新原有副本。 |
| Revisiting Multi-Modal Alignment: In Distribution View | [全文](assets/papers/scholar-19.pdf) | 用户提供 IEEE 出版版，6 页，Li、Tian、Li、Tang，DOI 10.1109/SMC58881.2025.11343481；更新原有副本。 |

压缩包共 16 份 PDF，新增上表 SVM 与 SSRN 数据集蒸馏两份，20/27/3/34/36/39/4/40/41/42/43/47/7/8.pdf 对应的 14 篇已有本地全文，保留既有版本。用户随后提供 PCMF.pdf，题名为 A multi-frequency approach of the altered functional connectome for autism spectrum disorder identification，作者名单未包含李伟凯；经用户明确选择暂不加入，保留待核实。

最终本次共新增 8 份本地全文（含两个新条目）、更新 4 份已有版本；网站共 93 条记录、63 份全文、30 篇待补。剩余 30 篇开放全文检索结果见 [2026-12-15 逐篇复查](FULLTEXT_SEARCH_AUDIT_2026-12-15.md)，这轮没有额外取得匹配的可下载正文。

## 2026-12-16 补充 MRI 增强论文全文

用户提供 IEEE 出版版 Anatomy-Preserving Schrodinger Bridge for Unpaired MRI Quality Enhancement，作者 Jingxuan Cui、Jiabin Yin、Weikai Li、Qilin Wang，6 页。核对现有 Scholar 记录 EUQCXRtRnyEC、CPSI 2026、DOI 10.1109/CPSI70510.2026.11734653 与原文一致。公开副本为 [A4 全文](assets/papers/2026-anatomy-preserving-mri-enhancement.pdf)，保留正文、公式、图表、可检索文字及版权信息，1,960,312 字节。该条已存在，本次仅补全文，不重复新增论文。现为 93 条记录、64 份全文、29 篇待补。

## 2026-12-16 两份重复全文核对

用户追加 Hidden Markov Model Reveals the Changes in Brain Dynamics Among Patients with End-Stage Renal Disease under Different Dialysis Methods 与 Enhancing Functional Brain Network Construction for Neurological Disorder Diagnosis through Modularity-Driven Regularization 两份 PDF。前者10页，Sun、Li、Yu、Chen、Zhang，正文与 [已有全文](assets/papers/scholar-26.pdf)一致，数学公式提取顺序不同；原件9.37 MB，现有 A4 优化版2.33 MB已满足要求。后者6页，Sun、Chen、Li，DOI 10.1109/ICCSI62669.2024.10799375，与 [已有全文](assets/papers/scholar-32.pdf)一致，差异为公式提取顺序和 IEEE 下载页脚。保留现有两份完整 A4 副本，不重复新增条目或降低图片质量。全文数仍64、待补29。

## 2026-12-22 补充药物靶点预测论文全文

用户提供的 Neurocomputing 出版版《Domain generalization meets mutual bi-attention: A novel approach to drug-target prediction》，作者 Jie Yang、Weikai Li、Kun Qian、Zhen Cheng，与现有 Scholar 条目 dfsIfKJdRG4C 匹配。依据论文首页补齐简历引文卷号 703，文章号 134626，[DOI](https://doi.org/10.1016/j.neucom.2026.134626)。[网站全文](assets/papers/2026-dg-dti.pdf) 保留全部 9 页，按原比例上下留白至 A4。

## 2026-12-23 补充 RobustGAN 与 Dual-Adapter 全文

- Cross-modal medical image generation from MRI to PET using robust generative adversarial network：用户提供 Elsevier 出版版，11 页，作者 Yueteng Yang、Bing Li、Wenming Cao、Xuemei Chen、Weikai Li，与现有 Scholar 条目 RYcK_YlVTxYC 及 DOI 10.1016/j.eswa.2025.129287 匹配。[公开全文](assets/papers/2026-robustgan-mri-to-pet.pdf) 保留全部页面和可检索文字，按原比例居中至 A4，4,875,259 字节。公开副本仅在文本层将手机号形式邮箱的本地数字遮盖为 133****8579，用户原文件未修改。
- Dual-Adapter: Enhancing Adaptation via Dual-Path Adapters with Dual-Constraint for Parameter-Efficient Fine-Tuning：用户提供 7 页作者稿，作者 Weikai Li、Zeyi Wang、Yuan Li、Limei Zhang、Xueyi Zhou、Dong-Kyu Chae、Ying Tang，与现有 Scholar 条目 NhqRSupF_l8C 匹配。[公开全文](assets/papers/2026-dual-adapter.pdf) 保留全部页面和可检索文字，按原比例居中至 A4，1,132,193 字节；按作者稿关联，不标记为 IEEE 出版版。
- 本次只补充两个已有条目的全文，不新增论文记录。现为 93 条论文、67 份全文、26 篇待补。
