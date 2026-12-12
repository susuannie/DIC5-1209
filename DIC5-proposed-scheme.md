# DIC5：Proposed Scheme with Advanced Core Techniques

> 姓名：蘇恩平｜學號：7115056131<br>
> 專題：AI SOC Analyst Agent（第 16 組）<br>
> 延續：DIC3 的 5 Cores、Introduction、Related Work；文獻編號接續 DIC3 的 [1]–[26]，本文引用到的 DIC3 文獻一併列於文末 References<br>
> 資訊圖表：infographic.png（另附檔）

## 0. 對照老師的規範

| 老師規範 | 本檔位置 |
|---|---|
| 作業說明 1：Identify which success path for AI techniques | §1、§2 |
| 白板 1：脈絡搞清楚（DL → CNN、RNN …） | §1 DL 技術脈絡 |
| 白板 2：定位我自己的研究發展（2026 → 2028） | §2 定位與 Success Path |
| 作業說明 2：Find potential techniques for you to use | §2.3 |
| 白板 3：Article Summary Table（研究相關） | §3（14 篇） |
| 繳交 2：Intro／Related work／Proposed scheme，使用文獻摘要表與資訊圖表 | §4（含資訊圖表） |
| 白板 5：Geoffrey Hinton（AI 教父）vs. 黃仁勳 | §5 |
| 繳交 1：對話 | [DIC5-對話紀錄.md](DIC5-對話紀錄.md)（使用 Claude） |

---

## 1. 脈絡：DL 技術家族與在資安的應用

### 1.1 DL 主線（時間軸）

| 年份 | 里程碑 | 解決了什麼 | 留下的問題 |
|---|---|---|---|
| 1986 | Backpropagation（Rumelhart、Hinton、Williams） | 多層網路可以訓練 | 深層網路難訓練、缺資料與算力 |
| 1997 | **RNN／LSTM** | 處理序列資料（文字、時間序列、log） | 長序列難平行化 |
| 1998 | **CNN**（LeNet） | 處理影像等空間結構資料 | 規模受限於算力 |
| 2006 | Deep Belief Net（Hinton） | 逐層預訓練，「Deep Learning」興起 | 缺大規模驗證 |
| 2012 | AlexNet（以 GPU 訓練） | DL 在 ImageNet 大勝，GPU 成為主力 | — |
| 2014 | **GAN**、**Autoencoder** 普及 | 生成與非監督異常偵測 | — |
| 2015 | 〈Deep Learning〉Nature 綜述 [27] | 確立 DL 為主流 | — |
| 2017 | **Transformer** [33]；**GNN** 成熟 | Attention 取代 RNN；圖結構資料可學習 | 需要大量資料與算力 |
| 2018–2020 | BERT、GPT-3（預訓練語言模型） | 一個模型可做多種語言任務 | 知識過時、幻覺 |
| 2020 | **RAG** [35] | 回答時檢索外部知識 | 檢索流程固定 |
| 2022–2023 | ChatGPT、**LLM Agent**（ReAct [36]） | LLM 能推理並呼叫工具 | 不知道自己何時錯，高風險場景難信任 |
| **2026** | **本專題** | 見 §2 | |

### 1.2 DL 家族 × 資安應用

| DL 分支 | 適合的資料 | 資安代表研究 | 對 SOC 分級的適用性 |
|---|---|---|---|
| CNN | 影像、空間結構 | 惡意程式二進位轉影像分類 | 低：告警不是影像 |
| RNN／LSTM | 序列 | DeepLog [29]：log 序列異常偵測 | 中：適合偵測，不適合分級 |
| Autoencoder | 無標籤資料 | Kitsune [30]：IoT 網路入侵偵測 | 中：偵測層（產生告警） |
| Transformer（BERT） | 序列、文字 | LogBERT [31]、SecureBERT [34] | 中：log 理解、資安文字 |
| GNN | 圖（實體關係、溯源圖） | ShadeWatcher [32]：APT 調查 | 中高：事件內的實體關係（未來工作） |
| GAN | 生成 | 對抗樣本、資料增強 | 低 |
| **LLM + RAG + Agent** | 文字、知識、工具 | CORTEX [2]、AIDA [3]、TechniqueRAG [6] | **高：調查、整合、解釋** |
| （非 DL）**GBDT** | 表格特徵 | CGR [1]；表格資料樹模型仍優於 DL [28] | **高：GUIDE 為表格資料，分級主力** |

**脈絡重點**：DL 在資安的應用大多停在「**偵測層**」（產生告警：DeepLog、Kitsune、LogBERT）。SOC 的瓶頸卻在「**分級層**」（判斷告警是真是假）。分級需要知識、推理與解釋，這是 LLM 系列才具備的能力。

---

## 2. 定位：我的研究在哪一條 Success Path 上

### 2.1 選擇的 Success Path

```
DL ─► RNN/LSTM ─► Transformer ─► 預訓練語言模型 ─► LLM ─► LLM + RAG ─► LLM Agent ─► ★ 本專題 (2026) ─► 2028
                                                                                ▲
表格 ML（GBDT）─────────────────────────────────────────────────────────────────┘
```

**主線：Transformer → LLM → RAG → Agent**，搭配**表格 ML（GBDT）**做分級主力。

| 為什麼走這條 | 依據 |
|---|---|
| 分級需要攻擊鏈知識（ATT&CK）與推理，LLM + RAG 才能整合外部知識並解釋 | [35][6] |
| 調查需要主動查詢 log，Agent（Thought → Action → Observation）適合 | [36][2] |
| 但 LLM 單獨分級漏判 ≥ 40.4% [3]，且 GUIDE 欄位多為匿名 ID → 機率交給 GBDT | [3][28] |
| 為什麼不走 CNN／GAN | 告警資料不是影像，也不需要生成 |
| 為什麼不以 RNN／AE 為主 | 它們是偵測層技術，本專題處理偵測之後的分級 |

### 2.2 2026 → 2028 定位

| 時間 | 階段 | 內容 |
|---|---|---|
| 過去（2017–2023） | 偵測層 DL | DeepLog、Kitsune、LogBERT：把異常找出來 → 告警量爆炸 |
| 2024–2025 | 分級層 AI 出現 | CGR [1] 用 ML 分級；CORTEX [2]、AIDA [3] 用 LLM Agent，但漏判高、成本高 |
| **2026（本專題）** | **混合式分級 Agent** | GBDT 給機率 + ATT&CK RAG 給知識 + LLM Agent 蒐證與解釋 + 規則決定何時交給人 |
| 2027 | 部署與回饋 | 分析師回饋持續校準；加入 GNN 處理事件內實體關係 [32] |
| 2028 | 可信賴的 SOC Agent | 多 Agent 分工（偵測、調查、回應）；不確定性有統計保證 [39]；可稽核、可抵抗攻擊者操弄 [40] |

### 2.3 我可以用的潛在技術（Potential Techniques）

| 技術 | 來自哪個分支 | 用在哪個模組 | 狀態 |
|---|---|---|---|
| GBDT + SHAP [37] | 表格 ML | ⑤ 分級與解釋 | 核心 |
| RAG [35] | LLM | ⑥ ATT&CK 知識檢索 | 核心 |
| ReAct Agent [36] | LLM Agent | ③ Planner 蒐證迴圈 | 核心 |
| 機率校準 [38] | DL 可靠性 | ⑦ 證據融合前先校準 GBDT 機率 | 新增 |
| Conformal Prediction [39] | 不確定性量化 | ⑦ 預測集合 > 1 類就升級給人工 | 新增 |
| 資料與指令分離 [40] | LLM 安全 | ③⑥⑦ log 由攻擊者控制，只當資料 | 新增 |
| SecureBERT [34] | Transformer | ⑥ 資安文字向量（取代通用 embedding） | 選用 |
| GNN [32] | GNN | 事件內實體關係圖 | 未來工作 |

---

## 3. Article Summary Table（研究相關，14 篇）

> DIC3 已整理的 16 篇（[1]–[13]、[24]–[26]）見 DIC3 Related Work；本表為本次新增，依 DL 分支排列。

| # | 文獻 | DL 分支 | 問題 | 方法 | 主要發現 | 限制 | 與本專題的關係 |
|---|---|---|---|---|---|---|---|
| [27] | LeCun, Bengio, Hinton, *Nature* 2015 | 綜述 | DL 整體脈絡 | 回顧 CNN、RNN、表示學習 | DL 讓模型自動學習多層表示 | 2015 年前的觀點 | 脈絡定位 |
| [28] | Grinsztajn et al., NeurIPS 2022 | 表格 ML vs. DL | 表格資料該用 DL 嗎 | 45 個表格資料集基準比較 | 中型表格資料上樹模型仍優於 DL | 未含極大規模資料 | 支持 ⑤ 選 GBDT（D1） |
| [29] | Du et al.（DeepLog），CCS 2017 | RNN／LSTM | 系統 log 異常偵測 | LSTM 學習正常 log 序列，偏離即告警 | 可偵測異常並協助診斷 | 偵測層，不判斷 TP／FP | 說明 DL 多停在偵測層 |
| [30] | Mirsky et al.（Kitsune），NDSS 2018 | Autoencoder | IoT 網路即時入侵偵測 | 多個 autoencoder 集成、線上學習 | 可在低算力裝置上運作 | 誤報仍需人工判斷 | **AIoT 關聯**：IoT 告警進入 SOC 分級 |
| [31] | Guo et al.（LogBERT），IJCNN 2021 | Transformer | log 異常偵測 | 以 BERT 式自監督任務學習 log 序列 | 優於 RNN 類方法 | 只偵測，不解釋 | Transformer 取代 RNN 的例子 |
| [32] | Zeng et al.（ShadeWatcher），IEEE S&P 2022 | GNN | APT 調查告警太多 | 溯源圖 + GNN 推薦式分析 | 能從 audit log 找出威脅相關互動 | 需完整 audit log | 未來工作：事件內實體關係 |
| [33] | Vaswani et al., NeurIPS 2017 | Transformer | RNN 難平行化 | Self-attention | 成為 LLM 的基礎架構 | 計算量隨長度平方成長 | 路線的轉折點 |
| [34] | Aghaei et al.（SecureBERT），SecureComm 2022 | Transformer | 通用語言模型不懂資安用語 | 以資安文本訓練領域語言模型 | 資安任務表現優於通用模型 | 非生成式 | 選用：⑥ 資安文字向量 |
| [35] | Lewis et al.（RAG），NeurIPS 2020 | LLM + 檢索 | LLM 知識難更新、難追溯 | 生成時檢索外部文件 | 知識密集任務優於純參數模型，可附來源 | 檢索流程固定 | ⑥ ATT&CK 知識檢索 |
| [36] | Yao et al.（ReAct），ICLR 2023 | LLM Agent | 只推理易幻覺，只行動缺規劃 | 推理與工具呼叫交錯 | 降低幻覺、可解釋 | 停止時機由 LLM 決定 | ③ Planner；停止改由規則判斷（C1） |
| [37] | Lundberg & Lee（SHAP），NeurIPS 2017 | 可解釋 AI | 複雜模型難解釋 | Shapley value 特徵歸因 | 統一多種解釋方法，樹模型可快速計算 | 特徵相關時可能誤導 | ⑤ 每個分級附特徵貢獻 |
| [38] | Guo et al., ICML 2017 | DL 可靠性 | 深度模型機率過度自信 | 校準分析 + temperature scaling | 簡單後處理即可大幅改善校準 | 分布偏移時失效 | ⑦ 機率先校準再融合 |
| [39] | Angelopoulos & Bates, FnTML 2023 | 不確定性量化 | 機率沒有統計保證 | Conformal prediction 預測集合 | 涵蓋率 ≥ 1 − α，與模型無關 | 時間漂移需重新校準 | ⑦ 升級規則的理論依據（C3） |
| [40] | Greshake et al., AISec 2023 | LLM 安全 | LLM 應用讀入不可信內容 | Indirect prompt injection 實測 | 資料中的指令可操控 LLM 應用 | 防禦仍不成熟 | log 可能由攻擊者控制 → 規則不受 LLM 改寫 |

---

## 4. 放進期末報告的段落

![資訊圖表：從 Deep Learning 到可信賴的 SOC 分級 Agent](infographic.png)

### 4.1 Introduction（插入 DIC3 §2.5 之前）

**技術脈絡與定位。** 深度學習在資安的應用多集中於偵測層：以 LSTM [29]、autoencoder [30] 或 Transformer [31] 從 log 與網路流量中找出異常。這些方法讓告警更容易產生，卻也加重了 SOC 的分級負擔。分級需要攻擊鏈知識、主動調查與可解釋的判斷，這些能力直到 Transformer [33] 發展出的大型語言模型，結合檢索增強 [35] 與工具呼叫 Agent [36] 之後才具備。然而 LLM 單獨分級的漏判率仍高 [3]，而在表格資料上樹模型仍優於深度學習 [28]。因此本專題沿著 **Transformer → LLM → RAG → Agent** 的路線，並以 GBDT 作為分級機率的主力，定位在「偵測之後、人工之前」的分級層。

### 4.2 Related Work（新增 §3.0 技術脈絡，置於 DIC3 §3.1 之前）

**從偵測到分級。** DeepLog [29] 以 LSTM 學習正常的 log 序列；Kitsune [30] 以 autoencoder 集成在 IoT 裝置上即時偵測入侵；LogBERT [31] 以 Transformer 取代 RNN；ShadeWatcher [32] 在溯源圖上以 GNN 協助 APT 調查。這些研究都在回答「哪裡異常」，沒有回答「這個告警是不是真的攻擊」。在語言模型路線上，SecureBERT [34] 讓模型理解資安用語，RAG [35] 讓模型引用外部知識，ReAct [36] 讓模型交錯推理與工具呼叫，使 LLM 可以像分析師一樣調查。

**可信賴性。** 深度模型的機率常過度自信 [38]，conformal prediction [39] 則能提供有統計保證的預測集合；SHAP [37] 提供特徵層級解釋。另一方面，讀入外部資料的 LLM 應用可被資料中的指令操控 [40]，而 SOC 的 log 本身就可能由攻擊者控制。

**→ 本專題**：偵測層 DL 已成熟，分級層仍缺一個結合表格 ML、知識檢索與 LLM Agent，並能可靠判斷何時交給人的系統。

### 4.3 Proposed Scheme（更新 DIC3 的 ①–⑧ 流程）

```
[偵測層：DeepLog / Kitsune / EDR 等產生告警]  ← 不是本專題範圍
   │
① 事件輸入（GUIDE / ExCyTIn）
   │
③ Planner（ReAct Agent）── 查詢 log ──► Observation
   │      ▲                              │
   │      └── IsSufficient(E)? 否 ◄───────┘   （規則判斷，不交給 LLM）
   │ 是／預算用完
⑤ GBDT 分級 ──► 校準後 p(TP/BP/FP) + SHAP
⑥ ATT&CK RAG ──► Technique / Tactic + 規則 R1–R5
   │
⑦ 證據融合與升級
   ├─ Conformal 預測集合 C(x)：|C(x)| > 1 → 升級
   └─ ML–LLM 衝突、觸發 R1–R5、證據不足 → 升級
   │
⑧ 報告：證據鏈 + SHAP + ATT&CK 來源 + 升級原因 → 分析師回饋
```

**相對 DIC3 版本的三項更新：**

1. **定位清楚**：明確區分偵測層（DL 已成熟）與分級層（本專題），說明為何不以 CNN／RNN／AE 為主。
2. **升級有理論依據**：GBDT 機率先校準 [38]，再以 conformal 預測集合 [39] 決定是否升級；α 對應可接受的 TP 漏判率，讓 D6 的取捨有依據。
3. **抗操弄**：log 與檢索內容只當資料、不當指令 [40]；R1–R5 與升級規則在 LLM 之外執行。

**新增實驗 E6**：比較固定門檻 τ、校準後 τ、conformal 預測集合三種升級策略，報告 TP 漏判率、人工升級率與實際涵蓋率。

---

## 5. Geoffrey Hinton（AI 教父）vs. 黃仁勳

| | Geoffrey Hinton（AI 教父，2018 Turing Award、2024 Nobel 物理獎） | 黃仁勳（Jensen Huang，NVIDIA 創辦人） |
|---|---|---|
| 貢獻 | 演算法：Backpropagation（1986）、DBN（2006）、AlexNet（2012，與學生 Krizhevsky、Sutskever） | 算力：GPU 與 CUDA，讓大規模 DL 訓練可行（AlexNet 即以 GPU 訓練） |
| 對 AI 的看法 | 2023 年離開 Google，公開警告 AI 風險 | 推動 AI 基礎建設與普及 |
| 與本專題的關係 | 「能力之外要可信」→ 升級規則、證據鏈、抗操弄 | 算力讓 LLM Agent 可用，但成本仍要考量 → GBDT 為主力、E5 成本評估 |

> 一句話：**Hinton 讓 AI 學得會，黃仁勳讓 AI 跑得動；本專題處理下一步：讓 AI 在高風險場景中被信任。**

---

## References

**本文引用的 DIC3 文獻**

- [1] S. Freitas, J. Kalajdjieski, A. Gharib, and R. McCann, "AI-driven guided response for security operation centers with Microsoft Copilot for Security," arXiv:2407.09017, 2024.
- [2] B. Wei, Y. S. Tay, H. Liu, J. Pan, K. Luo, Z. Zhu, and C. Jordan, "CORTEX: Collaborative LLM agents for high-stakes alert triage," arXiv:2510.00311, 2025.
- [3] S. A. Tsegai, A. Kantchelian, D. Yao, and P. Gao, "From investigation failures to reliable SOC agents: Understanding and improving LLM-based alert triage," arXiv:2610.10608, 2026.
- [6] A. Lekssays, U. Shukla, H. T. Sencar, and M. R. Parvez, "TechniqueRAG: Retrieval augmented generation for adversarial technique annotation in cyber threat intelligence text," in *Findings of ACL*, 2025.

**DIC5 新增文獻**

- [27] Y. LeCun, Y. Bengio, and G. Hinton, "Deep learning," *Nature*, vol. 521, pp. 436–444, 2015.
- [28] L. Grinsztajn, E. Oyallon, and G. Varoquaux, "Why do tree-based models still outperform deep learning on typical tabular data?" in *Proc. NeurIPS Datasets and Benchmarks Track*, 2022.
- [29] M. Du, F. Li, G. Zheng, and V. Srikumar, "DeepLog: Anomaly detection and diagnosis from system logs through deep learning," in *Proc. ACM CCS*, 2017.
- [30] Y. Mirsky, T. Doitshman, Y. Elovici, and A. Shabtai, "Kitsune: An ensemble of autoencoders for online network intrusion detection," in *Proc. NDSS*, 2018.
- [31] H. Guo, S. Yuan, and X. Wu, "LogBERT: Log anomaly detection via BERT," in *Proc. IJCNN*, 2021.
- [32] J. Zeng *et al.*, "ShadeWatcher: Recommendation-guided cyber threat analysis using system audit records," in *Proc. IEEE S&P*, 2022.
- [33] A. Vaswani *et al.*, "Attention is all you need," in *Proc. NeurIPS*, 2017.
- [34] E. Aghaei, X. Niu, W. Shadid, and E. Al-Shaer, "SecureBERT: A domain-specific language model for cybersecurity," in *Proc. SecureComm*, 2022.
- [35] P. Lewis *et al.*, "Retrieval-augmented generation for knowledge-intensive NLP tasks," in *Proc. NeurIPS*, 2020.
- [36] S. Yao *et al.*, "ReAct: Synergizing reasoning and acting in language models," in *Proc. ICLR*, 2023.
- [37] S. M. Lundberg and S.-I. Lee, "A unified approach to interpreting model predictions," in *Proc. NeurIPS*, 2017.
- [38] C. Guo, G. Pleiss, Y. Sun, and K. Q. Weinberger, "On calibration of modern neural networks," in *Proc. ICML*, 2017.
- [39] A. N. Angelopoulos and S. Bates, "Conformal prediction: A gentle introduction," *Foundations and Trends in Machine Learning*, vol. 16, no. 4, 2023.
- [40] K. Greshake *et al.*, "Not what you've signed up for: Compromising real-world LLM-integrated applications with indirect prompt injection," in *Proc. ACM AISec Workshop*, 2023.
