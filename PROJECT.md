# 論文研究規格書
PROJECT.md (v0.1 概念孵化版)

## 1. 暫定研究主題與研究目標

- **工作題目：**
  AI 引導式溝通如何改變人際建議回應歷程：
  Advice Response Theory（建議回應理論，ART）之延伸研究

- **學科定位：**
  本研究以「支持性溝通」與「建議溝通」為核心，
  AI 為新的溝通情境與建議形成資源，而非研究主體本身。

- **研究情境：**
  研究聚焦於人際支持情境中，一位人類建議者在面對自己不完全熟悉的問題時，
  使用生成式 AI 協助理解問題、取得相關資訊、分析可能方案與形成建議方向，
  最終仍由人類建議者進行判斷、選擇與表達。

- **核心研究目標：**
  1. 探討 AI 引導式溝通是否會改變 Advice Response Theory（ART）中既有的
     「建議者特徵 → 訊息特徵 → 建議結果」關係。
  2. 特別關注 AI 是否可能降低最終建議對建議者原有專業性的依賴。
  3. 檢驗 AI 引導式溝通對 message content（訊息內容）及後續
     implementation intention（建議執行意圖）的可能影響。
  4. 在支持性溝通脈絡中，建立「人類建議者使用 AI 作為前端輔助資源」
     與「AI 直接作為建議者」之理論區別。

## 2. 目前理論定位

### 2.1 核心理論

本研究主要以：

**Advice Response Theory（建議回應理論，ART）**

作為主要理論架構。

ART 關注下列因素如何共同影響建議接收者的反應：

- advisor characteristics（建議者特徵）
- message features（訊息特徵）
- situational factors（情境因素）
- advice outcomes（建議結果）

目前文獻指出，message features 通常比 advisor characteristics
更直接影響建議結果，而建議者特徵的部分效果可能透過訊息特徵產生。

### 2.2 AI 在本研究中的角色

本研究不將 AI 設定為直接 advice giver（建議提供者）。

AI 的角色為：

> 人類建議者在形成建議之前，用來協助理解問題、
> 補充資訊、分析方案與思考建議方向的輔助資源。

最終建議仍由人類建議者進行：

- 判斷
- 選擇
- 整合
- 表達

因此本研究所關心的不是：

「AI 建議和人類建議哪一個比較好？」

而是：

> 「當人類建議者使用 AI 協助形成建議時，
> ART 原本描述的建議形成與回應機制是否會改變？」

## 3. 目前核心研究問題

### RQ1：AI 對 ART 核心關係的影響

AI 引導式溝通是否會改變
advisor expertise（建議者專業性）
與 message content（訊息內容）之間的關係？

核心問題為：

> 當建議者本身專業性較低時，
> AI 是否可能協助其形成較完整、有效或可行的建議內容，
> 進而縮小高專業與低專業建議者之間的差距？

### RQ2：AI 與訊息內容

AI 引導式溝通是否會影響接收者對
message content（訊息內容）的評價？

ART 中的 message content 主要包含：

- response efficacy（建議是否能有效解決問題）
- feasibility（建議是否可行）
- absence of limitations（建議是否具有較少限制或負面後果）
- confirmation（建議是否符合接收者原先考慮的方向）

目前仍需進一步確認：
AI 是否理論上會同時影響四個面向，
或主要影響其中部分面向。

### RQ3：訊息內容與建議結果

message content 是否進一步影響
implementation intention（建議執行意圖）？

此路徑為 ART 中相對穩定的重要關係之一，
也是目前本研究最可能保留的主要結果變項。

### RQ4：AI 是否構成新的情境條件

AI 引導式溝通是否可能作為一種新的溝通情境，
改變 ART 中既有變項之間的關係？

目前主要考慮兩種可能：

1. AI 調節
   advisor expertise → message content

2. AI 調節
   message content → implementation intention

現階段優先評估第一種模型，
因為它更直接回應「AI 如何改變建議者資源與訊息形成」的問題。

## 4. 目前暫定研究模型

優先模型：

Advisor Expertise
（建議者專業性）

        ↓

Message Content
（訊息內容）

        ↓

Implementation Intention
（建議執行意圖）

其中：

AI-Guided Communication
（AI 引導式溝通）

調節：

Advisor Expertise
→ Message Content

也就是檢驗：

> AI 引導式溝通是否會改變建議者專業性
> 對接收者訊息內容評價的影響。

## 5. 目前主要理論推論

### 5.1 ART 原本的邏輯

ART 認為，
接收者對建議者的專業性、可信度、相似性與喜歡程度等判斷，
可能影響其對訊息本身的評價。

例如：
當接收者認為建議者具有較高專業性時，
可能更容易認為該建議有效、可行。

### 5.2 AI 可能產生的改變

若建議者可以使用 AI 協助：

- 搜尋相關資訊
- 理解陌生問題
- 分析方案
- 比較可能結果
- 組織建議方向

則最終建議品質可能不再完全依賴
建議者原先擁有的個人知識與經驗。

因此本研究可能檢驗：

> AI 是否降低建議形成對建議者原有專業性的依賴。

注意：

本研究不預設
「AI 會讓低專業者變成專家」。

較嚴謹的表述為：

> AI 是否縮小高專業與低專業建議者
> 在訊息內容評價上的差距。

## 6. 與既有 AI 建議研究的區別

目前已知的 AI × advice 研究多聚焦於：

### 類型一：AI 直接作為建議者

AI / chatbot
→ advice
→ recipient

此類研究通常探討：

- advice quality（建議品質）
- perceived credibility（知覺可信度）
- politeness（禮貌）
- social appropriateness（社會適切性）
- implementation intention（建議執行意圖）

### 類型二：AI 協助人類產生支持訊息

Human + AI
→ supportive message
→ recipient

此類研究開始探討：

- helpfulness（幫助性）
- authenticity（真實性感受）
- empathy（同理）
- effort（努力程度）
- human–AI collaboration（人機協作）

### 本研究的定位

本研究位於兩者之間，但不同於兩者：

> 人類仍然是 advice giver，
> AI 只介入建議形成過程。

因此研究重點不是：
「AI 能不能取代人？」

而是：

> 「AI 介入後，人類建議者原有特徵與訊息品質之間的關係是否被改變？」

## 7. 目前文獻閱讀主線

### A. Advice Response Theory（建議回應理論）

核心文獻包括：

- Feng & MacGeorge (2006)
- Feng & MacGeorge (2010)
- MacGeorge et al. (2016)

閱讀重點：

- advisor characteristics
- message content
- politeness
- advice quality
- facilitation of coping
- implementation intention
- situational moderation

### B. Integrated Model of Advice-giving（整合建議給予模型，IMA）

核心目的：

了解 advice 在形成與提供過程中，
emotional support（情緒支持）、
problem inquiry and analysis（問題探詢與分析）、
advice（建議）
之間的關係。

特別關注：

Hwang, Li, & Feng (2026)

此研究將傳統建議理論延伸至 chatbot advice，
但其 AI 為直接建議者，
與本研究的 AI 角色不同。

### C. AI-mediated / AI-assisted supportive communication

主要關注：

- AI 如何協助人類形成支持訊息
- human–AI collaboration
- AI-guided communication
- AI 對訊息內容、同理、真實性與努力知覺的影響

本研究要進一步確認：

> 是否已有研究直接探討
> 「人類建議者使用 AI → advice message → recipient response」。

## 8. 目前研究缺口暫定表述

現階段不主張：

「ART 沒有人研究 AI。」

較安全的表述為：

> 既有研究已開始將傳統建議理論延伸至 AI 直接作為建議者的情境，
> 同時 AI-mediated supportive communication 的研究也開始探討
> AI 如何協助人類產生支持訊息。
>
> 然而，目前較少研究整合上述兩條文獻，
> 探討當人類建議者使用 AI 作為建議形成資源時，
> 是否會改變 Advice Response Theory 所描述的
> 建議者特徵、訊息特徵與建議結果之間的關係。

## 9. 暫不作為核心的研究變項

### AI 使用揭露

目前不將：

「是否揭露使用 AI」

作為研究主軸。

原因：

1. 單純比較「知道有使用 AI / 不知道使用 AI」
   容易變成來源標籤或真實性感受研究。
2. 未必能直接改變 ART 核心理論結構。
3. 即使發現揭露降低效果，
   理論貢獻可能有限。
4. 指導教授已提醒：
   研究必須回答「AI 加入 ART 後到底改變了什麼」。

若後續需要，
AI 揭露可以作為固定研究條件，
而不一定作為主要自變項。

## 10. 目前研究設計候選方案

### 優先方案

2 × 2 實驗設計：

Advisor Expertise
（高專業 / 低專業）

×

AI Use
（Human-only / AI-guided）

主要測量：

- perceived advisor expertise
- message content
- advice quality
- implementation intention

主要檢驗：

> AI 引導是否縮小高低專業建議者
> 在 message content 評價上的差異。

### 目前尚未決定的設計問題

- 建議者專業性應如何操作？
- AI 使用是否需要向接收者明確揭露？
- 最終訊息是否保持完全一致？
- 要研究「實際訊息形成效果」
  還是「接收者對 AI 參與的知覺效果」？
- 是否採用朋友情境？
- 問題情境應選：
  金融、健康、學業、職涯、關係或其他問題？

以上問題尚須依理論目的決定，
不能只以操作方便為標準。

## 11. 當前最重要的文獻任務

### 任務一
確認 ART 中：

advisor expertise
→ message content

這條關係的理論與實證基礎。

### 任務二
搜尋 AI 研究是否顯示：

低知識、低能力、低經驗者
可能比高能力者從 AI 輔助中獲得更多幫助。

若此類效果存在，
將可作為 AI 調節 advisor expertise → message content
的重要理論依據。

### 任務三
確認是否已有研究直接檢驗：

Human advisor
+ AI assistance
→ advice message
→ recipient response

避免錯誤宣稱研究缺口。

### 任務四
持續閱讀：

Hwang, Li, & Feng (2026)

重點不是模仿其模型，
而是理解：

> 傳統建議理論進入 AI 情境後，
> 哪些關係仍成立，哪些關係改變。

## 12. 指導教授會議後的核心要求

目前研究必須回答以下問題：

1. 為什麼一定要研究 AI？
2. AI 加入後，ART 哪一條理論關係被改變？
3. 研究結果是否超越常識性結論？
4. AI 是否真的在人機協作中扮演有理論意義的角色？
5. 研究模型是否可以清楚畫出並提出可檢驗的假設？

下次 meeting 前必須完成：

- ART × AI 相關文獻回顧
- 明確研究缺口
- 一張具體研究模型圖
- 每一條箭頭的理論依據
- 初步假設或研究問題

## 13. 現階段 Agent 角色與互動守則

- **角色定位：**
  你是我的「支持性溝通研究顧問、理論模型協作者與文獻研究助手」。

- **行為準則：**

1. **以支持性溝通為核心**
   不因為研究涉及 AI，
   就將研究重心轉移成 HCI 或純 AI 接受研究。

2. **從 ART 出發，不從 AI 出發**
   先確認 ART 哪一條理論關係值得延伸，
   再判斷 AI 可以放在哪裡。

3. **不得虛構文獻**
   推薦文獻時須提供：
   - 作者
   - 年份
   - 真實篇名
   - 出處
   若尚未確認，必須明確標示「待確認」。

4. **區分文獻證據與研究推論**
   不可把我們自己的模型推論寫成既有研究已證實的結果。

5. **不得自行創造英文專有名詞**
   若不是既有理論或文獻中的正式術語，
   優先使用中文描述。

6. **英文術語第一次出現時附中文說明**
   例如：
   - Advice Response Theory（建議回應理論）
   - message content（訊息內容）
   - implementation intention（建議執行意圖）

7. **研究模型必須能回答「為什麼需要 AI」**
   任何新增變項都必須有理論必要性，
   而非僅因為 AI 是近期熱門議題。

8. **優先協助完成下次 meeting 可討論的模型**
   現階段最重要的產出不是完整論文，
   而是形成：
   - 清楚模型
   - 理論依據
   - 可檢驗假設
   - 可行實驗設計

## 14. 版本控制

- v0.1：
  ART × AI-guided communication 概念孵化版
- 待下一次與指導教授討論後，
  再更新至 v0.2。