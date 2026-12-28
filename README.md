<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/field-vermilion.jpg">
  <img src="assets/field-indigo.jpg" width="100%" alt="曲宸宇 · Chen-Yu Chu">
</picture>

**[English](README.en.md)**　 [ORCID](https://orcid.org/0009-0003-9738-6914) · [Zenodo](https://zenodo.org/search?q=creators.orcid%3A%220009-0003-9738-6914%22) · [Hugging Face](https://huggingface.co/models?author=poplolioi11)

我是曲宸宇，在臺灣讀醫學。平常整理古醫書、寫程式，也刻印、拍照。

## 研究與資料

- **數位人文**　[醫學史文獻索引](projects/medical-history.md) · 醫書、醫院年報與慈善機構帳冊。
- **古籍辨識**　分析 OCR 讀錯的異體字與罕字，測試同一套修正能否用在不同古籍上。
- **天文**　用公開光變曲線估計行星凌日時間，比較不同測光方法的結果。
- **組合數學**　[二元替換圖的同構問題](https://doi.org/10.5281/zenodo.23615596) · 英文研究稿與證明。
- **臺灣公共資料**　[公共圖書館統計](https://github.com/poplolioi11/tw-public-library-statistics) · [借閱趨勢圖](https://poplolioi11.github.io/tw-public-library-statistics/?profile=national-ncl-book-loans-panel&from=2020&to=2024) · [公立館保存修護索引](https://github.com/poplolioi11/tw-public-museum-conservation)

## 程式與設計

- **強化學習**　課程實驗 · [Space Invaders（DQN）](https://huggingface.co/poplolioi11/deep-rl-unit3-atari-20261105) · [LunarLander（PPO）](https://huggingface.co/poplolioi11/deep-rl-unit1-ppo-LunarLander-v2-20261105)
- **開源貢獻**　已合併的修正 · [Choices.js 表單](https://github.com/Choices-js/Choices/pull/1459) · [VS Code 色彩補全](https://github.com/microsoft/vscode-css-languageservice/pull/541) · [MUI X 繁中翻譯](https://github.com/mui/mui-x/pull/24091)
- **網頁創作**　[一卦](https://yigua.art/) · 循卦象讀《周易》。[御三家錦鯉](https://poplolioi11.github.io/gosanke-koi/) · 用 ASCII 字元畫魚和水波。

---

<details>
<summary><strong>古籍選讀與轉錄說明</strong></summary>

- [《西藥略釋》](https://github.com/poplolioi11/bodleian-sinica1798-xiyao-lueshi-1871)　1871 年的中英藥名對照。[轉錄稿中「架啡」與 Coffee 的位置](https://github.com/poplolioi11/bodleian-sinica1798-xiyao-lueshi-1871/blob/a3db20b42a317cb55e42132d7aa31a1bfb892367/book.txt#L8091-L8095)。
- [《醫林蒙求》](https://github.com/poplolioi11/irin-mogyu-kyoto-rb00001220)　京都大學藏本，保留日本讀者訓讀漢文的標記。
- [《一本堂醫事說約》](https://github.com/poplolioi11/ippondo-iji-setsuyaku-kyoto-rb00000467)　醫書的句讀、訓點與原圖位置。
- [《司天考驗圖》](https://github.com/poplolioi11/ms-chin-c25-sitian-kaoyantu)　天文手稿的圖文對照。
- [理雅各英譯《易經》](https://github.com/poplolioi11/yigua-legge-1882)　1882 年版，收錄卦爻辭等 450 段英譯。

直排古籍的辨識涉及版面、讀序和字形。轉錄使用 AI 輔助，保留館藏編號、原圖位置、疑讀與修訂紀錄。各版列出核對範圍和重用條件。未校訂的文字仍可能有誤，引用前請核對原頁。資料格式包括 TXT、JSON 和 TEI XML。

</details>

<details>
<summary><strong>公共資料與開源修正摘要</strong></summary>

圖書館統計涵蓋館數、館藏和借閱量，可下載 CSV、JSONL 或 SQLite。保存修護索引保留各館年報的用詞、單位與頁碼。

- **Choices.js**　修正群組內的選項仍顯示已選取，送出表單時卻遺失該值的問題。
- **VS Code CSS**　修正 XYZ 色彩空間的程式碼補全範本。
- **MUI X**　調整臺灣繁體中文介面用語。

</details>

<details>
<summary><strong>強化學習實驗與成績圖</strong></summary>

模型頁附訓練環境、參數、權重與評估紀錄。測試使用預先留出的隨機種子。下圖為 Space Invaders 的 100 局測試成績，平均 265.6 分。

<a href="https://huggingface.co/poplolioi11/deep-rl-unit3-atari-20261105"><img src="assets/space-invaders-holdout.png" width="620" alt="DQN 模型在 100 個保留回合的得分分布，平均 265.6 分"></a>

</details>

<details>
<summary><strong>網頁作品預覽</strong></summary>

<a href="https://yigua.art/"><img src="assets/yigua.jpg" width="47%" alt="一卦，從卦象進入《周易》原文"></a> <a href="https://poplolioi11.github.io/gosanke-koi/"><img src="assets/gosanke-koi.jpg" width="50%" alt="御三家錦鯉，以 ASCII 字元畫出錦鯉與水波"></a>

《一卦》獲 [CSS Design Awards Special Kudos](https://www.cssdesignawards.com/sites/yi-gua/50511/)。[《御三家錦鯉》原始碼](https://github.com/poplolioi11/gosanke-koi)包含魚群游動、水波與氣泡的模擬。

</details>

<details>
<summary><strong>課程證書與驗證</strong></summary>

<a href="https://github.com/poplolioi11/poplolioi11/blob/main/assets/certificates/previews/huggingface-deep-rl-excellence-2026-11-05.jpg"><img src="assets/certificates/previews/huggingface-deep-rl-excellence-2026-11-05.jpg" width="288" alt="Hugging Face 深度強化學習課程優秀結業證書"></a>

- **Hugging Face**　深度強化學習優秀結業證書 · [PDF](assets/certificates/huggingface-deep-rl-excellence-2026-11-05.pdf) · [發證名單](https://huggingface.co/datasets/huggingface-projects/Deep-RL-Course-Certification/blob/7eea1febf8fdc6533b2d5092fa29b4eea35e4b20/certified_users.csv#L2)
- **Kaggle**　[中階機器學習](https://www.kaggle.com/learn/certification/poplolioi11/intermediate-machine-learning) · [電腦視覺](https://www.kaggle.com/learn/certification/poplolioi11/computer-vision)

[所有證書與官方驗證 →](assets/certificates/README.md)

</details>
