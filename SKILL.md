---
name: cdrip-organize
description: >-
  Organize, localize, and verify CD-rip music album directories (.ape, .flac, .wav,
  .cue, .txt, .log, and cover art) so every CUE sheet displays Traditional Chinese
  (Taiwan usage) tracklists and plays all audio files reliably with 500x500 folder.jpg
  covers. Use this skill whenever the user asks to organize or check CD rip folders,
  fix CUE FILE references, convert album text/filenames/folders from Simplified to
  Traditional Chinese (Taiwan usage), generate CUE sheets for multi-track audio folders,
  or prepare/download 500x500 folder.jpg album covers (整理音樂抓軌、檢查 CUE、CD rip 整理、
  合輯整理、唱片封面 folder.jpg).
---

# CD Rip Album Organizer (`cdrip-organize`)

Inspect, localize to Traditional Chinese (Taiwan usage), repair, and verify CD-rip music directories so every `.cue` file loads cleanly with accurate track metadata, plays all referenced audio files, and has a `500x500` `folder.jpg` album cover.

## Prerequisites & Environment Notes
- On Windows PowerShell 5.1, avoid non-ASCII string literals inside BOM-less `.ps1` scripts (PowerShell 5.1 defaults to the system ANSI codepage). Prefer **Node.js** (UTF-8 native) for text/file/directory operations, or stage paths in UTF-8 JSON for PowerShell `.NET` calls (e.g., `System.Drawing` image resizing).
- Use local `E:\ffmpeg\bin\ffprobe.exe` (when available) to verify audio file playability.
- Coordinate with `s2t-convert` principles: detect raw encoding first, back up modified text files to `.bak` (never overwriting an existing `.bak`), and save text files as **UTF-8 with BOM (`EF BB BF`)** with Windows CRLF (`\r\n`).

## Procedure

### 1. Inventory Workspace & Detect Encodings
1. Recursively list all directories, audio files (`.ape`, `.flac`, `.wav`), text files (`.cue`, `.txt`, `.log`), and image files (`.jpg`, `.jpeg`, `.png`, `.bmp`, `.webp`).
2. Identify folder structure:
   - Single-album directories (single image `.ape`/`.flac`/`.wav` + `.cue`, or multi-track `.wav`/`.flac` without `.cue`).
   - Compilation / multi-disc directories (合輯): covers or notes in the main directory, individual CDs/albums in subdirectories.
3. For each `.cue`, `.txt`, `.log`, read raw bytes and detect encoding:
   - Check BOM (`EF BB BF` UTF-8 BOM, `FF FE` UTF-16 LE, `FE FF` UTF-16 BE).
   - Otherwise test strict UTF-8 → GB18030 (CP `54936`) → Big5 (CP `950`).
   - Leave pure English / ASCII text files untouched (except syncing a `.cue` `FILE` line if its audio file was renamed).

### 2. Convert Simplified Chinese Text Files to Traditional Chinese (Taiwan Usage)
1. Before overwriting any text file in place, create `<filename>.bak` if it does not already exist.
2. Convert Simplified Chinese `.cue`, `.txt`, and `.log` contents to **Traditional Chinese (Taiwan usage)** — do not rely solely on 1-to-1 character conversion:
   - Fix context-dependent characters: `云`→`雲`, `以后/最后/此后/之后/战后`→`以後/最後/此後/之後/戰後`, `制作/复制/录制/监制/灌制`→`製作/複製/錄製/監製/灌製`, `回复`→`回覆`, `范`→`範`, `游戲`→`遊戲`, `關系/聯系`→`關係/聯繫`, `愿`→`願`, `啰`→`囉`, `里` (location)→`裡` (keep `里` in foreign names like `里約熱內盧`), `于` (preposition)→`於` (keep surname `于` like `于台煙`/`于臺煙`).
   - Convert Mainland Chinese terminology and proper-noun translations to **Taiwan usage**:
     - Common tech/audio terms: `樂隊`→`樂團`, `公告牌`→`告示牌`, `軟件`→`軟體`, `刻錄`→`燒錄`, `文件`→`檔案`, `日志文件`→`日誌檔`, `文件名`→`檔名`, `驅動器`→`光碟機`, `音頻`→`音訊`, `緩存`→`快取`, `採樣`→`取樣`, `C2 指針`→`C2 指標`, `鏡像`→`映像檔`, `解壓碼`→`解壓縮密碼`.
     - Artist & geographic translations: verify artist/album names against Taiwan standard translations (e.g., `保羅·莫里哀` / `保羅·莫里亞` / `保羅·莫里埃` → `波爾瑪麗亞`, `依比利亞` → `伊比利亞`). Also watch for line-wrapped names split across lines (e.g., `保羅·\r\n莫里哀`).
3. Preserve `.cue` syntax (`TRACK`, `INDEX`, `FLAGS`, indentation) and keep `FILE "..."` lines synchronized in Step 4.
4. Save all converted `.cue`, `.txt`, `.log` files as **UTF-8 with BOM (`EF BB BF`)** and CRLF (`\r\n`).

### 3. Rename Simplified Chinese Files & Directories (Taiwan Usage)
1. Rename any `.ape`, `.flac`, `.wav` audio files containing Simplified Chinese or Mainland translations to Traditional Chinese (Taiwan usage). Leave pure English audio filenames unchanged.
2. Rename Simplified Chinese `.cue`, `.txt`, and cover `.jpg` filenames (e.g., `专辑介绍.txt` → `專輯介紹.txt`) to Traditional Chinese (Taiwan usage).
3. Rename Simplified Chinese directories and subdirectories **bottom-up** (deepest subdirectories first, then parent directories) to Traditional Chinese (Taiwan usage).

### 4. Sync & Verify `.cue` `FILE` References and Track Metadata
1. For every existing `.cue` file, inspect all `FILE "<filename>" <TYPE>` directives.
2. Verify that `<filename>` exists in the **exact same directory** with an **exact character-for-character match** (pay close attention to variants such as `台` vs `臺` and post-rename filenames).
3. Update `FILE "..."` inside the `.cue` whenever it does not match the actual audio filename on disk.
4. Check for missing or generic placeholder track metadata (`PERFORMER "未知藝術家"`, `TITLE "未知標題"`, `TITLE "Track01"`, `AudioTrack 01`, or missing `TITLE` lines):
   - Extract the real album title, artist, and track titles from accompanying `.txt` tracklists (`list.txt`, `曲目.txt`, `專輯介紹.txt`, etc.) in the same directory — or look up the official album tracklist online if no `.txt` exists — and populate `PERFORMER` and `TITLE` while keeping all `FILE`, `FLAGS`, and `INDEX` timestamps intact.

### 5. Generate `.cue` Sheets for Multi-Track Directories
1. For any album directory containing individual track files (`.wav`, `.flac`, `.ape`) without a `.cue` file:
   - Extract track numbers and sort numerically (handle irregular prefixes such as `Tra05. ...`).
   - Derive clean Traditional Chinese (Taiwan usage) track `TITLE` values (stripping leading track numbers and trailing duration tags like `- 237` while keeping exact filenames in `FILE "..."`).
   - Pull album `TITLE`, `PERFORMER`, and `REM DATE` from accompanying `專輯介紹.txt` / folder metadata when available.
   - Write a multi-FILE `.cue` sheet (UTF-8 with BOM, CRLF) with one `FILE "<exact filename>" WAVE` + `TRACK NN AUDIO` + `TITLE` + `PERFORMER` + `INDEX 01 00:00:00` block per track.

### 6. Prepare `500x500` `folder.jpg` Album Covers
1. Search locally first (album directory, image subdirectories, and—for compilations/合輯—the parent directory).
2. Visually inspect candidate images with `read_file` to ensure the selected image is the **front album cover** (not a CD disc label, back cover, or booklet scan).
3. If no local cover image exists:
   - Query MusicBrainz (`https://musicbrainz.org/ws/2/release/?query=release:"<album>"&fmt=json`) and download the front cover from Cover Art Archive (`https://coverartarchive.org/release/<mbid>/front`), or search the web for the album's cover.
   - Visually inspect the downloaded image with `read_file` to confirm it matches the album.
4. Resize the selected front cover to exact **500×500** JPEG (`HighQualityBicubic`, quality ~92) and save as `folder.jpg` in each album directory (and in the main directory of compilations/合輯).

### 7. End-to-End Verification & Reporting
Run a verification script across the target root directory to confirm:
1. Every `.cue`, `.txt`, `.log` is valid UTF-8 with BOM with zero mojibake (`\uFFFD`) and zero residual Simplified / Mainland terms (excluding `.bak` backups).
2. Every `.cue` `FILE "..."` matches an exact file in the same directory, every `TRACK` has an `INDEX 01`, and every audio file passes `ffprobe` stream validation.
3. Every `.ape`, `.flac`, `.wav` file is referenced by a `.cue` file (no orphan audio tracks).
4. Every album directory has a `folder.jpg` of exact dimensions `500x500`.
5. Present a concise summary table to the user with clickable file links and note that `.bak` backups are preserved unless the user asks to remove them.
