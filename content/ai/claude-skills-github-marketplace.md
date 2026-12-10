---
title: 把 32 支 Claude skill 搬進 private GitHub repo：用 plugin marketplace 同步到每個裝置
description: 自建的 32 支 Claude skill 怎麼跨裝置同步：搬進 private GitHub repo，分成 7 個 plugin，做成 plugin marketplace 掛在 claude.ai 帳號。附 repo 結構、公司資訊不進 GitHub 的做法和同步實測，照著做大約一小時。
keywords: [Claude skill, plugin marketplace, Claude Code, GitHub private repo, skill 同步, Agent Skills]
tags: [AI, Claude-Code, GitHub]
created: 2026-12-12
status: evergreen
area: public
publish: true
source:
  - "[[工具-AI-skill改用GitHub同步]]"
---

作者：Chris Chiu，SAP ABAP 開發者。發布：2026-12-12。English version: [[claude-skills-github-marketplace-en|Moving 32 Claude skills into a private GitHub repo]]

## TL;DR

我把自己寫的 32 支 Claude skill 搬進一個 private GitHub repo，依用途分成 7 個 plugin。
這個 repo 做成 plugin marketplace，掛在 claude.ai 個人帳號上。
從查官方文件到 7 個 plugin 都出現在帳號上，大約一小時。
現在改 skill 只要開 PR、merge、開新對話，每次改動都有紀錄，公司相關資訊不進 GitHub。

**先講三個名詞。**
skill 是給 Claude 的工作說明書，一個資料夾裡放一份 `SKILL.md`；plugin 是把幾支 skill 包成一包；marketplace 是放這些包的地方，加到帳號上之後，裡面的 plugin 就能用。

## 適用範圍

- claude.ai 個人帳號，加上一個 github.com 上的 private repo。
- Claude Code 要 v2.1.273 以上、用 claude.ai 帳號登入，啟動時在背景同步 plugin（官方文件）。我的筆電（Claude Code 2.1.345）實測過，7 個 plugin、32 支 skill 都自動出現。
- 上限：每個 plugin 5,000 個檔案、200 MB；自己加的 marketplace 最多 25 個（官方文件）。
- 還沒驗證：已經開著的舊對話會不會換成新版。官方文件寫 plugin 在開新 session 時載入，所以我都開新對話。

## 原本的做法哪裡卡住？

舊做法卡在四件事：同步會出錯、改 skill 會被限流、沒有版本紀錄、公司資訊散在各處。
我原本把 skill 直接存在 claude.ai 帳號上，筆電的 Claude Code 再從帳號同步。

1. **同步把 skill 全丟進垃圾桶。** 某天清晨，筆電 Claude Code 的自動同步把 32 支自建 skill 全部移進 `.trash/`。我隔天要同步時才發現，看到的那一刻只有一句：What the hell XDDD。原因到現在還沒查到。
2. **改 skill 會被限流。** 在 claude.ai 的對話裡請 Claude 改 skill，每改一支都要按一張確認卡存檔，連送幾批就被擋。12 月初一輪整理有 12 張卡，分四批、拖了兩個多小時。
3. **沒有版本紀錄。** 改了就蓋掉，查不到上次改了哪一句。
4. **公司資訊散在各處。** 公司相關的參考檔散在 8 支 skill 裡，9 份有 3 份內容一樣。

用 GitHub 管 skill 我一個月前就想做，筆電這次讓我覺得該處理了。

## repo 要長什麼樣子？

skill 先依用途分組（下面叫家族），一個家族一個 plugin，skill 放在各 plugin 的 `skills/` 裡。
下面的名稱是示意：

```text
my-skills/
├── .claude-plugin/
│   └── marketplace.json
├── .gitignore
└── plugins/
    ├── my-abap/
    │   ├── .claude-plugin/plugin.json
    │   └── skills/
    │       ├── abap-review/SKILL.md
    │       └── ...
    ├── my-writing/
    └── ...（共 7 個）
```

`marketplace.json` 列出每個 plugin 和它的路徑（節錄）。description 我拿來寫這個家族有哪幾支 skill，之後找起來方便：

```json
{
  "name": "my-skills",
  "description": "自建 skill 正本",
  "owner": { "name": "your-name" },
  "plugins": [
    {
      "name": "my-abap",
      "source": "./plugins/my-abap",
      "description": "ABAP 開發家族：abap-review、abap-verify……"
    },
    {
      "name": "my-writing",
      "source": "./plugins/my-writing",
      "description": "寫作家族：zh-no-ai-slop……"
    }
  ]
}
```

幾個決定：

1. **一個家族一個 plugin。** 7 個 plugin 是 ABAP 開發、SAP 排查、筆記、轉檔、圖表動畫、寫作、其他。分太細，帳號上的 plugin 清單會太長；全塞一個，以後想停用某一類就做不到。
2. **不寫 version。** 用 commit 當版本。
3. **skill 名稱會帶 plugin 前綴。** 例如 `abap-review` 變成 `my-abap:abap-review`。內容不用改，但帳號上原本的同名 skill 要停用，避免同一支出現兩次。

## 怎麼掛到 claude.ai？

repo 建好之後，到 claude.ai 的 Plugins 頁加 marketplace，四步就能用。

1. 在 GitHub 建一個 private repo，放好上面的結構。
2. claude.ai 的 Plugins 頁，右上角 Add › Add marketplace，選這個 repo。
3. 打開這個 marketplace 的「Sync automatically」。
4. 開新對話，skill 清單裡會出現 `plugin名:skill名`。

![[claude-plugins-add-marketplace.webp|claude.ai 的 Plugins 頁，右上角 Add 下拉選單展開，選項有 Upload plugin、Create a plugin、Add marketplace、Manage marketplaces]]

圖 1：Plugins 頁右上角的 Add 選單，Add marketplace 在下半部；之後要管理或手動同步，從 Manage marketplaces 進去。

我先只放 1 支 skill 試，確認新對話看得到，才把其他 31 支搬進去。

## 公司資訊要放哪？

不進 GitHub。
repo 是 private，但還是放在個人帳號底下。
公司的 client、命名規則這類資訊，我不想多一個存放地點。

做法：

1. 原本 8 支 skill 各自帶的公司參考檔，合併成帳號上一支 skill（只存在 claude.ai，不進 repo），分成 7 段。
2. repo 裡的 skill 改寫成：「有那支 skill 就讀它的某一段；沒有就問使用者」。
3. `.gitignore` 擋住公司參考檔的檔名，再多一層保險（第二條連 .md 以外的檔案也擋）：

```gitignore
company-*.md
**/references/company-*
```

我用一個新對話測過：問一個需要公司環境資訊的問題，回答載入了那支帳號 skill，答案正確。
但畫面看不出 plugin 裡的 skill 有沒有一起載入，所以只能說結果對，走哪條路沒有確定。

## merge 之後多久同步？

正常情況下 merge 一按，幾乎馬上同步；剛加 marketplace 時，可能要手動按一次同步。

1. 第一次 merge 後等了兩分鐘還沒更新，我到 Plugins 頁手動按同步，馬上就好。
2. 第二次測試，我把 GitHub 的 merge 頁和 Claude 的 marketplace 畫面並排開著，merge 一按，marketplace 那邊幾乎馬上就更新了。

第一次慢，我猜是剛加 marketplace 還沒就緒，沒有再驗證。

## 改用 repo 有什麼代價？

代價是改 skill 要走 PR，換到的是版本紀錄，也不用再等限流。
動手前我列了三個反對理由，後來這樣處理：

| 反對理由 | 怎麼處理 |
|---|---|
| 公司資訊多一個存放地點 | 公司資訊不進 GitHub，集中在帳號上一支 skill |
| 改 skill 變成要走 PR | 接受；換到版本紀錄，也不用等限流 |
| 同步一斷，32 支一起不見 | 帳號上原本的 skill 只停用、不刪，留著當退路 |

## 想照做的話

1. 先放 1 支 skill 試，新對話看得到了，再搬其他的。
2. 公司或客戶資訊不要進 repo，用 `.gitignore` 再擋一層。
3. 帳號上原本的同名 skill 要停用，不然同一支會出現兩份；Claude Code 的電腦上手動放過的 skill 也要清掉。
4. merge 之後沒更新，到 Plugins 頁手動按同步。
5. 改完 skill 開新對話，不要在舊對話裡測。

帳號上的 skill 我已經全部停用；筆電上以前手動放的那份還沒清。

## 常見問題

### Claude plugin marketplace 是什麼？

Claude plugin marketplace 是指放 plugin 的來源，可以是一個 GitHub repo；加到 claude.ai 帳號之後，聊天、Cowork、Claude Code 都拿得到裡面的 skill（官方文件）。

### repo 一定要公開嗎？

不用。github.com 上的 private repo 就可以，我用的就是 private repo。

### 改了 skill 多久生效？

merge 之後通常幾乎馬上同步；已經開著的舊對話不一定換成新版，開新對話最保險。

### Claude Code 也拿得到嗎？

可以。要 v2.1.273 以上、用 claude.ai 帳號登入（官方文件）；我在 Claude Code 2.1.345 上實測，7 個 plugin 都自動出現。

## 參考

- [Claude Plugins 說明](https://claude.com/docs/plugins/overview)
- [跨平台支援與上限](https://claude.com/docs/plugins/platform-support.md)
- [Claude Code 同步 plugin](https://code.claude.com/docs/en/plugins/loading)
