# 《養庵先生後藤君墓誌銘》附行狀、遺教（千葉大學附屬圖書館亥鼻分館，國書 300055073） / Yōan sensei Gotō-kun boshimei — Epitaph, Biography and Teachings of the Japanese Physician Gotō Konzan

**0.2.2 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25691539)

本版由 AI 參照原圖補校 3 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

**v0.2.2** · [GitHub](https://github.com/poplolioi11/chiba-300055073-goto-konzan-epitaph/releases/tag/v0.2.2) · [早期 v0.2.0](https://doi.org/10.5281/zenodo.25420257) · [系列 DOI](https://doi.org/10.5281/zenodo.25419608) · [定點校記](ERRATA-v0.2.1.md)

曲宸宇（Chu, Chen-Yu，GitHub 帳號 poplolioi11）整理。0.2.1 依原圖定點覆核，疑讀「〖效〗」改記「〖敵〗」，保留疑讀標示。前版校記保留供查考。詳見 [逐項紀錄](errata-v0.2.1.json)。

Targeted AI image review with prior readings visible. This edition updates only the positions listed in [the errata](ERRATA-v0.2.1.md). Earlier review logs retain their historical readings. No full human or expert review has been conducted.

江戶時代醫家後藤艮山（1659–1733）的生平，在這冊漢文醫籍中留下兩種記述。香川修德撰寫墓誌銘，艮山之子後藤省另撰行狀，並在卷末記下父親的遺教。千葉大學所藏《養庵先生後藤君墓誌銘》可供對讀門人與家屬如何敘述醫家生平，以及醫學知識如何在師徒和家族間傳承。

全冊 34 幅均有圖源定位，提供含小字的逐欄本和移除行間訓點的漢文閱讀本，含 TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。未經人工全文校訂。

This volume brings together three accounts of the Edo-period physician Gotō Konzan (1659–1733). Kagawa Shūtoku composed the epitaph, and Konzan’s son wrote a biography and recorded his father’s teachings. The Chiba University copy of Yōan sensei Gotō-kun boshimei supports comparative study of medical biography, education and the transmission of knowledge in Japanese families and schools.

The dataset maps all 34 frames to the scans, with a marked transcription and a separate reading edition in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. No full human collation.

[書誌](https://kokusho.nijl.ac.jp/biblio/300055073) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055073/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055073-goto-konzan-epitaph)

## 閱讀與查證 · Reading and verification

[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- **墓誌銘** 第 3 幅左面至第 8 幅右面。題署香川修德。末段銘辭每欄上下各一句，逐欄本以全形空格標出段界，先讀同欄上下兩句。
- **行狀** 第 8 幅左面起，至第 23 幅。題署「子省」。
- **遺教** 第 24 幅左面起至第 32 幅。第 24、33 幅右面有透字，不依反面重錄。第 33 幅左面另有墨書，見幅註或逐欄本。
- 依千葉大學館題立目，篇題的異體另見逐欄本。參照[日本國會圖書館人名典據](https://id.ndl.go.jp/auth/ndlna/00269475)與[合刻本著錄](https://ci.nii.ac.jp/ncid/BB17929439)，未移用他本的刊年。

〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字或訓點，｜分隔並行小字，從右讀起。逐欄本保留旁訓，閱讀本略去夾註，原有疑讀照留。未加現代句讀。 共 455 個轉錄單位。第 29 幅左面末兩欄由初錄 L07 分為 L07 與 L08。例「008L01」是第八幅左面第一欄。各面從右向左。PDF 旁列段首欄號，分段供檢索，不推定為原書段落。小字位置採線性表示，少數細點與筆畫難以區分。〔㆐右〕與〔㆐左〕表示兩字間靠右或靠左的短豎，並非原書印有「右」「左」二字。㆑、㆒、㆓ 等為返點，片假名為旁訓，原圖可核左右位置。閱讀本刪去〔 〕及其內文，校勘請以逐欄本和原圖為準。

The epitaph begins at 003 L, the biography at 008 L and the teachings at 024 L. R and L mark faces. Columns are numbered from right to left. For the complete marked text, consult columns.txt or book.json. The reading text and PDF omit bracketed glosses. Marks 〖 〗 indicate uncertain readings and □ marks illegible text. In the marked edition 〔㆐右〕 and 〔㆐左〕 represent short vertical strokes at the right and left respectively. The edition uses Unicode kanbun marks. Small text is enclosed in 〔 〕 with ｜ between parallel parts.

- [small-text.tsv](small-text.tsv) 列 5269 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 55 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 54 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。baseRawUnit 和 baseRawStart 指向未分欄初稿，baseStart 依對位後各欄計，拆分事件則直接指原欄分界。 [初錄版](https://github.com/poplolioi11/chiba-300055073-goto-konzan-epitaph/releases/tag/v0.1.0)

## Methods

<p>獨立留存兩份 AI 讀稿，按實體欄逐幅回圖，檢查異讀、訓點、折邊、透印與空白面並保存校記。先右後左。逐欄本以括號標示可辨的小字，閱讀本另列漢文。密集旁訓的字形與歸屬仍可能有誤。</p><p>Two isolated AI readings were compared against each frame. Decisions cover variant readings, glosses, folds, show-through and blank faces. The marked text retains legible glosses and reading marks. A separate text supports continuous reading. Small marks may be missed or assigned to the wrong character.</p>

## Notes

<p>「養庵先生後藤君墓誌銘」（千葉大学附属図書館所蔵・提供）を翻刻・編集。 館藏號 76698。依館目立題，保留卷內異題。館目未標本冊刊年。影像另依館方條件使用。</p><p>Source DOI 10.20730/300055073, shelfmark 76698. The catalogue does not date this copy. No source images are included. This historical text is not clinical guidance.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《養庵先生後藤君墓誌銘》附行狀、遺教（千葉大學附屬圖書館亥鼻分館，國書 300055073） / Yōan sensei Gotō-kun boshimei — Epitaph, Biography and Teachings of the Japanese Physician Gotō Konzan*. v0.2.2. GitHub. https://github.com/poplolioi11/chiba-300055073-goto-konzan-epitaph/releases/tag/v0.2.2

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055073-goto-konzan-epitaph/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
