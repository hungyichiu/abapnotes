---
title: AI 幫你寫 ABAP 之後，Code Review 該看什麼？
tags: [ABAP, AI, code-review]
created: 2026-12-03
status: evergreen
area: public
publish: true
description: 格式交給 Pretty Printer，命名和效能地雷交給 ATC，樣板程式碼交給 AI。人做 Code Review 剩下要看的是設計：多包的一層、呼叫端多做的事、不符合 SAP 慣例的寫法、同一支程式裡不一致的規則，再加上測試證據。附 ABAP 對照範例和速查表。
keywords: [ABAP Code Review, AI 寫 ABAP, ATC, RETURNING, ABAP 錯誤處理, ABAP Unit]
source:
  - "[[DG-AI幫你寫ABAP之後CodeReview該看什麼]]"
  - "[[ABAP-方法-AI時代Code Review看什麼]]"
---

AI 幫你寫完 ABAP 之後，Code Review 該把力氣花在工具抓不到的設計問題上。

前陣子看了一支 YouTube 影片，講者審查一個不到 170 行的 Python 模板解析套件。

他幾乎沒挑格式或命名，挑的全是設計：介面好不好用、規則前後一不一致、有沒有多此一舉的抽象、測試和 CI 有沒有到位。

他的論點很簡單：格式和低級錯誤，工具已經會抓了。

人做 Code Review，該把力氣花在工具抓不到的地方。

我是從 SAP Business One 顧問轉做 ABAP 開發的，看完之後想：這件事放到 ABAP 也成立嗎？

## ABAP 的工具已經做了什麼

格式、規範和樣板程式碼都有工具接手了，剩下沒人幫你看的是「這樣設計對不對」。

1. Pretty Printer 管格式。
2. ATC（ABAP Test Cockpit）和 Code Inspector 管命名規範、效能地雷、安全檢查。
3. AI 寫一段 SELECT、組一個 ALV，幾秒就出來。

## ABAP Code Review 要多看的四個設計問題

ABAP Code Review 值得多看的四個地方是：多包的那一層、呼叫端多做的事、不符合 SAP 慣例、同一支程式裡規則不一致。

這四點 ATC 都不會報錯，程式也照樣能跑，但每一點都會讓下一個接手的人多花時間。

### 1. 多包的那一層

只包一層、沒有增加任何檢查的 wrapper，會讓程式看起來很有架構，但接手的人每次都要多追一層。

```abap
" 只是轉手呼叫，沒有檢查 RETURN，也沒有轉換任何資料
FUNCTION z_get_material_detail.
  CALL FUNCTION 'BAPI_MATERIAL_GET_DETAIL'
    EXPORTING
      material              = iv_matnr
    IMPORTING
      material_general_data = es_general
      return                = es_return.
ENDFUNCTION.
```

這種 FM（Function Module）拿掉，直接呼叫 BAPI 就好。

如果它有在做事，例如檢查 RETURN 後轉成例外、統一訊息格式，那這一層就值得留。

只有一個實作的 interface 也是同樣的情況。

例外是為了寫 ABAP Unit、要換成測試替身（test double）才留的 interface，這種就該保留。

### 2. 呼叫端要做多餘的事

介面自己查得到的值，就不該要呼叫端傳進來。

```abap
" 呼叫端得先自己查出物料的基本單位，再傳進去
lo_stock->get_quantity( iv_matnr = lv_matnr
                        iv_meins = lv_meins ).

" 基本單位由 method 自己從物料主檔取
lo_stock->get_quantity( iv_matnr = lv_matnr ).
```

參數太多也是同一種問題。

一個 method 有八個參數，大部分呼叫端都填一樣的值，那它需要預設值，或者需要拆開。

### 3. 不符合 SAP 的慣例

不照慣例寫不會讓程式出錯，但會讓下一個人用錯。

```abap
" 單一回傳值用 EXPORTING，呼叫端要先宣告變數才能接
METHODS get_price
  IMPORTING iv_matnr TYPE matnr
  EXPORTING ev_price TYPE netpr.

" 用 RETURNING，可以直接寫進運算式
METHODS get_price
  IMPORTING iv_matnr        TYPE matnr
  RETURNING VALUE(rv_price) TYPE netpr.

DATA(lv_amount) = lo_pricing->get_price( lv_matnr ) * lv_qty.
```

另外兩個常見的：

1. 用 CHANGING 偷偷改呼叫端的資料，呼叫的人看 method 名稱猜不到。
2. 新寫的 OO 程式不用例外類別，退回去用 sy-subrc 回傳碼。

### 4. 同一支程式裡規則不一致

這是我覺得最常見、也最傷維護的一種。

```abap
METHOD check_customer.
  IF ls_customer IS INITIAL.
    RAISE EXCEPTION TYPE zcx_order_error.      " 拋例外
  ENDIF.
ENDMETHOD.

METHOD check_material.
  IF ls_material IS INITIAL.
    APPEND ls_return TO rt_return.             " 回 RETURN table
  ENDIF.
ENDMETHOD.

METHOD check_price.
  IF lv_price IS INITIAL.
    MESSAGE e001(zorder).                      " 直接跳訊息
  ENDIF.
ENDMETHOD.
```

三個檢查，三種報錯方式。

呼叫的人不知道該怎麼接錯誤，最後就是沒接。

同一個意思的參數在不同 method 裡用不同名字，也是同一類問題。

### 這四點在書裡都有名字

John Ousterhout 的《A Philosophy of Software Design》（APoSD）講的是軟體的複雜度從哪裡來，上面四點書裡都有對應的說法：

1. 多包的那一層：書裡叫淺模組（shallow module），介面跟實作一樣複雜，拿掉也不會少什麼。
2. 呼叫端要做多餘的事：書裡叫把複雜度往下拉（pull complexity downwards），麻煩讓模組自己處理，不要丟給呼叫端。
3. 不符合慣例、規則不一致：書裡都歸在一致性（consistency），照慣例寫，讀的人才猜得到下一段會怎麼寫。

Review 時要跟同事說明為什麼這樣設計不好，有這些名字會好講很多。

## 還有一件事：測試證據

測試做過，要有紀錄才算數。

開頭那支影片最後提到，它審的那個 Python 套件有測試，但沒有覆蓋率；有發布流程，但沒有自動測試。

ABAP 也可以問同樣的三個問題：

1. 有沒有 ABAP Unit，覆蓋率多少（ADT，也就是 Eclipse 的 ABAP 開發工具，可以跑 coverage）。
2. 上線前有沒有跑 ATC。
3. 有沒有一份測試案例和驗證紀錄。

「我測過了」不算證據，紀錄才算。

## 但不要拿這份清單去改別人的程式

既有程式沒有 CR（Change Request，變更需求單），就不要為了設計好看去改它。

我接手的大多是前人寫好、已經在正式區跑的程式。

設計不好看，不代表要改。

沒有 CR 就去改設計，等於自己製造一次沒人要求的變更，改完要測、要傳輸，出事要負責。

我的原則是：既有程式跟隨原風格，有 CR 時順手處理；新寫的程式，交付前用這份清單自己先看一次。

不過這條規矩，跟前面提到那本《A Philosophy of Software Design》的主張其實是衝突的：作者認為設計要持續投資，不能只求能跑。這個衝突在 SAP 專案裡怎麼取捨，之後另寫一篇。

## 速查表

Review 的時候，照這張表一列一列問自己。

| 看什麼 | 問自己 |
| --- | --- |
| 多包的那一層 | 拿掉這層，程式會少做什麼事？ |
| 呼叫端多做的事 | 這個參數，介面自己查得到嗎？ |
| SAP 慣例 | 單一回傳值有沒有用 RETURNING？有沒有偷偷改 CHANGING？ |
| 規則一致 | 同一支程式的錯誤處理是不是同一種？ |
| 證據 | ABAP Unit、ATC、測試紀錄，拿得出來嗎？ |

## 常見問題

**ATC 全部通過，還需要人看嗎？**

需要。ATC 抓的是規範和已知地雷，上面四點都不會被報出來，程式也能正常執行，只有人讀過才看得出來。

**AI 寫的 ABAP 要特別看什麼？**

除了這四點，再加一件：AI 給的表名、欄位名、FM 參數，進 SE11、SE37 確認存在。AI 很容易寫出看起來合理、但系統裡沒有的東西。

**接手的舊程式設計不好，要不要順便改？**

沒有 CR 就不改。既有程式跟隨原風格，等有 CR 再順手處理，這份清單用在自己新寫的程式上。

## 結語

AI 讓寫程式變快了。

但決定程式長什麼樣子的，還是人。

## 相關閱讀

- [[ai-without-outsourcing-thinking|用 AI 學 ABAP 但不外包思考：四個階段，三個轉折]]
- [[program-handover-externalization|我怎麼不變成下一個離職同仁：接手沒文件的程式之後，我做的四層外部化]]
