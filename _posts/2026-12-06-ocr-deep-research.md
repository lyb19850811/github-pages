---
report: 83
title: OCR 深度研究：从两阶段引擎到端到端 VLM 与 Agentic 抽取
date: 2026-12-06
tags: [ocr, document-ai, vlm, llm, paddleocr, tesseract, landing-ai, agentic-ai]
summary: 以开源仓库、arXiv 论文、官方 benchmark 与 landing.ai ADE 文档为一手源，系统性拆解 OCR：四层目标（字符级 CER/WER → 版面保真 → 语义抽取 → 可验证 grounding）、两阶段算法原理（DBNet/CRAFT 检测 + CRNN/CTC/SVTR 识别）、传统引擎谱系（Tesseract/PaddleOCR/EasyOCR/DocTR/TrOCR/OCRmyPDF）、端到端 VLM OCR（GOT-OCR2.0/PaddleOCR-VL/Qwen2.5-VL，OmniDocBench 上 0.9B 专业模型反超 GPT-4o/Gemini）、landing.ai ADE 的 agentic 抽取与 DPT-3 grounding、评测与合成数据、工程部署与成本、实战难点与坑，以及五层落地方案全景与选型决策树。含本机 Tesseract 实测（干净文本 0.14s 全对、旋转 5° 即退化）。
math: false
---

# OCR 深度研究：从两阶段引擎到端到端 VLM 与 Agentic 抽取

## 一、结论先行

1. **OCR 的目标正在升维**：从「把图像里的字认对」（字符级 CER/WER）→「恢复版面结构」（检测框/阅读顺序）→「抽取语义字段」（键值对/表格/关系）→「可验证」（每个值 grounding 到页面坐标 + 置信度）。前两者是「识别」，后两者是「文档理解」，这是理解当代 OCR 的第一根轴线。
2. **技术谱系分三代**：① 传统两阶段（文本检测 + 文本识别，DBNet/CRAFT + CRNN/SVTR）；② 端到端 VLM（一个大模型直接 image→文本/结构，GOT-OCR2.0/PaddleOCR-VL/Qwen2.5-VL）；③ Agentic 抽取（landing.ai ADE：模型 + 工具路由 + grounding，把 OCR 做成可审计的 API）。三代不是替代关系，是**精度/成本/可控性的三角权衡**。
3. **一个反直觉的硬事实**：在 OmniDocBench v1.5 上，百度 **0.9B 的 PaddleOCR-VL（92.86）反超 GPT-4o（75.02）、Gemini 2.5 Pro（88.03）、Qwen2.5-VL-72B（87.02）**。OCR 是「专用小模型打赢通用大模型」的少数领域之一——因为它是一个定义清晰、数据可合成的窄任务。
4. **落地五层**：开源引擎（Tesseract/PaddleOCR/EasyOCR）→ 开源文档解析框架（MinerU/Marker/Docling/RAGFlow DeepDoc）→ 云平台 API（Document AI/Textract/Azure）→ 商业 SDK（ABBYY 等）→ Agentic 抽取（ADE/Datalab/LlamaParse）。选型的五维是成本/精度/隐私/延迟/可控性。
5. **一个本机实测**（macOS arm64，tesseract 5.5.3）：干净英文文本 0.14s 全对；**同一张图旋转 5° 后直接漏读大半句**——这就是「预处理/纠偏决定传统 OCR 上限」的具体证据。

---

## 第一篇 认识、目标与术语边界

### 二、OCR 的定义与四层目标

**OCR（Optical Character Recognition，光学字符识别）** 的原始定义是「把图像中的文字转换成机器可读的字符编码」。但这个定义在 2026 年已经严重过时：现代 OCR 系统的输出不是「一串字符」，而是「带结构、可定位、可抽取的结构化文档」。

把「目标」拆成四层，每层对应一类产品和一类评测：

| 层 | 目标 | 输出 | 典型产品 | 对应评测 |
|---|---|---|---|---|
| 1 字符级 | 把字认对 | 纯文本串 | Tesseract、PP-OCRv5 的识别头 | CER/WER |
| 2 版面级 | 恢复结构与阅读顺序 | 带框/分块的文本 | PP-Structure、DocLayout-YOLO、DeepDoc | DetEval、IoU、阅读顺序 |
| 3 语义级 | 抽取字段/表格/关系 | JSON（键值对、表格、实体） | PP-ChatOCR、Textract Analyze、ADE `/extract` | F1、ExtractBench |
| 4 可验证级 | 每个值可溯源 | 值 + 页面坐标 + 逐词置信度 | landing.ai DPT-3、Marker 定位 | grounding 精度、审计 |

**关键认知**：第 1 层（CER）高 ≠ 第 2/3 层好。一个把每个字都认对、却把三栏报纸读成一坨串文的系统，CER 满分但版面全错；而 landing.ai 在 ExtractBench 博客里亲自演示了「值认对了、因标点/大小写/单位被判定为错」的 7000 多个案例——说明**即使到了语义层，评分口径也决定排名**（详见 §15）。

### 三、术语边界（避免概念混淆）

| 术语 | 含义 | 与 OCR 的关系 |
|---|---|---|
| 场景文本识别（Scene Text） | 自然场景里的文字（车牌、招牌、路牌） | 数据分布、方法、评测（ICDAR 场景系列）与文档 OCR 不同，光照/透视/形变是主敌 |
| 文档 OCR（Document OCR） | 扫描件/PDF/票据上的文字 | 版面/表格/公式是主敌，本文主体 |
| ICR（智能字符识别） | 手写体识别 | OCR 的困难子集，手写数据难合成、难泛化 |
| OMR（光学标记识别） | 涂卡/勾选框识别（答题卡） | 相邻但不等，检测「是否涂黑」而非「识别字符」 |
| Document AI / Document Understanding | 文档理解的上位概念 | OCR 是它的一个前置步骤，还包含分类/抽取/问答 |
| 结构化抽取（KV Extraction） | 从文档抽键值对/表格 | 传统 OCR 的输出是「文本」，抽取是「理解」，中间隔着版面恢复 |

---

## 第二篇 算法原理

### 四、图像预处理：决定上限的那一步

深度学习 OCR 的识别网络再强，输入图像烂也白搭。预处理是「决定上限」的工程：

- **二值化**：把灰度/彩图转成黑白。全局阈值 Otsu 适用于光照均匀；光照不均的扫描件用**自适应阈值 Sauvola**（按局部窗口算阈值）。Tesseract 传统管线依赖这一步，二值化做坏直接漏字。
- **纠偏（deskew）与透视矫正**：扫描/拍照常带旋转或透视。我本机实测：同一句英文，**正着 0.14s 全对，旋转 5° 后 Tesseract 只读出「The quick brown fo j」和「text into machine-readable characters,」两截**——中间的「x jumps over the lazy dog. OCR converts images of」整段丢失。传统引擎对旋转极其敏感，须先 Hough 变换/投影轮廓求倾角再纠正。
- **去噪**：去除扫描噪声、印章、水印、墨迹。
- **超分辨率**：低分辨率小字先超分再识别。

> 结论：VLM OCR 的一大卖点正是「省掉这些预处理」——它直接在整图上端到端理解，对旋转/透视/噪声的鲁棒性强得多（这是 GOT-OCR2.0、PaddleOCR-VL 敢说「phone photos / degraded scans」的原因）。

### 五、文本检测

检测回答「字在哪里」，输出文本框（矩形/四边形/任意多边形）。代表性方法：

| 方法 | 思路 | 特点 |
|---|---|---|
| EAST | 全卷积直接回归四边形 + 得分图 | 快，但弯曲线不友好 |
| CRAFT | 预测**字符级**区域 + 字符间亲和力 | 对弯曲/艺术字强，但字符级标注贵 |
| PSENet | 渐进尺度扩展，输出任意形状 | 密集弯曲文本 |
| **DBNet / DB++** | **可微二值化**：把二值化写进网络可导 | 工业主流，PaddleOCR 检测头用 DB/DB++；简洁且快 |

**DBNet 的「可微二值化」是理解现代检测的关键**：传统做法是先预测「文字概率图」，再用固定阈值二值化得到文本框——阈值这一步不可导，训练时梯度传不回去。DBNet 用一个近似阶跃的可导函数替代硬阈值，让二值化参与反向传播，端到端训练，检测更准更稳。

### 六、文本识别与解码

识别回答「框里是什么字」，输入是裁出来的文字条，输出字符序列。主流架构 **CRNN**（CNN + RNN + 解码）：

```
图像条 → CNN 提取特征 → 序列化 → RNN/Transformer 建模上下文 → 解码器输出字符序列
```

**两个解码范式是分水岭**：

- **CTC（Connectionist Temporal Classification）**：输出「含空白符」的序列，靠对齐消歧。快、训练稳，但隐式假设字符间独立。
- **Attention 解码**：自回归逐字生成，能学语言上下文，长尾/上下文依赖场景更准，但更慢、更易「错位」。

近年的 **SVTR（Single Visual Text Recognition，2022）** 干脆扔掉 RNN，纯 Transformer 做视觉文本识别，成为 PP-OCRv3/v4 的识别头——更快、参数更省、精度更高。识别还常配**方向分类器**（0°/90°/180°/270°）先摆正再识别。

> 术语提醒：CTR/Attention 是「识别」内部的解码选型；「端到端 VLM OCR」（§9）是另一个层次的「端到端」——前者联合训练检测+识别，后者用一个大模型整体读图。两处「端到端」含义不同，务必分清。

### 七、后处理

- **阅读顺序恢复**：多栏/混排要把检测框按人读顺序排（先列后行等）。这是「版面级目标」的核心，也是 OmniDocBench 里「reading order edit distance」这一指标的由来。
- **行聚合 / NMS**：把重叠框合并、去重。
- **表格/版面恢复**：把检测+识别结果组装回表格结构、标题层级（这一步常交给专门的版面模型，如 DocLayout-YOLO、LayoutLM 家族）。
- **语言模型纠错**：用词典/统计语言模型修正明显错字。

---

## 第三篇 技术谱系一：传统 OCR 引擎

### 八、代表性引擎对比

| 引擎 | 出品/维护 | 架构 | 语言 | 许可证 | 形态 | 适用与局限 |
|---|---|---|---|---|---|---|
| **Tesseract 5.x** | Google（源自 HP，1985） | 非 DL 检测（连通域/二值化）+ LSTM 识别（4.0 起） | 100+（traineddata 语言包） | Apache 2.0 | C++ 库 + CLI | 快速/离线/多语言；对复杂版面、低质量、旋转极敏感，需预处理 |
| **PaddleOCR（PP-OCRv5）** | 百度 PaddlePaddle | DB/DB++ 检测 + SVTR 识别；3.0 起升级为文档解析系统 | 中英等 80+ | Apache 2.0 | Python 套件 + 训练/部署工具链 | 中文生态最强、工具链最全（训练/量化/服务化）；GPU 依赖 Paddle 栈 |
| **EasyOCR** | JaidedAI | CRAFT 检测 + CRNN + ResNet | 80+ | Apache 2.0 | PyTorch | 上手最快、场景文本友好；精度一般 |
| **DocTR** | Mindee | DBNet/LinkNet 检测 + CRNN/SAR/Master | 多语言 | Apache 2.0 | TF + PyTorch | 学术友好、可训练、可复现；生态小于 Paddle |
| **TrOCR** | 微软 | ViT 编码器 + RoBERTa 解码器（纯 Transformer） | 英文为主 | MIT | HF transformers | **只做识别**（无检测），需配合检测器 |
| **OCRmyPDF** | jbarlow83 | 调用 Tesseract，不自己识别 | — | MPL-2.0 | CLI | 把扫描 PDF 变成「可搜索 PDF」的桥接层，落地常用 |

**一句话选型**：要**中文 + 完整工具链 + 可训练**选 PaddleOCR；要**快速离线多语言**选 Tesseract；要**上手快**选 EasyOCR；要**把扫描 PDF 变可搜索**直接上 OCRmyPDF。这几个不是互相替代，是「引擎 vs 桥接层」的互补。

**传统 OCR 的本质局限**：它把任务切成「检测 → 识别 → 后处理」多段，每段的错误会级联；且每段是「小模型」，看不到全局版面。这是下一代的切入点。

---

## 第四篇 技术谱系二：端到端 VLM OCR

### 九、范式转变：为什么 VLM 能做 OCR

VLM（Vision-Language Model）＝ 视觉编码器（把图像变成 token）+ 语言模型（自回归生成）。OCR 对 VLM 而言只是「看图说话」的特例——所以 GPT-4V/Gemini 天然会认字。与两阶段引擎的本质差异：

| 维度 | 两阶段引擎 | VLM OCR |
|---|---|---|
| 处理 | 检测→识别→后处理，多段级联 | 一步 image→文本/结构 |
| 版面/公式/图表 | 需专门模块，弱 | 天然理解，直接出 Markdown/LaTeX |
| 鲁棒性 | 对旋转/透视/噪声敏感 | 强（GOT 支持 phone photos、degraded scans） |
| 可控性 | 有 bbox、可定位 | 无显式 bbox，难定位、易**幻觉**（编造文字） |
| 成本/延迟 | 低（CPU 可跑） | 高（需 GPU，大模型逐页烧算力） |

**三角权衡**：精度高 ↔ 成本高 ↔ 可控性差，三者不可兼得。落地的普遍折中是**混合**：干净数字 PDF 走轻量提取，扫描件/公式/复杂表格才送 VLM（Marker 的 `balanced` 模式就是这个思路，见 §24）。

### 十、代表模型与趋势

| 模型 | 出品 | 规模 | OmniDocBench v1.5 | 定位 |
|---|---|---|---|---|
| **PaddleOCR-VL** | 百度 | **0.9B** | **92.86** | 专用：PP-DocLayoutV2 版面 + 0.9B reader，Apache |
| MinerU 2.5 | OpenDataLab | 1.2B | 90.67 | 专业文档解析 |
| Gemini 2.5 Pro | Google | 未公开 | 88.03 | 通用前沿 |
| Qwen2.5-VL-72B | 阿里 | 72B | 87.02 | 通用 VLM |
| InternVL3.5 | OpenGVLab | 241B | 82.67 | 通用 VLM |
| GPT-4o | OpenAI | 未公开 | 75.02 | 通用前沿 |
| **GOT-OCR2.0** | 阶跃/UCAS | 580M | — | 专用 OCR-2.0（下文） |
| MiniCPM-V | OpenBMB | 小 | — | 端侧多模态 |

**三个代表性故事**：

1. **GOT-OCR2.0（OCR-2.0 理论，2024-09）**：把「所有人工光学信号」（普通文本、数学/分子公式、表格、图表、五线谱、几何图形）统称「字符」，用一个 580M 的「高压缩编码器 + 长上下文解码器」端到端处理。输入支持整页/切片，输出支持 plain/format 两种——`format` 直接出 Markdown/TikZ/SMILES/Kern；还支持「坐标/颜色指定区域」的交互式 OCR、动态分辨率、多页。已并入 HuggingFace transformers。
2. **PaddleOCR-VL（2025-10）**：证明了「专用小模型打通用大模型」。0.9B（Keye-VL 视觉编码 + ERNIE-4.5-0.3B 语言模型），用 PP-DocLayoutV2 先分块定阅读顺序，再逐块读，后处理拼 Markdown/JSON。**92.86 > Gemini 2.5 Pro 88.03**，单 A100 吞吐 1.35 页/s（vLLM）。
3. **通用 VLM 反而垫底**：GPT-4o 只有 75.02。通用大模型「会认字」但「不擅长逐页精确还原版面」，OCR 的确定性输出不是它的强项。

### 十一、混合落地趋势

纯 VLM 逐页烧 GPU 不经济。主流工程路线是**「VLM 理解 + 轻量检测回归 + 版面解析」三段混合**：

- **PaddleOCR 3.0**（2025-07，arXiv 2507.05595）把这个思路产品化：PP-OCRv5（多语言识别）+ PP-StructureV3（分层文档解析）+ PP-ChatOCRv4（关键信息抽取），全部 <1 亿参数，号称「对标十亿级 VLM 的精度 + 更低成本」。
- **Marker** 的 `balanced` 模式：干净拉丁文本走 CPU 文本层提取，只把公式/复杂表格/CJK/扫描页路由到 GPU VLM（Surya 2.5）。
- **MinerU 4.x**：`flash/basic/standard/advanced` 分级，按页伪置信度决定是否动用版面模型。

---

## 第五篇 landing.ai ADE（Agentic 抽取）

### 十二、定位与机制

**landing.ai ADE（Agentic Document Extraction）** 是吴恩达（Andrew Ng）创立的 landing.ai 推出的**智能体式文档抽取 API**，不是本地 OCR 引擎。它把 OCR + 版面理解 + 字段抽取打包成「可组合的 API」，核心理念是 **agentic（看、推理、行动）+ grounding（可溯源）**。

**一组可组合 API**（各自独立、可串联成流水线）：

| API | 作用 |
|---|---|
| `/parse` | PDF/扫描件/图片/Office → Markdown + JSON，保留版面/阅读顺序/表格/图，逐块逐词 grounding |
| `/extract` | 按你定义的 JSON schema 抽字段（单个发票总额到数千行数组），每个值带回它在 Markdown 里的出处 |
| `/classify` | 对混合文档包分页分类 |
| `/split` | 把混包拆成单文档 |
| `/section` / `/schema` | 版面分段 / 构建 schema |
| `/ground` | 值定位到页面（DPT-3 词级） |

**agentic 体现在三点**（官方原文）：无需配置/自定义指令；自动路由到正确工具、能读从没见过的文档；拆分大任务并行处理、返回单一响应。

**两个解析模型**：

- **DPT-3 Pro**（默认）：读一切——手写、表单、图表、扫描件、手机拍照、非拉丁文。
- **DPT-3 Verity**：快速解析数字 PDF，**<5 美元/1000 页**，逐词置信度。

**grounding 是 ADE 的护城河**：每个值可定位到**词级 / 表格单元格级**，带页面坐标，形成完整审计轨迹。这正是 OCR 第四层目标「可验证」的产品化——也是「传统 OCR + LLM 抽取」方案做不到的（官方直接声称「比 OCR-plus-LLM 更准」）。

### 十三、精度与成本

- **ExtractBench**（LlamaIndex 的文档抽取基准，370 份文档、值级 F1）：DPT-3 Pro 得 **94.11 F1**，平均 **$0.047/页**（标准服务档）。排行榜上前 17 家集中在 94–96 F1，成本把它们分成三档（<5¢、5–10¢、>10¢/页），landing.ai 落在最便宜档。
- **计费**：信用制，1 credit = $0.01；成本三杠杆＝模型 × 服务档 × 返回字符数。整页价格区间约 **$0.01–$0.19/页**。
- **部署**：云 / 你的 VPC / 本地（Enterprise），支持零数据保留（ZDR）、HIPAA BAA、SSO。
- **客户**：Morgan Stanley、Roche、Barclays、Deloitte、Intel、Qualcomm、Toyota 等（金融/保险/医疗/能源/法务/物流）。

**和引擎的本质差异**：ADE 卖的是「可审计的字段抽取结果」，不是「识别能力」。你把文档丢进去，拿回的是「带坐标、带置信度、可追溯的 JSON」——直接喂给下游系统或 AI agent。

---

## 第六篇 评测与数据

### 十四、指标定义与陷阱

| 指标 | 度量什么 | 陷阱 |
|---|---|---|
| CER / WER | 字符/词错误率（编辑距离/总长） | **只测「认对字」**，不测版面/表格/语义；对长文友好、对短字段（发票金额）单字错就全错 |
| IoU / DetEval | 检测框重合度 | 只测「框对没对」，不测框里字 |
| mAP | 检测平均精度 | 同上 |
| OmniDocBench 综合分 | 文本编辑距离 + 公式 CDM + 表格 TEDS + 阅读顺序 | 文档解析的「准系统」分 |
| ExtractBench value F1 | 字段级抽取值是否与 answer key 一致 | **评分口径决定排名**：标点/大小写/单位/千分位都算错（见下） |

**ExtractBench 的教训**（landing.ai 博客实锤）：他们逐条复核了被标错的值，发现 **7543 个「功能等价」值全被判错**——比如页面印 `P.O.Box 1330`、answer key 是 `P.O. Box 1330`（多了空格），页面印 `Bachelor's`、answer key 是 `Bachelor’s`（弯引号），`-583.07` vs `-$583.07`（美元符号），`14-19` vs `14-19 years`（单位）。**字段抽取的价值不是「和某个 answer key 逐字符一致」，而是「下游拿到这个值能正确行动」**。选评测时务必看 scorer 的口径。

### 十五、基准与数据集

| 基准 | 测什么 | 用途 |
|---|---|---|
| ICDAR 2015/2017/2019 | 场景文本检测/识别（DetEval、end-to-end） | 场景 OCR 学术竞赛标准 |
| Total-Text / CTW / ReCTS | 弯曲文本 / 中文场景 / 中文文档 | 场景与中文专项 |
| OCRBench | 跨场景综合（检测+识别+公式等子任务加权） | 综合 OCR 能力 |
| OmniDocBench | 文档解析（文本/公式 CDM/表格 TEDS/阅读顺序） | 文档→Markdown 的准系统分 |
| ExtractBench | 字段级抽取（value F1） | Agentic 抽取、结构化字段 |

### 十六、合成数据与微调

OCR 是**最适合合成数据**的 CV 任务之一——文字可以程序化生成：

- **TRDG（TextRecognitionDataGenerator）**：随机文本 + 随机字体/背景/噪声/畸变 → 海量识别训练对。
- **SynthText**：把文本贴到自然图片上 → 场景检测/识别训练数据。
- **领域微调**：通用模型 + 你的票据/处方/合同语料 fine-tune（LoRA 即可），是落地的标准动作。GOT-OCR2.0 官方就提供 ms-swift 一键 LoRA 微调。

**数据闭环**：线上 bad case → 标注 → 回灌微调 → 再部署，是传统 OCR 工程团队的常规流程；VLM 时代这条闭环依然成立，只是微调对象从「检测/识别小模型」换成了「VLM」。

---

## 第七篇 使用场景

### 十七、场景清单与选型映射

| 场景 | 难点 | 推荐方案 |
|---|---|---|
| 发票/票据报销 | 字段多、版式杂、金额敏感 | 云平台预建模型 / ADE `/extract` / PaddleOCR+KV |
| 证照/KYC（身份证/护照/驾照） | 隐私、合规、需定位 | 私有化 PaddleOCR + 自建 KV；云平台有证照专模 |
| 合同/法务 | 长文档、条款抽取、跨页 | 文档解析框架（MinerU/Marker/Docling）+ LLM 抽取 |
| 表单（手写/勾选） | 手写、复选框 | ADE DPT-3 Pro / 云平台表单模型 |
| 车牌/招牌（场景文本） | 实时、端侧、透视 | 端侧模型（MiniCPM-V / 专用车牌检测） |
| 物流单据（提单/箱单） | 表格、多语言、格式乱 | 云平台表格 / MinerU / ADE |
| 医疗处方/化验单 | 表格+代码、隐私 HIPAA | 私有化 + 可 zero-retention 的 ADE |
| 古籍/公式/多语言 | 竖排、繁体、LaTeX | GOT-OCR2.0（format 出 LaTeX）/ PaddleOCR-VL |
| 扫描件数字化/可搜索 PDF | 海量、成本敏感 | OCRmyPDF + Tesseract（纯 OCR 层） |
| RAG 文档预处理 | 版面保真、表格保真 | Docling/MinerU/Marker（产出 LLM-ready Markdown） |

---

## 第八篇 工程系统设计

### 十八、性能与部署

- **推理加速**：PyTorch 训练 → **ONNX 导出 / TensorRT 量化（INT8/FP16）** 是标准路径；PaddleOCR 提供 Paddle Inference / Paddle Lite（移动端）/ PaddleServing。识别类小模型量化后精度损失小、吞吐翻倍。
- **服务化**：单机用 Triton / ONNX Runtime / FastAPI 包一层；高吞吐用 GPU 批处理 + 异步任务队列。
- **移动端/端侧**：车牌、证件、快递面单需离线端侧推理——MiniCPM-V（端侧多模态）、Paddle Lite、MNN/ONNX 移动端运行。
- **硬件异构**：PaddleOCR 3.0 明确支持异构硬件加速（CPU/GPU/昇腾/寒武纪等）；MinerU 支持 Intel/AMD/NVIDIA/Apple Silicon，含核显加速。

### 十九、成本核算

**一个可套用的账**（以云平台公开价为准，2026 年口径）：

| 方案 | 纯 OCR 价格 | 结构化/抽取价格 |
|---|---|---|
| Google Document AI / AWS Textract / Azure AI Document Intelligence | **$1.50/1000 页**（量大 $0.60） | $10–$65/1000 页（预建/自定义模型） |
| landing.ai ADE | — | $0.047/页（ExtractBench 平均）≈ $47/1000 页 |
| 自建（PaddleOCR + GPU） | 边际成本≈0（电+折旧） | 需自建 KV/抽取逻辑 |

**结论**：海量纯 OCR（扫描件数字化）用云平台「Read/Detect」档最便宜；需要结构化字段抽取时，云平台预建模型 $10/1000 页、ADE 约 $47/1000 页（但带 grounding + 可审计）；量极大且字段固定时，自建 PaddleOCR + 微调最省但需养团队。

### 二十、分布式/并发与隐私合规

- **大文档/多语言**：按页并行切分，OCR 天然可并行；异步任务队列（Celery/消息队列）解耦。
- **隐私合规**：KYC/医疗/法务通常要求**数据不出境、私有化部署**。云平台有专有选项（AWS Textract 有 VPC、ADE 有 VPC/on-prem + ZDR + HIPAA BAA），但敏感场景默认走私有化开源方案。

---

## 第九篇 实战难点与坑

### 二十一、图像与输入

- **手写 vs 印刷**：手写难合成、难泛化，VLM/agentic 方案（ADE DPT-3 Pro）显著优于传统引擎。
- **低质量图**：模糊/噪声/反光/印章遮挡/透视畸变——传统引擎逐一需预处理，VLM 端到端更鲁棒。
- **本机实测**（tesseract 5.5.3）：旋转 5° 即漏读整句，是「预处理决定上限」的直接证据。

### 二十二、版面与结构

- **多栏/混排**：阅读顺序是硬伤，须版面模型（DocLayout-YOLO 等）先分块。
- **跨页表格**：表头跨页、单元格跨页合并，需表格结构识别（TSR）单独处理 + 后合并（Marker 的 `--use_llm` 明确做「跨页表合并」）。
- **竖排/古籍/公式**：竖排中文、繁体古籍、数学公式（输出 LaTeX）是传统引擎的重灾区，VLM（GOT format 模式）是当前最优解。

### 二十三、模型与后处理坑

- **VLM 幻觉**：大模型会「编造」图里没有的字，OCR 场景尤其危险（金额/证件号编造＝事故）。缓解：用专用 OCR 模型、grounding 校验、低温度 + 后校验。
- **bbox grounding 缺失**：纯 VLM 出文本不出框，要定位（高亮原文）时拿不到坐标——这正是 ADE 的 DPT-3 词级 grounding、Marker 的定位所补的短板。
- **页眉页脚去重**：扫描书页的页眉页脚/页码会污染 RAG 分块，须去重（Marker 默认去掉，ADE 有去重选项）。
- **长文档切分**：VLM 上下文有限，长文档要按页/块切 + 结果拼接，注意跨块边界。

---

## 第十篇 落地方案、选型与动手实测

### 二十四、落地方案全景（五层）

| 层 | 代表 | 许可证 | 形态 | 何时用 |
|---|---|---|---|---|
| ① 开源引擎 | Tesseract、PaddleOCR、EasyOCR、DocTR、TrOCR | Apache/MIT | 库 + CLI | 自建、可控、成本敏感 |
| ② 开源文档解析框架 | MinerU、Marker、Docling、RAGFlow DeepDoc | Apache/MIT/定制 | 库 + 服务 | 要「文档→LLM-ready Markdown」 |
| ③ 云平台 API | Google Document AI、AWS Textract、Azure AI Document Intelligence | 商业 | SaaS API | 快速上线、无运维 |
| ④ 商业 SDK | ABBYY FineReader、LEADTOOLS、Dynamsoft | 商业 | SDK/本地 | 企业采购、本地集成 |
| ⑤ Agentic 抽取 | landing.ai ADE、Datalab、LlamaParse/LlamaExtract | 商业 | API | 要「可审计的字段 JSON」 |

**第②层的四个框架，各有侧重**（都在「文档→Markdown」赛道，但架构不同）：

| 框架 | 出品 | 内核 | 特点 |
|---|---|---|---|
| **MinerU 4.x** | OpenDataLab | MinerU2.5 VLM + 分级 tier | 长文档/表格/公式强，页/块定位器，agent 友好 |
| **Marker** | Datalab | Surya 2.5 VLM + Indra ONNX + pdftext 混合路由 | 快（16.9 页/s balanced）、CPU 可跑、Pareto 前沿 |
| **Docling** | IBM | GraniteDocling 258M VLM + 统一 DoclingDocument | 格式最全、LF AI & Data、MCP/API 服务 |
| **RAGFlow DeepDoc** | InfiniFlow | 版面识别 + TSR + OCR（可外接 PaddleOCR/Docling） | RAG 引擎的摄取层，绑定 RAGFlow 生态 |

### 二十五、选型决策树

按「成本 / 精度 / 隐私 / 延迟 / 可控性」五维，一个可执行的决策流程：

```text
需要什么？
├─ 只把扫描件变可搜索/抽纯文本 → OCRmyPDF + Tesseract（成本最低）
├─ 中文/可训练/工具链 → PaddleOCR
├─ 要「文档→Markdown」喂 RAG/agent → MinerU / Marker / Docling
├─ 要「字段级 JSON + 可审计 grounding」 → ADE / 云平台抽取档
├─ 海量纯 OCR、无运维 → 云平台 Read/Detect 档（$1.5/千页）
├─ 敏感数据、私有化 → 自建 PaddleOCR + 微调
└─ 手写/复杂版面/公式、精度优先 → VLM（GOT/PaddleOCR-VL）或 ADE DPT-3 Pro
```

**五维口诀**：传统引擎＝成本低/延迟低/可控强，但精度受版面限制；VLM＝精度高/鲁棒强，但成本高/延迟大/难定位；云 API＝无运维但按页计费+数据出境；agentic 抽取＝可审计但最贵、锁供应商。

### 二十六、动手实测（本机，macOS arm64 / tesseract 5.5.3）

用 `pango-view` 渲染干净英文文本 → Tesseract 识别：

| 输入 | 结果 | 耗时 |
|---|---|---|
| 干净文本（Sans 28px，白底黑字） | **全对**：`The quick brown fox jumps over the lazy dog. OCR converts images of text into machine-readable characters.` | 0.14s |
| 同一张图旋转 5° | **漏读大半句**：只剩 `The quick brown fo j` 和 `text into machine-readable characters,` | 0.13s |

**结论**：① 干净输入下传统引擎又快又准；② 5° 旋转就让它崩——传统引擎必须前置 deskew，而这是 VLM 的强项。若要复现 PaddleOCR/VLM 侧，需另装 PaddleOCR 或调 VLM（本机未装，其数字以 §10 OmniDocBench 官方/论文表为准，非本机实测）。

### 二十七、总结与展望

1. **目标升维**是主线：字符 → 版面 → 语义 → 可验证。当代 OCR 的竞争焦点已经不在「认字」，而在「可审计的结构化抽取」。
2. **三代不是替代**：传统引擎守成本/延迟/可控，VLM 攻精度/鲁棒，agentic 抽取卖可审计的字段 JSON。真实系统几乎都是混合。
3. **专用小模型反超大模型**：0.9B PaddleOCR-VL 92.86 > GPT-4o 75.02，说明 OCR 是「数据可合成、任务定义清晰」的窄领域，专用模型 + 合成数据 + 领域微调是性价比最优解。
4. **选型先问「第几层目标」**：认字用引擎，文档转 Markdown 用解析框架，字段抽取用 agentic/云平台，敏感数据私有化自建。

## 参考文献

- PaddleOCR 3.0 Technical Report — arXiv 2507.05595
- General OCR Theory (GOT) — arXiv 2409.01704；GitHub Ucas-HaoranWei/GOT-OCR2.0
- PaddleOCR-VL — arXiv 2510.14528；nest.technology benchmark
- MinerU / MinerU 2.5 — arXiv 2409.18839、2509.22186；GitHub opendatalab/MinerU
- Marker — GitHub datalab-to/marker
- Docling — arXiv 2408.09869；GitHub docling-project/docling
- RAGFlow — GitHub infiniflow/ragflow（DeepDoc / 解析器 FAQ）
- landing.ai ADE — landing.ai/ade、docs.landing.ai/ade/ade-pricing、ExtractBench 博客
- 云平台定价 — Google Document AI / AWS Textract / Azure AI Document Intelligence 官方文档与第三方比价（NotCheapAI 等）
- Tesseract — GitHub tesseract-ocr/tesseract；本机 5.5.3 实测
