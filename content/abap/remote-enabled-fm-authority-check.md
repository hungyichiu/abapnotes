---
title: 遠端啟用的 Z 函數有沒有 AUTHORITY-CHECK？從 12 月 Patch Day 的 ABAP 漏洞說起
tags: [ABAP, security, RFC, code-review]
created: 2026-12-16
status: evergreen
area: public
publish: true
description: SAP 2026 年 12 月 Patch Day，ABAP 平台有三則 Security Note 是缺授權檢查。S_RFC 只管能不能呼叫函數，不管能看哪些資料；怎麼判斷你的遠端啟用 Z 函數有沒有做 AUTHORITY-CHECK，附盤點方法和速查表。
keywords: [AUTHORITY-CHECK, RFC, Remote-Enabled Function Module, S_RFC, SAP Security Patch Day, Missing Authorization Check, TFDIR]
source:
  - "[[DG-遠端啟用Z函數的AUTHORITY-CHECK]]"
---

遠端啟用（Remote-Enabled）的 Z 函數，通過 S_RFC 之後，裡面如果沒有 AUTHORITY-CHECK，呼叫的人就拿得到函數查得到的所有資料。

SAP 2026 年 12 月的 Security Patch Day，ABAP 平台有三則 Note 都是同一類：缺授權檢查。標準程式會漏，自己寫的 Z 函數更值得盤一次。

**English summary**

S_RFC decides whether a user may call a function module, not which data they get back. Three ABAP platform notes in SAP's December 2026 Patch Day were missing authorization checks. To review your own Z function modules:

1. List them: table `TFDIR`, `FUNCNAME` like `Z*` or `Y*`, `FMODE = 'R'`. If your system has other remote-enabled values, check the `FMODE` domain in SE11 and add them.
2. Scan the function groups, includes too, for `AUTHORITY-CHECK` (report `RS_ABAP_SOURCE_SCAN`).
3. For those without one, start with the ones that write data or read prices, customers or HR data.
4. Find out who calls them. UCON can log external RFC calls.

A text scan misses checks made inside other called modules, so review those by hand. The rest of this article is in Traditional Chinese.

> 作者：Chris Chiu，SAP B1 顧問轉 ABAP 開發。更新：2026-12-16。
> 適用：ECC 與 S/4HANA 的自建 RFC 函數。本文不涵蓋 OData、ICF 服務的授權設定。

## 12 月 Patch Day 跟 ABAP 有關的是哪幾則？

SAP 在 2026-12-08 發布當月 Security Notes，ABAP 平台上有三則是缺授權檢查：

| Note | CVE | 元件 | CVSS | 內容 |
| --- | --- | --- | --- | --- |
| 3801685 | CVE-2026-89109 | AS ABAP / ABAP Platform（ICM） | 8.1 | 有特定遠端呼叫權限的低權限使用者，可以呼叫保護不足的函數，把偽造的 HTTP 回應塞進 ICM 快取 |
| 3850592 | CVE-2026-135833 | AS ABAP（CCMS Monitoring） | 7.4 | 低權限使用者可呼叫受限的監控函數；修正是補授權檢查、限制可呼叫的函數 |
| 3794344 | CVE-2026-120165 | NetWeaver PI（ABAP XI Integration Engine） | 4.3 | 缺授權檢查 |

缺檢查的後果不只是資料外洩。分數最高的 3801685，CVSS 裡的機密性影響是「無」，完整性和可用性影響是「高」。

這不是 12 月才有。2026-02-10 的 CVE-2026-0486（Note 3691645，CVSS 4.3）描述寫得很直接："In ABAP based SAP systems a remote enabled function module does not perform necessary authorization checks"，影響是讓已登入的使用者拿到系統資訊。

標準程式的修法是打 Note。自建的 Z 函數不會有人發 Note 給你，只能自己查。

## 我盤自己系統的結果

我用後面寫的盤點方法，盤了手上系統裡遠端啟用的 Z 函數。

先扣掉兩種不算的：SAP 出貨時就用 Z 開頭命名的標準物件，以及沒傳輸的本機測試物件。剩下開發上線的有幾十支，原始碼掃描下來，幾乎都沒有自己的 `AUTHORITY-CHECK`。

搜 `AUTHORITY` 有命中的，多半是表格維護（SM30）產生的標準 include，或是呼叫標準函數時接住的 `no_authority` 例外。那是 SAP 的程式在檢查，不是我們的函數本身。

這不代表每一支都有風險，有些只回傳單位、文字這類不敏感的資料。但哪些會寫入、哪些讀價格和會計資料，現在有清單可以排了。

## 為什麼現在要重新看 RFC 的安全？

以前學 RFC，教學影片多半在教怎麼建、怎麼在 SM59 設目的地、怎麼呼叫，權限只是口頭帶過一句。

現在 AI 幾秒就能幫你把一段邏輯包成 RFC、串好一個外部介面。開的口變多、變快，「誰能呼叫、能拿到什麼」就更需要有人回頭看。

寫得快的部分交給 AI，「有沒有檢查權限」這一題還是要人來回答。

## 為什麼 S_RFC 過了還不夠？

S_RFC 只檢查「這個使用者能不能呼叫這個函數群組（或函數）」，不檢查呼叫之後拿到哪些資料。

1. 畫面上跑的報表，進交易碼要過 S_TCODE，選擇畫面通常還會檢查銷售組織、工廠。
2. 同一段邏輯包成遠端啟用的函數，從外部呼叫時不經過交易碼，這些檢查都不會發生。
3. 很多系統帳號為了方便，S_RFC 給的是 `*`。這時候函數本身就是唯一的防線。

## 一個接手時遇到的例子

我最近接手一支遠端啟用的報表函數（情境已改寫）：

1. 輸入一個事業別代碼，回傳該事業別所有客戶的銷售訂單和對應的採購單。
2. 純讀取，不寫任何資料，從頭到尾沒有一行 AUTHORITY-CHECK。
3. 誰在呼叫它，where-used 查不到，交接時也沒人說得出來。

純讀取不代表沒風險。客戶、價格、供應商，都是一般使用者在畫面上看不到全部的資料。

## 怎麼盤點自己系統裡的遠端啟用 Z 函數？

1. 列清單：`SE16` 查 `TFDIR`，條件 `FUNCNAME` 開頭 `Z`、`FMODE = 'R'`（遠端啟用）。

```sql
SELECT FUNCNAME, PNAME, INCLUDE
  FROM TFDIR
 WHERE (FUNCNAME LIKE 'Z%' OR FUNCNAME LIKE 'Y%')
   AND FMODE = 'R'
 ORDER BY PNAME, FUNCNAME
```

這裡只查 `R`。你的系統如果還有其他遠端啟用的值，先到 SE11 看 `FMODE` 的 domain 說明，再一起加進條件。

`TFDIR` 不分 client，不用加 `MANDT`。`PNAME` 是函數群組的主程式（`SAPL` 開頭），下一步用它來搜。

2. 找有沒有檢查：原始碼存在壓縮欄位裡，SQL 搜不到，改用 `RS_ABAP_SOURCE_SCAN` 搜 `AUTHORITY-CHECK`。範圍用函數群組（上一步的 `PNAME`）並勾選含 include，因為檢查可能寫在 F01 的 FORM 裡；檢查包在另一支 FM 裡呼叫的，文字搜不到，要人工看。
3. 看讀什麼：沒有檢查的，看它讀哪些業務資料（訂單、價格、人事、供應商），先處理敏感的。
4. 看誰在呼叫：UCON（Unified Connectivity）可以記錄哪些 RFC 函數真的被外部呼叫。它是白名單，啟用阻擋後，沒列入的函數從外部都叫不動。所以要先記錄一段時間，把要用的列入白名單，再啟用阻擋。沒開 UCON 的，只能先問介面對口。

Code Inspector 也有檢查遠端啟用函數缺權限檢查的項目（Onapsis 提到的是 check 11A2）。

## 速查表

| 看什麼 | 問自己 |
| --- | --- |
| 是不是遠端啟用 | `TFDIR-FMODE = 'R'` 嗎？真的需要遠端呼叫嗎？ |
| 有沒有 AUTHORITY-CHECK | 讀的業務資料，有檢查對應的授權物件嗎？ |
| 跟畫面一致嗎 | 畫面報表檢查的授權物件，函數裡也有嗎？ |
| 誰在呼叫 | 說得出呼叫端和帳號嗎？說不出來就是待辦。 |
| 帳號權限 | 呼叫的系統帳號 S_RFC 是不是給了 `*`？ |

查到沒有檢查的，怎麼補、怎麼上線才不會把現有介面弄斷，下一篇寫。

## 參考資料

1. SAP Security Patch Day – December 2026：https://support.sap.com/en/my-support/knowledge-base/security-notes-news/december-2026.html
2. Onapsis, SAP Security Patch Day December 2026：https://onapsis.com/blog/sap-security-patch-day-december-2026/
3. SecurityBridge, SAP Security Patch Day December 2026：https://securitybridge.com/blog/sap-security-patch-day-december-2026/
4. CVE-2026-0486（Tenable）：https://www.tenable.com/cve/CVE-2026-0486
5. Onapsis, How to Securely Introduce Explicit AUTHORITY-CHECKS into Custom RFC-Enabled Function Modules（UCON、Code Inspector 11A2）：https://onapsis.com/blog/how-securely-introduce-explicit-authority-checks-custom-rfc-enabled-function-modules/

## 相關閱讀

- [[ai-era-abap-code-review|AI 幫你寫 ABAP 之後，Code Review 該看什麼？]]
