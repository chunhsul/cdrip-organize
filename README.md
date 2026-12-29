# cdrip-organize

整理、台灣繁體中文化、修復並驗證 CD 抓軌（CD-rip）無損音樂專輯資料夾的 Antigravity 技能（Skill）。

## 功能特色

- **編碼偵測與無損備份**：自動偵測 `.cue`、`.txt`、`.log` 原始編碼（UTF-8 / UTF-16 / GB18030 / Big5），修改前先建立 `.bak` 備份，並統一存為 UTF-8 with BOM + CRLF。
- **簡轉繁（台灣用語）**：不只是字對字轉換，更處理語境多義字（如 `以後/最後`、`製作/錄製`、`關係/聯繫`）與台灣常見用語／譯名（如 `樂團`、`音訊`、`燒錄`、`波爾瑪麗亞`）。
- **檔名與資料夾整理**：由深至淺將簡體中文音訊檔、文字檔、封面檔與資料夾名稱轉換為台灣繁體中文，保留純英文音訊檔名不動。
- **CUE 檢查與修復**：同步 `FILE "..."` 與實際音訊檔名，並從說明文字檔或線上資料補齊遺漏的 `PERFORMER` 與 `TITLE` 曲目資訊。
- **多軌專輯自動產生 CUE**：為沒有 `.cue` 的多軌 `.wav` / `.flac` / `.ape` 專輯資料夾自動建立可播放的 `.cue` 清單。
- **統一 `500x500` `folder.jpg` 封面**：優先搜尋本機正面封面，無封面時可從 MusicBrainz / Cover Art Archive 取得，並統一縮放為 `500x500` 高畫質 JPEG。
- **端到端驗證**：確認無亂碼、無殘留簡體／中國大陸用語、所有音訊皆被 `.cue` 正確參照且可透過 `ffprobe` 驗證播放。

## 安裝方式

### 全域安裝（所有工作區皆可使用）

將本倉庫中的 `SKILL.md` 下載到 Antigravity 的全域技能目錄：

- **Windows (PowerShell)**：
  ```powershell
  $dest = "$env:USERPROFILE\.gemini\config\skills\cdrip-organize"
  New-Item -ItemType Directory -Force -Path $dest | Out-Null
  Invoke-WebRequest -Uri "https://raw.githubusercontent.com/chunhsul/cdrip-organize/main/SKILL.md" -OutFile "$dest\SKILL.md"
  ```

- **macOS / Linux**：
  ```bash
  mkdir -p ~/.gemini/config/skills/cdrip-organize
  curl -fsSL https://raw.githubusercontent.com/chunhsul/cdrip-organize/main/SKILL.md -o ~/.gemini/config/skills/cdrip-organize/SKILL.md
  ```

### 專案安裝（僅限單一工作區）

將 `SKILL.md` 放置於專案目錄下的 `.agents/skills/cdrip-organize/SKILL.md` 即可。

## 使用方式

安裝完成後，在 Antigravity 對話中直接輸入：

```text
/cdrip-organize 幫我整理這個資料夾的音樂抓軌
```

或直接要求 Agent 整理音樂抓軌、檢查 CUE、轉換繁體中文與補齊 `folder.jpg` 封面即可自動觸發。
