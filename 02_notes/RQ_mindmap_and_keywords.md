# 核心研究問題概念心智圖與多維度關鍵字群

- **文件定位：** 論文研究筆記 (02_notes)
- **關聯規格：** 參照 [`PROJECT.md`](../PROJECT.md) (v0.1 概念孵化版)
- **建立日期：** 2026-09-17
- **學科定位：** 支持性溝通（Supportive Communication）× 建議回應理論（Advice Response Theory, ART）

---

## 一、三大核心研究問題（RQs）之理論機制解析

本研究將 AI 定位為「人類建議者在形成建議前之認知與資訊輔助資源（front-end cognitive resource）」，而非「獨立建議代理人（direct advice giver）」。三大核心問題之理論內涵與變項關係如下：

### RQ1：建議者特徵 × AI 介入（專業依賴之補償效應）
- **核心問題：** AI 引導式溝通是否會改變 Advisor Expertise（建議者專業性）與 Message Content（訊息內容）之間的關係？
- **理論推論：**
  - 傳統 ART 邏輯中，建議者的專業度是影響建議品質與接收者評價的關鍵前置因素。
  - 當低專業建議者獲得生成式 AI 協助進行資訊檢索、方案比較與架構梳理時，其產出建議的品質有望獲得顯著提升；反之，高專業者本身已具備領域知識，AI 的邊際效益相對有限。
  - **研究預期（待驗證假設）：** AI 引導式溝通將產生「補償效應（compensatory effect / equalizing effect）」，進而縮小高專業與低專業建議者在訊息內容評價上的差距。

### RQ2：AI 介入 × 訊息內容四面向（評價的非均質影響）
- **核心問題：** AI 引導式溝通如何影響接收者對 Message Content（訊息內容）各維度的具體評價？
- **理論維度拆解：**
  - **Response Efficacy（問題解決效能）：** 建議方案能否有效化解困境。預期 AI 能提供邏輯完整的處方，具有正面提升效果。
  - **Feasibility（執行可行性）：** 建議是否具備清晰可行的實施步驟。預期 AI 有助於細化行動清單。
  - **Absence of Limitations（缺乏負面限制與後遺症）：** 建議是否考慮了潛在風險或代價。此面向高度考驗 AI 是否具備充足的語境敏銳度（contextual awareness）。
  - **Confirmation（既有認知相符度）：** 建議是否符合接收者原先思索的方向。AI 提供的新穎視角可能挑戰原有設想，其對此維度的效應需特別檢驗。

### RQ3：訊息內容 → 建議結果（行動轉化之理論韌性）
- **核心問題：** 訊息內容（四面向）是否能有效轉化為接收者的 Implementation Intention（建議執行意圖）？
- **理論定位：**
  - 此路徑為 ART 原架構中最穩固的核心路徑（Message Features → Advice Outcomes）。
  - 本研究檢驗在人機協同建議情境下，該傳統路徑是否依然成立，確認由 AI 輔助所增強的訊息品質是否具備實質推動行為意向的說服力。

---

## 二、研究概念心智圖 (Concept Mind Map)

```mermaid
flowchart TD
    %% 階段一：前置條件與情境變項（並排）
    AE["<b>Advisor Expertise (建議者專業性)</b><br/>• 高專業 (High Expertise)<br/>• 低專業 (Low Expertise)"]
    AI["<b>AI-Guided Communication (情境介入)</b><br/>• AI 引導式建議 (AI-Assisted)<br/>• 純人類建議 (Human-Only)"]

    %% 階段一至階段二連接（RQ1 調節節點）
    RQ1{"<b>RQ1：專業補償檢驗 (Moderation)</b><br/>AI 介入是否縮小高低專業在訊息品質上的差距？"}

    %% 階段二：訊息內容評價導引節點（實體節點，防止任何線條穿過文字）
    S2_Title["<b>【階段二：RQ2 訊息內容評價 (Message Content)】</b>"]

    %% 四個維度平行展開
    RE["<b>Response Efficacy</b><br/>問題解決效能"]
    FEAS["<b>Feasibility</b><br/>執行可行性"]
    AOL["<b>Absence of Limitations</b><br/>缺乏負面限制"]
    CONF["<b>Confirmation</b><br/>符合原先預期"]

    %% 階段三：建議結果導引節點（實體節點，防止線條穿透）
    S3_Title["<b>【階段三：RQ3 建議結果 (Advice Outcome)】</b>"]

    %% 終端結果變項
    II["<b>Implementation Intention (建議執行意圖)</b><br/>接收者對建議的採納承諾與具體執行意向"]

    %% 理論依據面板（獨立於底部，無跨層連線）
    Theories["<b>【理論依據 Theoretical Foundations】</b><br/>Advice Response Theory (ART) ｜ Integrated Model of Advice-giving (IMA) ｜ AI-Mediated Communication (AMC)"]

    %% 純淨無交叉的單向連線路徑
    AE --> RQ1
    AI --> RQ1

    RQ1 --> S2_Title

    S2_Title --> RE
    S2_Title --> FEAS
    S2_Title --> AOL
    S2_Title --> CONF

    RE --> S3_Title
    FEAS --> S3_Title
    AOL --> S3_Title
    CONF --> S3_Title

    S3_Title --> II

    %% 節點外觀樣式
    style AE fill:#f9f9f9,stroke:#666,stroke-width:1px
    style AI fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style RQ1 fill:#fff8e1,stroke:#fbc02d,stroke-width:2px
    style S2_Title fill:#ffe0b2,stroke:#f57c00,stroke-width:2px
    style RE fill:#fff3e0,stroke:#f57c00,stroke-width:1px
    style FEAS fill:#fff3e0,stroke:#f57c00,stroke-width:1px
    style AOL fill:#fff3e0,stroke:#f57c00,stroke-width:1px
    style CONF fill:#fff3e0,stroke:#f57c00,stroke-width:1px
    style S3_Title fill:#c8e6c9,stroke:#388e3c,stroke-width:2px
    style II fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style Theories fill:#fafafa,stroke:#bbb,stroke-dasharray: 5 5
```

---

## 三、多維度中英文關鍵字群 (Multidimensional Keywords Taxonomy)

本研究關鍵字體系遵循傳播學標準術語，嚴格區分「現有文獻既有名詞」與「本研究推論變項」：

### 維度 1：核心理論與支持性溝通（Theoretical Foundations）
- **Advice Response Theory（建議回應理論，ART）**
- **Integrated Model of Advice-giving（整合建議給予模型，IMA）**
- **Supportive Communication（支持性溝通）**
- **Interpersonal Advice Giving（人際建議給予）**
- **Advice Recipient Evaluation（建議接收者評價）**
- **Dual-Process Theory of Supportive Message Outcomes（支持性訊息結果雙歷程理論）**

### 維度 2：建議者特徵與來源認知（Advisor Characteristics & Antecedents）
- **Advisor Expertise（建議者專業性 / 建議者專長）**
- **Source Credibility（來源可信度）**
- **Perceived Competence（知覺能力）**
- **Knowledge Asymmetry（知識不對稱）**
- **Advisor Trustworthiness（建議者可信賴度）**
- **Lay Advisor vs. Expert Advisor（非專業建議者 vs. 專家建議者）**

### 維度 3：AI 介入形式與人機協同（AI Assistance & Mediated Communication）
- **AI-Guided Communication（AI 引導式溝通）**
- **AI-Assisted Communication（AI 輔助溝通）**
- **AI-Augmented Advice Giving（AI 增強建議給予）**
- **Human-in-the-Loop Advice Generation（人機協同建議生成）**
- **AI-Mediated Communication（AI 中介傳播，AMC）**
- **Generative AI as Front-End Resource（生成式 AI 作為前端輔助資源）**
- *(對照/排除詞)*: **Direct Chatbot Advice（聊天機器人直接建議）**、**Fully Automated Advice（全自動化建議）**

### 維度 4：訊息內容特徵（Message Features & Content Dimensions）
- **Message Content（訊息內容）**
- **Response Efficacy（解決問題效能 / 對策效能）**
- **Feasibility（執行可行性）**
- **Absence of Limitations（缺乏負面限制與代價）**
- **Confirmation（既有認知相符度 / 方案印證）**
- **Advice Quality（建議品質）**
- **Message Elaboration（訊息詳盡程度）**
- *(輔助/控制面向)*: **Politeness / Face-Threat Mitigation（禮貌 / 面子威脅緩解）**

### 維度 5：建議結果與行為意向（Advice Outcomes & Behavioral Intentions）
- **Implementation Intention（建議執行意圖）**
- **Advice Adoption（建議採納）**
- **Advice Acceptance（建議接受度）**
- **Facilitation of Coping（促進因應 / 促進問題解決）**
- **Decision Confidence（決策信心）**
- **Perceived Helpfulness（知覺幫助性）**

### 維度 6：調節機制與理論效應（Mechanisms & Moderation Dynamics）
- **Compensatory Effect（補償效應）**
- **Equalizing Effect（均衡效應 / 落差縮減效應）**
- **Performance Gap Reduction（能力/品質差距縮小）**
- **Skill Augmentation vs. Substitution（技能增強 vs. 替代）**

---

## 四、學術資料庫實用檢索式（Search Strings for Literature Review）

以下提供可在 Web of Science (SSCI)、Scopus、Communication & Mass Media Complete (CMMC) 或 Google Scholar 直接使用的布林檢索式：

### 檢索組 1：確認 ART 基準關係（Advisor Expertise → Message Content）
> `("Advice Response Theory" OR "advice response" OR "advice giving") AND ("expertise" OR "advisor characteristics" OR "source credibility") AND ("message content" OR "response efficacy" OR "feasibility")`

### 檢索組 2：搜尋 AI 的「能力補償/落差縮小效應」（Compensatory Effect for Novices）
> `("artificial intelligence" OR "generative AI" OR "ChatGPT" OR "large language models") AND ("expertise" OR "novice" OR "skill gap" OR "low-ability") AND ("compensatory" OR "equalizing" OR "performance" OR "gap reduction")`

### 檢索組 3：檢驗人機協作建議缺口（Human + AI Advice to Recipient）
> `("AI-mediated communication" OR "AI-assisted" OR "human-AI collaboration") AND ("supportive communication" OR "interpersonal advice" OR "counseling" OR "peer support") AND ("recipient" OR "message quality" OR "implementation intention")`
