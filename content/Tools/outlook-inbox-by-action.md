---
title: "Outlook 信件整理：用色彩類別、搜尋資料夾和 VBA 巨集清空收件匣"
tags:
  - Outlook
  - VBA
  - Email
created: 2026-11-06
status: active
area: public
publish: true
description: 用 Outlook 色彩類別標「要做什麼」，搜尋資料夾把待辦和等回覆的信集中成清單，再用 VBA 巨集清掉沒標類別的舊信。附完整步驟和兩支巨集程式碼，照著做就能讓收件匣只剩需要你處理的信。
keywords:
  - Outlook 信件整理
  - Outlook 色彩類別
  - Outlook 搜尋資料夾
  - Outlook VBA 巨集
  - Outlook 規則
  - 收件匣整理
source:
  - "[[工具-Office-Outlook實用教學]]"
---

信箱不是待辦清單。

以前我的 Outlook 收件匣什麼都有：要回的、要等別人回的、只是看看的，全混在一起，每次打開都要從頭掃一遍，才知道今天有什麼事。

這篇整理我後來的做法：用色彩類別標「要做什麼」，用搜尋資料夾把同一類的信集中成清單，再用一支 VBA 巨集清掉沒標類別的舊信。

**適用範圍：** Windows 桌面版（傳統版）Outlook。新版 Outlook（New Outlook for Windows）和網頁版不適用。

## 1. 整體做法：主題交給資料夾，動作交給類別

Outlook 信件整理的核心，是把「這封信是什麼」和「我要對它做什麼」分開管。

1. 資料夾和規則負責「這封信是什麼主題」。

2. 色彩類別負責「我要對這封信做什麼」。

3. 搜尋資料夾把同一類別的信集中成清單。

4. 巨集定期清掉沒上類別的舊信。

5. 真的要追蹤的事，放進你平常用的待辦工具；類別只是信箱裡的短期篩選。

## 2. Outlook 色彩類別怎麼分

Outlook 色彩類別是指可以貼在信件上的彩色標籤，一封信可以貼多個；這裡用它標「要做的動作」，分成六類。

### 2.1 類別定義

| 類別 | 意思 |
|---|---|
| 1-Action | 我要回覆或處理 |
| 2-Waiting | 別人負責處理，我要盯對方的回覆 |
| 3-Review | 之後要讀過、確認 |
| 4-Notice | 不用動作，但值得讀 |
| 5-Ref | 設定、規格、答案，留著查 |
| 6-Skip | 不用動作，不用打開 |

### 2.2 命名原則

1. 依動作命名，不依主題。

2. 名稱前加數字，依類別排序時會照優先順序排。

3. 處理完就拿掉類別，不然類別會失去意義。

4. 4-Notice 和 6-Skip 都不用動作。

	實際用起來分不出差別，就合併成一個。

5. 2-Waiting 怎麼用：
	- 交辦或請別人處理的那封信（常常是自己寄出的信）標 2-Waiting。
	- 要記得哪天去追，再加後續追蹤旗標並設提醒。
	- 對方回覆、事情處理完，就拿掉類別。

### 2.3 新增、改名、快速鍵

1. 任一封信按右鍵 → 分類 → 所有類別。

2. 選類別 → 重新命名，或按新增。

3. 選類別 → 快速鍵(S) 指定 Ctrl+F2～F12。
	- 例：Ctrl+F2 對 1-Action、Ctrl+F3 對 2-Waiting。

4. 「設定快速點選」可以指定點一下類別欄就套用的類別。

## 3. 搜尋資料夾：把同類別的信集中成清單

搜尋資料夾是指存起來的篩選條件，它不會搬移或複製信件，只是把符合條件的信列在一起。

拿掉類別，信就自動從搜尋資料夾消失。

### 3.1 建立步驟（以 1-Action 為例）

1. 左側窗格「搜尋資料夾」按右鍵 → 新增搜尋資料夾。
	- 找不到時：功能區「資料夾」→ 新增搜尋資料夾，或 Ctrl+Shift+P。

2. 拉到最下面選「建立自訂搜尋資料夾」→ 選擇。

3. 名稱輸入 `1-Action`。

4. 準則 → 其他選擇 → 類別 → 勾 1-Action → 確定。

5. 瀏覽 → 選整個信箱，勾「包含子資料夾」。

6. 一路確定，新資料夾會出現在「搜尋資料夾」下。

7. 2-Waiting 照做一次。
	- 2-Waiting 常標在寄件備份裡的信，第 5 步一定要選整個信箱，才會包含寄件備份。

8. 對搜尋資料夾按右鍵 →「在我的最愛中顯示」，放到窗格最上面。

## 4. Outlook 規則怎麼搭配類別

Outlook 規則負責收信時自動分資料夾、自動上類別，但要不要處理的判斷留給自己。

1. 常用：依寄件者或主旨移到資料夾、指派至類別。

2. 1-Action 不自動標，要不要處理由自己判斷。

3. 規則上了 6-Skip 以外類別的信，不會被第 5 節的清理巨集刪掉；上 6-Skip 的照樣會被刪。

4. 「僅本機」的規則要開著 Outlook 才會跑。

	伺服器端規則關掉 Outlook 也會跑。

## 5. 用 VBA 巨集清理舊信、列出規則

這節有兩支 VBA 巨集：5.2 清掉超過 3 天沒標類別的信，5.3 把所有規則列成一份清單；5.4 說明怎麼讓清理巨集自動執行。

### 5.1 開啟 VBA 編輯器

1. 先開放巨集：檔案 → 選項 → 信任中心 → 信任中心設定 → 巨集設定。
	- 選「所有巨集都通知」，改完重開 Outlook。
	- 公司電腦先確認公司政策是否允許執行巨集。

2. Alt+F11 開 VBA 編輯器。

3. 檔案 → 匯入檔案，可以匯入 `.bas`；或在 Project1 → 插入 → 模組，直接貼上程式。

4. Alt+F8 選巨集執行。

### 5.2 清理沒上類別的舊信

用途：清指定資料夾中，超過 3 天、沒有任何類別的信。可以按 Alt+F8 手動執行，也可以照 5.4 設成每次開 Outlook 自動跑。

`.Delete` 是移到「刪除的郵件」，還救得回來。

刪除條件：收到超過 3 天，且沒有類別或只有 6-Skip。

```vb
' 主程式：負責指定要清理的資料夾清單
Sub DeleteOldUncategorizedEmails()
    Dim objNamespace As Outlook.NameSpace
    Dim objInbox As Outlook.MAPIFolder
    Dim objFolder As Outlook.MAPIFolder
    Dim folderNames As Variant
    Dim folderName As Variant
    
    Set objNamespace = Application.GetNamespace("MAPI")
    Set objInbox = objNamespace.GetDefaultFolder(olFolderInbox)
    
    ' ▼▼▼ 要清理的資料夾（收件匣底下第一層的名稱）▼▼▼
    folderNames = Array("資料夾A", "資料夾B")
    
    For Each folderName In folderNames
        ' 只有找資料夾這一步忽略錯誤：名稱打錯時跳過，不中斷
        Set objFolder = Nothing
        On Error Resume Next
        Set objFolder = objInbox.Folders(folderName)
        On Error GoTo 0
        
        If objFolder Is Nothing Then
            Debug.Print "找不到資料夾：" & folderName
        Else
            Call CleanSpecificFolder(objFolder)
        End If
    Next folderName
End Sub

' 副程式：專門處理實際的刪除動作
Sub CleanSpecificFolder(ByVal TargetFolder As Outlook.MAPIFolder)
    Dim objItem As Object
    Dim i As Long
    
    ' 由後往前執行迴圈，刪除後編號才不會錯位
    For i = TargetFolder.Items.Count To 1 Step -1
        Set objItem = TargetFolder.Items.Item(i)
        
        If TypeOf objItem Is MailItem Then
            ' 條件 1：收到時間超過 3 天
            If DateDiff("d", objItem.ReceivedTime, Now) > 3 Then
                ' 條件 2：沒有任何分類，或只有 6-Skip
                If objItem.Categories = "" Or objItem.Categories = "6-Skip" Then
                    objItem.Delete
                End If
            End If
        End If
    Next i
End Sub
```

**注意**

1. 規則自動標成 6-Skip 的信也會被刪，設規則時要確定那些信真的不需要。

2. 同時有 6-Skip 和其他類別的信不會被刪。

**已知限制**

1. 資料夾名稱打錯或資料夾被改名時，那個資料夾會被跳過。
	- 不會刪錯信，只是那個資料夾的舊信不再被清。
	- 跳過的資料夾名稱會印在 VBA 編輯器的「即時運算」視窗（Ctrl+G）。
	- 發現某個資料夾的信一直沒被清，先看那裡，再檢查陣列裡的名稱。

2. 只處理收件匣底下第一層的資料夾，不處理子資料夾。
	- 資料夾只有一層時夠用。
	- 有子資料夾的話，要把 `CleanSpecificFolder` 改成逐層往下處理（遞迴）。

### 5.3 列出所有規則

用途：把所有規則的名稱、啟用狀態、收信或寄信、是否僅本機，以及常見的條件和動作，列在一封新郵件裡。郵件只會開出來給你看，不會寄出。

```vb
' 把所有規則列在一封新郵件裡（只開啟，不寄出）
Sub ListAllRules()
    Dim colRules As Outlook.Rules
    Dim objRule As Outlook.Rule
    Dim objMail As Outlook.MailItem
    Dim txt As String
    Dim i As Long
    
    ' 規則多時這行要等一下，不是當掉
    Set colRules = Application.Session.DefaultStore.GetRules()
    
    txt = "規則數：" & colRules.Count & vbCrLf & vbCrLf
    
    For i = 1 To colRules.Count
        Set objRule = colRules.Item(i)
        txt = txt & i & ". " & objRule.Name & vbCrLf
        txt = txt & "   啟用：" & IIf(objRule.Enabled, "是", "否")
        txt = txt & "　類型：" & IIf(objRule.RuleType = olRuleReceive, "收信", "寄信")
        txt = txt & "　僅本機：" & IIf(objRule.IsLocalRule, "是", "否") & vbCrLf
        txt = txt & "   條件：" & DescribeConditions(objRule) & vbCrLf
        txt = txt & "   動作：" & DescribeActions(objRule) & vbCrLf & vbCrLf
    Next i
    
    Set objMail = Application.CreateItem(olMailItem)
    objMail.Subject = "Outlook 規則清單 " & Format(Now, "yyyy-mm-dd")
    objMail.Body = txt
    objMail.Display
End Sub

' 條件：常見的寫出內容，其他的標成「VBA 讀不到」
Private Function DescribeConditions(ByVal r As Outlook.Rule) As String
    Dim c As Outlook.RuleCondition
    Dim s As String
    
    For Each c In r.Conditions
        If c.Enabled Then
            Select Case c.ConditionType
                Case olConditionFrom
                    s = s & "寄件者是 " & JoinRecipients(r.Conditions.From.Recipients) & "；"
                Case olConditionSentTo
                    s = s & "收件者是 " & JoinRecipients(r.Conditions.SentTo.Recipients) & "；"
                Case olConditionSenderAddress
                    s = s & "寄件地址含 " & JoinArray(r.Conditions.SenderAddress.Address) & "；"
                Case olConditionSubject
                    s = s & "主旨含 " & JoinArray(r.Conditions.Subject.Text) & "；"
                Case olConditionBody
                    s = s & "內文含 " & JoinArray(r.Conditions.Body.Text) & "；"
                Case olConditionBodyOrSubject
                    s = s & "主旨或內文含 " & JoinArray(r.Conditions.BodyOrSubject.Text) & "；"
                Case olConditionCategory
                    s = s & "類別是 " & JoinArray(r.Conditions.Category.Categories) & "；"
                Case olConditionOnlyToMe
                    s = s & "只寄給我；"
                Case Else
                    s = s & "VBA 讀不到的其他條件（類型 " & c.ConditionType & "）；"
            End Select
        End If
    Next c
    
    If s = "" Then s = "（全部的信）"
    DescribeConditions = s
End Function

' 動作：常見的寫出內容，其他的標成「VBA 讀不到」
Private Function DescribeActions(ByVal r As Outlook.Rule) As String
    Dim a As Outlook.RuleAction
    Dim s As String
    
    For Each a In r.Actions
        If a.Enabled Then
            Select Case a.ActionType
                Case olRuleActionMoveToFolder
                    s = s & "移到 " & FolderPathOf(r.Actions.MoveToFolder.Folder) & "；"
                Case olRuleActionCopyToFolder
                    s = s & "複製到 " & FolderPathOf(r.Actions.CopyToFolder.Folder) & "；"
                Case olRuleActionAssignToCategory
                    s = s & "指派類別 " & JoinArray(r.Actions.AssignToCategory.Categories) & "；"
                Case olRuleActionMarkRead
                    s = s & "標成已讀；"
                Case olRuleActionDelete
                    s = s & "刪除；"
                Case olRuleActionStop
                    s = s & "停止處理其他規則；"
                Case Else
                    s = s & "VBA 讀不到的其他動作（類型 " & a.ActionType & "）；"
            End Select
        End If
    Next a
    
    If s = "" Then s = "（沒有動作）"
    DescribeActions = s
End Function

' 規則指向的資料夾被刪掉時，避免整支程式停下來
Private Function FolderPathOf(ByVal f As Object) As String
    On Error Resume Next
    FolderPathOf = f.FolderPath
    If FolderPathOf = "" Then FolderPathOf = "（找不到資料夾）"
End Function

Private Function JoinArray(ByVal v As Variant) As String
    Dim x As Variant
    Dim s As String
    If IsArray(v) Then
        For Each x In v
            s = s & IIf(s = "", "", "、") & x
        Next x
    Else
        s = CStr(v)
    End If
    JoinArray = s
End Function

Private Function JoinRecipients(ByVal recips As Outlook.Recipients) As String
    Dim rc As Outlook.Recipient
    Dim s As String
    For Each rc In recips
        s = s & IIf(s = "", "", "、") & rc.Name
    Next rc
    JoinRecipients = s
End Function
```

1. 「VBA 讀不到的其他條件／動作」要到規則精靈裡看；例外條件（「除了…」）這支沒有列出來。

2. 規則多時 `GetRules()` 要等一下，不是當掉。

3. 用這份清單核對「哪些規則會上類別」，就知道哪些信不會被 5.2 的巨集刪掉。

### 5.4 開 Outlook 時自動清理

5.2 的清理巨集可以手動執行，也可以設成開 Outlook 時自動執行，兩種用同一支程式，差別在什麼時候跑：

| | 手動 | 自動 |
|---|---|---|
| 怎麼跑 | 想清的時候按 Alt+F8 執行 | 每次開 Outlook 時跑一次 |
| 要多做的設定 | 不用 | 在 `ThisOutlookSession` 加一段程式（下面的步驟） |
| 什麼時候清 | 你決定 | 只在開 Outlook 時；Outlook 一直開著，中間不會再清 |
| 安全性提示 | 執行時才問 | 每次開 Outlook 都會問，除非用自簽憑證（見注意第 1 點） |
| 適合 | 剛開始用、還在調類別和規則時 | 類別和規則都穩定、手動跑過幾次確定沒刪錯時 |

建議先用手動，跑幾次確定刪的都是你預期的信，再改成自動。

設定步驟：

1. VBA 編輯器左側 Project1 → Microsoft Outlook 物件 → 雙擊 `ThisOutlookSession`。
	- 這段要貼在 `ThisOutlookSession`，不能貼在一般模組，否則開 Outlook 時不會觸發。

2. 貼上下面這段，存檔。

```vb
' 每次開 Outlook 時執行一次清理
Private Sub Application_Startup()
    Call DeleteOldUncategorizedEmails
End Sub
```

3. 重開 Outlook 測試：開啟後看指定資料夾的舊信有沒有進「刪除的郵件」。

**注意**

1. 巨集設定是「所有巨集都通知」時，每次開 Outlook 會先跳出安全性提示，要按「啟用巨集」才會跑。
	- 不想每次按：用 Office 附的 `SelfCert.exe` 建一張自簽憑證，在 VBA 編輯器「工具 → 數位簽章」簽上去。
	- 再把巨集設定改成「數位簽章的巨集通知」，第一次開啟時選信任這個發行者。公司電腦一樣先確認政策允許。

2. 設了自動，還是可以隨時按 Alt+F8 手動補跑。

## 6. 從哪裡開始

不用一次全做，先從類別和搜尋資料夾開始，巨集最後再加。

1. 先只做第 2 節的色彩類別和第 3 節的兩個搜尋資料夾（1-Action、2-Waiting），用一兩週。

2. 類別用順了，再加規則自動標 5-Ref、6-Skip。

3. 最後才加 5.2 的清理巨集；第一次執行前，先把要清的資料夾看過一遍。手動跑幾次確定沒問題，再照 5.4 設成自動。

## 7. 常見問題

**Q：搜尋資料夾會不會多佔一份信箱空間？**

不會。搜尋資料夾只是篩選條件，信還是在原本的資料夾，拿掉類別就會從清單消失。

**Q：新版 Outlook 或網頁版可以用這套做法嗎？**

不適用。這篇的步驟和巨集都是 Windows 桌面版 Outlook 的做法。

**Q：巨集刪掉的信救得回來嗎？**

救得回來。程式用的 `.Delete` 是把信移到「刪除的郵件」，在清空那個資料夾之前都可以拖回來。

**Q：一定要用六個類別嗎？**

不用。4-Notice 和 6-Skip 分不出差別就合併；重點是依動作分、名稱前加數字排序。
