# 待补全文逐篇检索记录

核查日期：2026-11-29。范围：网站当前未关联本地全文的全部 36 篇。此前已补充的 STWave 全文不在本表中。

## 检索与判定

- 每篇均按完整题名检索，并核对 Crossref DOI 与 OpenAlex 作者、来源和开放获取位置；另检索了 Google Scholar、出版社、arXiv、作者实验室/代码仓库、PMC、OpenReview、SSRN 等来源。未将题名相近的论文、目录、会议报告幻灯片、审稿意见或下载错误网页当成正文。
- Crossref/OpenAlex 命中只用于定位，不等于取得全文；下载结果以收到的实际文件为准。出版社标记 closed 也不等于永久不存在作者预印本。
- 本轮从元数据找到并尝试了 56 个实际资源入口（包括出版社 PDF 链接、开放获取位置及出版社常规对应链接），未取得新增可确认匹配的 PDF。IEEE 下载端返回 418；Elsevier API 返回 406；Wiley/Oxford 返回 403；Cambridge 的 PDF 元数据入口实际返回 HTML。
- OpenReview 的 Robust support vector machine based on sample screening 与 SSRN 两条预印本另外尝试，下载端要求验证或返回限制页面；未冒充全文上传。
- 中文论文按中文题名、作者、年份与 DOI 单独核对，排除了英文索引规范化导致的同题误匹配；未取得原刊正文。

- 同时对本机 `../论文/论文/` 中 35 份 PDF 尝试读取前两页：13 份成功、22 份限时未能读取；已读取材料没有匹配本表题名。未把不可读取文件误标为已核查正文。

## 全部 36 篇

| 序号 | 论文 | 已定位来源 | 本轮结果 |
| --- | --- | --- | --- |
| 1 | A Multi-Branch Fusion Unsupervised Low-Light Enhancement Network Based on Style Modulation | [DOI](https://doi.org/10.1109/smc63593.2026.11789052) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 2 | A Speckle Mutual Information-Based Network for Imaging Through Dynamic Scattering Media | [DOI](https://doi.org/10.1109/cpsi70510.2026.11734628) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 3 | Anatomy-Preserving Schrodinger Bridge for Unpaired MRI Quality Enhancement | [DOI](https://doi.org/10.1109/cpsi70510.2026.11734653) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 4 | Cross-modal medical image generation from MRI to PET using robust generative adversarial network | [DOI](https://doi.org/10.1016/j.eswa.2025.129287) | 定位 Elsevier 文章，API 下载返回 406；未取得匹配作者稿 |
| 5 | Domain generalization meets mutual bi-attention: A novel approach to drug-target prediction | [DOI](https://doi.org/10.1016/j.neucom.2026.134626) | 定位 Elsevier 文章，API 下载返回 406；未取得匹配作者稿 |
| 6 | Dual-Adapter: Enhancing Adaptation via Dual-Path Adapters with Dual-Constraint for Parameter-Efficient Fine-Tuning | [DOI](https://doi.org/10.1109/smc63593.2026.11788786) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 7 | Fixed-Target Reuse of Sensor-Disjoint Human-Sensing Data via Bridge-Guided Signal-Format Conversion | [DOI](https://doi.org/10.1109/cpsi70510.2026.11734614) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 8 | GenLink-HGNN: Generative Virtual Neighbor Augmentation for Link Prediction in Heterogeneous Networks | [DOI](https://doi.org/10.1109/smc63593.2026.11788829) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 9 | Machine learning-based assessments of perioperative features in determining long-term conduct block post-transcatheter closure of ventricular septal defect | [DOI](https://doi.org/10.1017/s1047951126123506) | 定位出版方 PDF 元数据链接，但下载返回 HTML |
| 10 | PhysDec-SB: Physics-Guided Pseudo-Label Decoupling and Schrödinger Bridge for Unpaired Underwater Image Enhancement | [DOI](https://doi.org/10.1109/smc63593.2026.11789137) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿；检索到幻灯片但未当作论文上传 |
| 11 | Robust Identification of Subjective Cognitive Decline under Noisy Labels via Self-Adaptive Sample Selection | [DOI](https://doi.org/10.1109/smc63593.2026.11788462) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 12 | Time-Frequency Dual-Branch Learning for Robust Gas Biomarker Classification towards Non-invasive Disease Detection | [DOI](https://doi.org/10.1109/smc63593.2026.11788456) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 13 | TumorAL: Evidence-aware active learning for 3D tumor segmentation | [DOI](https://doi.org/10.1016/j.neucom.2026.134239) | 定位 Elsevier 文章，API 下载返回 406；未取得匹配作者稿 |
| 14 | Attention Transfer Based Hybrid Knowledge Distillation for Multimodal Brain Tumor Segmentation | [DOI](https://doi.org/10.1109/bigdata66926.2025.11400850) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 15 | Auto-weighted projective one-step multi-view clustering | [DOI](https://doi.org/10.1016/j.neucom.2025.131960) | 定位 Elsevier 文章，API 下载返回 406；未取得匹配作者稿 |
| 16 | Incorporating Negative Node Information in Graph Transformer for MDD Diagnosis | [DOI](https://doi.org/10.1109/cpsi66656.2025.11343902) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 17 | Iterative neural networks for improving memory capacity | [DOI](https://doi.org/10.1016/j.neunet.2024.106936) | 定位 Elsevier 文章，API 下载返回 406；未取得匹配作者稿 |
| 18 | MVSSL-GT: A Graph Transformer Method with Multi-View Contrastive Self-Supervised Learning | [DOI](https://doi.org/10.1109/cpsi66656.2025.11343950) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 19 | More insights into disruption and decoupling of individual metabolic connectomes in Parkinson's disease | [DOI](https://doi.org/10.1016/j.pnpbp.2025.111578) | 定位 Elsevier 文章，API 下载返回 406；未取得匹配作者稿 |
| 20 | TopoGCL: Multi-Scale Topological Contrast for Graph Representation Learning | [DOI](https://doi.org/10.1109/cpsi66656.2025.11343944) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 21 | An Improved Algorithm for Spiking Neural Networks with Multi-Scale Attention Coding | [DOI](https://doi.org/10.1109/iccsi62669.2024.10799456) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 22 | Dynamic Graph Contrastive Learning for Neuro Disease Identification using Resting-State fMRI | [DOI](https://doi.org/10.1109/iccsi62669.2024.10799314) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 23 | Effects of individual metabolic brain network changes co-affected by T2DM and aging on the probabilities of T2DM: protective and risk factors | [DOI](https://doi.org/10.1093/cercor/bhad439) | 定位 Oxford PDF，下载返回 403 |
| 24 | Efficient and accurate capsule networks with b-spline-based activation functions | [DOI](https://doi.org/10.1109/ntci64025.2024.10776434) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 25 | Improved domain-adversarial neural networks with mixup and pseudo-labeling | [DOI](https://doi.org/10.1109/iccsi62669.2024.10799273) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 26 | Limbic/paralimbic connection weakening in preschool autism-spectrum disorder based on diffusion basis spectrum imaging | [DOI](https://doi.org/10.1111/ejn.16615) | 定位 Wiley 正文，PDF 下载返回 403；未采用审稿意见 |
| 27 | Robust support vector machine based on sample screening | [DOI](https://doi.org/10.1109/icist63249.2024.10805427) | 定位 IEEE/OpenReview，IEEE 返回 418，OpenReview 要求验证 |
| 28 | Synthesizing Aβ-PET based on multi-modal neuroimaging fusion for pathological diagnosis of Alzheimer’s disease | [DOI](https://doi.org/10.1109/iccsi62669.2024.10799337) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 29 | Topological properties analysis and identification of mild cognitive impairment based on individual morphological brain network connectome | [DOI](https://doi.org/10.1093/cercor/bhad450) | 定位 Oxford PDF，下载返回 403 |
| 30 | An improved AdaBoost method in imbalanced data Learning | [DOI](https://doi.org/10.1109/iccsi58851.2023.10303953) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 31 | Minimum error entropy high-order extended Kalman filter | [DOI](https://doi.org/10.1109/iccsi58851.2023.10303856) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 32 | PageRank algorithm based on dynamic damping factor | [DOI](https://doi.org/10.1109/iccsi58851.2023.10303849) | 定位 IEEE 论文，PDF 下载返回 418；未取得匹配开放作者稿 |
| 33 | Wavelet transform-based frequency self-adaptive model for functional brain network | [DOI](https://doi.org/10.1093/cercor/bhad357) | 定位 Oxford PDF，下载返回 403 |
| 34 | 一种自适应分数阶偏微分图像增强模型. | [DOI](https://doi.org/10.3969/j.issn.1007-130X.2018.04.017) | 定位原刊题录与 DOI，未取得匹配全文 |
| 35 | An Improved Efficient Algorithm for Spiking Neural Network Through Dataset Distillation | [DOI](https://doi.org/10.2139/ssrn.4836784) | 定位 SSRN 预印本，下载端验证/访问限制 |
| 36 | Graph Adversarial Discriminative Domain Adaptation with Category-Level Alignment | [DOI](https://doi.org/10.2139/ssrn.4898772) | 定位 SSRN 预印本，下载端验证/访问限制 |
