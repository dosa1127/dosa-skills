<p align="right"><a href="README.md">English</a> · <strong>繁體中文</strong></p>

# dosa skills

[離線指南](field-guide.html?lang=zh)

### ① [session-recap](skills/session-recap/SKILL.md)

**什麼時候用：** 你忘了之前做過什麼，又不想往回翻對話。

快速回顧你要求了什麼、為什麼要做、助理做了什麼，以及結果如何。也能看出還有哪些事等你處理。

<details>
<summary>步驟</summary>

1. 按你的每項要求整理對話。
2. 對照 Git 紀錄和專案檔案核實結果。
3. 整理各項結果，列出意外狀況、待決事項和下一步。

</details>

### ② [session-close](skills/session-close/SKILL.md)

**什麼時候用：** 你想用一個指令更新筆記、清理垃圾，並把工作交接出去。

把未完成的工作寫進專案筆記，只回收你同意清理的檔案。最後會拿到變更摘要，以及一份經過測試、能交給下一個對話的交接筆記。

<details>
<summary>用到的技能</summary>

1. <a href="skills/session-tidy/SKILL.md"><b>session-tidy</b></a> 把未完成的工作記進專案筆記。
   - <a href="skills/refine-docs/SKILL.md"><b>refine-docs</b></a> 整理這次對話改過的筆記。
2. <a href="skills/cleanup-workspace/SKILL.md"><b>cleanup-workspace</b></a> 檢查哪些檔案可以清理，並回收已核准的項目。
3. 若專案有推送前準備技能（例如 <b>prepare-for-push</b>），就執行它。只有你要求才會推送。
4. <a href="skills/session-handoff/SKILL.md"><b>session-handoff</b></a> 確認新助理看得懂交接筆記。依專案規則，這些筆記可能會提交到 Git。
5. <b>最後提供</b>變更摘要和交接筆記的路徑。

</details>

### ③ [session-tidy](skills/session-tidy/SKILL.md)

**什麼時候用：** 你想先整理好專案筆記和待辦事項，再繼續工作。

留下這次學到的事，劃掉已解決的項目，記下還在進行的工作。如果助理有跨對話記憶，也會修正過時資訊並合併重複紀錄。

使用 <a href="skills/refine-docs/SKILL.md"><code>refine-docs</code></a> 整理改過的筆記。有 <code>consolidate-memory</code> 時也會用它整理記憶。

<details>
<summary>步驟</summary>

1. 記下執行中的工作、尚未提交的變更和待答問題。
2. 把有用的發現補進這次改過的筆記，清掉確認完成的項目。
3. 如果有跨對話記憶，先備份，再修正過時或重複的紀錄。

</details>

### ④ [cleanup-workspace](skills/cleanup-workspace/SKILL.md)

**什麼時候用：** 舊實驗和重複的資料夾太多，讓你找不到真正想留的成果。

先掃描，列出該留的、可回收的，以及需要再確認的項目。若要清理，只有你同意的項目會移到可還原的垃圾桶。

只有使用 Dima 的專案才會採用 <code>dima</code> 的規則。

<details>
<summary>步驟</summary>

1. 盤點工作區，查出還有哪些東西用到每個候選項目。只要求掃描就到這裡。
2. 核對要保留的檔案，再請另一位審閱者檢查清理清單。
3. 只回收已核准的項目，再確認保留的檔案完好、回收的項目可以還原。

</details>

### ⑤ [session-handoff](skills/session-handoff/SKILL.md)

**什麼時候用：** 這段對話太長了，是時候換個新對話接著做。

先判斷現在適不適合換對話。如果適合，就寫一段可以直接貼到新對話的提示詞。另一個助理只看提示詞和裡面的連結，試著說出接下來的 3 個步驟。

<details>
<summary>步驟</summary>

1. 判斷哪些事值得在換對話前先做完。
2. 把你的決定、已確認的進度和未完成的工作寫成交接提示詞。
3. 讓新助理只看提示詞和連結。根據它列出的 3 個行動和疑問補齊缺漏。

</details>

### ⑥ [refine-docs](skills/refine-docs/SKILL.md)

**什麼時候用：** 你不斷在提示詞或指南裡加規則，重要指示反而被埋沒了。

刪掉過時步驟和重複建議，保留能避免出錯的例子與例外。想先看修改建議，可以先請助理審閱。

修改技能時，如果有 <code>skill-creator</code>，會先讀它的指引。

<details>
<summary>步驟</summary>

1. 找出讀者仍需要的規則、例外和例子。
2. 要求審閱時只列建議；要求修改時才動手。
3. 對照原稿，檢查有沒有漏掉要求或弄壞引用。

</details>

### ⑦ [refine-context](skills/refine-context/SKILL.md)

**什麼時候用：** 你寫了一段很爛的文字，想把它改好。

用你的語氣，把「只匯出篩選後的資料列」這類決定補進說明。下一個人讀了就知道決定了什麼、為什麼，以及哪些事還沒定案。

<details>
<summary>步驟</summary>

1. 把草稿和相關討論或原始資料一起讀過。
2. 把漏寫的決定和理由補到相關段落。
3. 檢查改寫有沒有保留你的語氣，也確認待決事項仍然是待決事項。

</details>

### ⑧ [review-by-intent](skills/review-by-intent/SKILL.md)

**什麼時候用：** 你想確認做出來的東西有照你的意思走。

把成果和你原本的要求、後來的決定逐項比對。看清楚哪些已做到、哪些遺漏，以及還有疑問的地方該怎麼驗證。

<details>
<summary>步驟</summary>

1. 先整理你的要求和後續決定。如果目前的助理參與過這項工作，就交給另一個助理審閱。
2. 逐項找證據，確認成果是否符合要求。
3. 列出落差、還缺的證據，以及最簡單的驗證方式。

</details>

### ⑨ [rewrite-git-history](skills/rewrite-git-history/SKILL.md)

**什麼時候用：** 分支上有太多零碎的 commit。

先預覽哪些 commit 適合合併，例如修正和對應的測試。你同意後，助理會備份分支、在副本驗證，再套用到本機分支並提供還原步驟。只有你要求才會推送。

<details>
<summary>步驟</summary>

1. 預覽 commit 的順序、訊息和分組。只要求規劃就到這裡。
2. 取得同意後備份原始歷史，測試能否還原，再到另一份副本重整。
3. 檢查結果後才更新已核准的本機分支，並提供新舊 commit 對照表和還原步驟。

</details>

### ⑩ [work-report2](skills/work-report2/SKILL.md)

**什麼時候用：** 研究紀錄簿產生器

適用於 Git repositories。從一段時間的專案工作中找出值得記錄的成果，寫下背後的設計取捨或實驗發現，並用技術圖說明實作。

<details>
<summary>步驟</summary>

1. 先看 2 個貼近專案目標的題目和 2 個聚焦技術細節的題目，每題都有來源。
2. 選題並決定篇幅，預設每題 500 詞。
3. 產出可獨立閱讀的紀錄，必要時附上技術圖。

</details>
