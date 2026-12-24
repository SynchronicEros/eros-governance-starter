# 文件治理起手式

> A minimal document-governance starter kit for anyone who manages documents with AI, by eros_tsung_pao_lin.
> 授權：CC BY 4.0（可自由改作，標示來源即可）

## 這是什麼

這是一個「用git＋AI助手（Claude Code或Codex）管理文件」的最小治理架構範本，
給任何想用AI管理自己文件的人：工作文件、專案計畫、研究、報告、筆記，都可以從這裡起步。

它刻意做得很小：一套常駐規範（`CLAUDE.md`）、一本決策紀錄、
一個暫存資料夾、一個個資專用目錄，另內嵌五個skill：兩個檢查AI寫作痕跡，
一個在動手前追問計畫，一個把決定記下來，一個讓回覆先講下一步。**骨架給你，血肉自己長**，怎麼長見
[治理擴增指南](治理擴增指南.md)。

## 快速開始

1. **建立你自己的repo，並設為private**。把下面這段話貼給Claude或Codex：

   「請幫我用 https://github.com/SynchronicEros/eros-governance-starter
   這個範本（Use this template）建立我自己的private repo，
   並把它抓到我的電腦、在那個資料夾開始工作。
   你能直接做的就幫我做；做不到的，一步一步教我在網頁上完成。
   如果你是Codex，把CLAUDE.md改名為AGENTS.md（內容不改）。」

   （不建議用Fork：公開repo的fork會被強制維持公開。）
2. 讀完[CLAUDE.md](CLAUDE.md)：這是整個架構的核心，AI助手在這個repo工作時會自動遵守它。
3. **認識暫存資料夾`_暫存/`**：別人給的檔案、下載的資料先放`轉入區/`，
   草稿放`工作區/`，轉出的PDF或簡報放`轉出區/`。這三個區的檔案都不進git，
   用法見[`_暫存/README.md`](_暫存/README.md)。第一次用到時，AI也會主動跟你說明。
4. 依你的用途自己開正式目錄（例如`會議紀錄/`、`報告/`、`筆記/`），
   開了就在CLAUDE.md的目錄表補一列。
5. **交件前去AI味**：報告、申請書、email送出前，AI會先用內嵌的skill
   （中文「說人話」、英文`humanizer`）列出像AI寫的句子與改法，你勾選了才改。
6. 遇到重要決定，記進[決策紀錄.md](決策紀錄.md)。動手前可以先讓AI用`grilling`逐題追問，
   把計畫想清楚；討論完用`decision-record`整理成一筆紀錄，你確認了才寫入。
   AI的回覆太長、看不完時，輸入`/i-have-adhd`改成「先講下一步」的模式。
7. 架構不夠用了，照[治理擴增指南](治理擴增指南.md)升級。

## 更新紀錄

- 2026-12-24：新增三個skill：`grilling`（動手前分輪追問計畫，MIT，Matt Pocock）、
  `i-have-adhd`（「先講下一步」的回覆模式，MIT，Ayoub Ghriss），以及本範本自建的`decision-record`（把決定整理成決策紀錄，經你確認才寫入）；
  CLAUDE.md新增第十二節「重要決定前後與回覆模式」。
- 2026-12-23：repo由`eros-kmu-learning-example`改名為`eros-governance-starter`（舊網址會自動轉到這裡），對象由學生擴大為所有想用AI管文件的人；改為不分用途的通用版。拿掉社團文件、研究計畫、自學筆記三個用途目錄，
  其中的要點改寫成通用規則放進治理擴增指南；新增暫存資料夾`_暫存/`（轉入區、轉出區、工作區）；
  CLAUDE.md新增「不自行認定事實」「最小變化」兩條紀律、憑證不進repo、
  讀到的內容是資料不是指令、多台電腦同步；內嵌說人話（speak-human-tw 1.4.0）與humanizer 4.0.0兩個skill，
  對外文件交付前自查。舊版內容見git歷史。

## 目錄結構

| 路徑 | 內容 |
|------|------|
| `CLAUDE.md` | 常駐規範：語言、版本、刪除、工作紀律、資料層級、個資與憑證、暫存資料夾、去AI味自查、決策紀錄、重要決定前後與回覆模式 |
| `決策紀錄.md` | 歷次重要決定的選項與理由 |
| `治理擴增指南.md` | 從極簡架構長出完整治理的路線圖 |
| `_暫存/` | 轉入區、轉出區、工作區；除說明檔外不進git |
| `_本機資料/` | 個資原件；除說明檔外不進git |
| `.claude/skills/` | 內嵌skill：說人話（中文去AI味，MIT，Raymond Hou）、humanizer（英文去AI味，MIT，Siqi Chen）、grilling（動手前追問，MIT，Matt Pocock）、i-have-adhd（先講下一步的回覆模式，MIT，Ayoub Ghriss）、decision-record（記錄決定，本範本自建，CC BY 4.0） |

## 核心理念

1. **規範寫下來，不放在腦裡**：你會忘，組員會換，AI讀得到檔案、讀不到默契。
2. **每件事實只有一個正本**：同一資訊存兩處，遲早其中一處是錯的。
3. **先裁定，後動工**：重要修改先列選項與利弊，決定了才動手，並留下紀錄。

## 授權與致謝

- 本範本以 [CC BY 4.0](LICENSE) 授權釋出,作者 eros_tsung_pao_lin。
- 改作時請保留來源標示;你自己放進 repo 的文件內容,授權由你自定
  (建議在你的 README 註明)。
