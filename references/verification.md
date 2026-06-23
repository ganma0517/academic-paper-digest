# 參考文獻查證與期刊等級查詢

逐筆查證每一筆 reference 的真實性，並查期刊 JCR 分區與 SSCI/SCI 收錄。目的是抓出捏造、張冠李戴或格式錯誤到無法辨識的引用。

## 頭號幻覺：張冠李戴（作者錯置）

最難察覺的引用問題不是整筆捏造，而是**標題/期刊都對，作者卻被換成該領域更有名的人**。
（真實案例：一篇《中華傳播學刊》No.39 的假訊息論文，真正作者是鄭宇君，常被誤標成林照真。）
所以判 **✅ 已驗證必須逐欄比對、尤其作者**；只比對標題就標 ✅ 不算數。書目一律從 PDF 或工具回傳謄寫，不從記憶補。

## 先用 `verify_refs.py` 批次查證

把 references 整理成 JSON 陣列丟給確定性腳本，讓張冠李戴與假 DOI 自動現形：

```bash
python3 scripts/verify_refs.py refs.json    # 每筆: {id,authors,year,title,journal,doi}
```

它連 Crossref / doi.org 取回**權威 metadata** 並判讀：`VERIFIED`（可標 ✅，從 `authoritative` 謄寫）、
`AUTHOR_MISMATCH`（英文自動抓到作者不符→改用權威作者、標 ❓）、`AUTHOR_UNKNOWN`（中文華藝無作者 metadata
→必用 firecrawl/WebFetch 抓文章頁讀真實作者）、`DOI_INVALID`（疑似捏造）、`NOT_FOUND`（走人工分支）。
寫出 `<refs>.verified.json`；正式書目只從其 `authoritative` 欄謄寫。退出碼 0=全 VERIFIED／3=有需人工／2=有假 DOI。
腳本擅長英文有 DOI 論文；中文期刊、專書、無 DOI 者改走下方人工流程，原則仍是「抓到原始頁面後逐欄謄寫」。

> ⚠ **沒有 DOI 先補 DOI 再跑腳本**。query 模式（無 DOI）對通用標題（如 "Strategic Ambiguity"、"Casino Capitalism"）
> 可能命中同名不同作者的著作而誤報 `AUTHOR_MISMATCH`／`YEAR_MISMATCH`。**結案規則**：這類 mismatch 不准直接判成
> 「腳本誤判、原稿沒錯」放行——要找出真實 DOI 填回 refs.json **重跑得到 VERIFIED 才算結案**；找不到 DOI 就維持 ❓，不得標 ✅。
> 論文 references 多半已附 DOI，請優先填入。

## 三條硬規則（防止查證被自己編出來）

查證表的 ✅ 是模型自己打的字，「真查過」與「假裝查過」外觀無法區分。所以：

1. **根本天花板**：只要報告由模型生成，沒有機制能保證零幻覺；本流程是提高造假成本、讓未確認的現形，不是擔保正確。**查證結果最終仍須使用者自行覆核。**
2. **✅ 必附可複查證據，否則標 ❓**：每筆 ✅ 在「來源」欄要放可點開的 DOI/URL（英文另附 verify_refs.py verdict）。寫不出可複查證據（只寫「可查」「目錄有」）的，一律標 ❓。
3. **工具失效→未完成查證，不補表**：firecrawl/Crossref/WebFetch 失敗時標「未完成查證」並誠實告知，**絕不為了填滿查證欄而生 ✅**。揭露分母，不可寫「全數查證、零捏造」這類保證語。

## 查證工具優先序

1. **`firecrawl_search`**（主要）：query 用「論文標題 + 第一作者姓氏 + 年份」。標題夠獨特時可只搜標題。比對回傳的標題、作者、期刊、年份、DOI。
2. **Scholar Gateway `mcp__claude_ai_Scholar_Gateway__semanticSearch`**（輔助）：firecrawl 命中模糊或結果雜訊多時，用語意搜尋交叉確認。
3. **Crossref**（精確核對 DOI）：必要時用 `firecrawl_scrape` 或 `WebFetch` 抓
   `https://api.crossref.org/works?query.bibliographic=<標題+作者>&rows=3`
   回傳 JSON 內的 `title` / `author` / `container-title` / `DOI` / `published` 可逐欄比對。已知 DOI 時直接抓 `https://api.crossref.org/works/<DOI>` 最可靠。

查證完一輪 firecrawl 搜尋後，可呼叫 `firecrawl_search_feedback`（附 search id）回饋以退還 credit。

## 判定規則（查證狀態）

對每筆引用，比對「標題 / 第一作者 / 年份 / 期刊」四項：

- **✅ 已驗證**：四項一致（或標題+作者+年份一致且 DOI 可解析到同一篇）。
- **❓ 存疑**：部分一致——例如標題命中但年份/卷期/頁碼對不上、作者順序或姓名有出入、期刊名不符、或為 preprint 尚未正式發表。註明哪一項對不上。
- **❌ 查無**：多方搜尋皆找不到對應文獻，或命中的是明顯不同的論文。**明確提示這可能是 AI 幻覺引用或嚴重錯誤**，建議使用者人工核對。
- **未完成查證**：網路失敗、rate limit、或時間不足而未查。**不可標成已驗證**——讓使用者知道哪些還沒查。

判定要保守：寧可標 ❓ 也不要把沒把握的當 ✅。每筆在報告「來源」欄附上查證命中的連結或 DOI。

## 內文引用頁數

從 PDF 內文找該文獻的 in-text citation（如 `(Breen et al., 2021)`）出現的頁碼，填入「內文引用頁」。同一文獻多處引用時列主要出現處（理論/方法段優先）。找不到明確頁碼時標「—」。

## JCR 分區與 SSCI/SCI 收錄

對每筆引用的**期刊**查詢：

1. 用 `firecrawl_search` 搜「`<期刊全名>` JCR quartile SSCI SCI Web of Science」。
2. 交叉比對至少兩個來源（如 Clarivate/JCR 頁面、期刊官網、學術指標站）判定：
   - **JCR 分區**：Q1 / Q2 / Q3 / Q4（註明依據的領域 category，跨領域期刊分區可能不同）。
   - **收錄狀態**：SSCI（社科）/ SCIE（科學）/ ESCI / 未收錄。
3. 查不到可靠資料 → 標「無法取得」，不要臆測。
4. JCR 分區逐年變動——在報告「備註」提醒分區為近年資料、僅供參考。

書籍、書章、會議論文、預印本通常無 JCR 分區，JCR/收錄欄標「N/A（非期刊）」。

## 效率建議

- 參考文獻 > 30 筆時，先查證**理論建構與研究方法所依賴的核心引用**（這些最影響論文可信度），其餘可批次標「未逐筆查證」並明確告知使用者，不要假裝全查過。
- 同一期刊重複出現時，JCR/收錄結果可重用，不必重查。
