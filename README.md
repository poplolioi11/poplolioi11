<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/field-vermilion.jpg">
  <img src="assets/field-indigo.jpg" width="100%" alt="曲宸宇 · Chen-Yu Chu">
</picture>

**[English](README.en.md)**　 [ORCID](https://orcid.org/0009-0003-9738-6914) · [Zenodo](https://zenodo.org/search?q=creators.orcid%3A%220009-0003-9738-6914%22) · [Hugging Face](https://huggingface.co/models?author=poplolioi11)

我是曲宸宇，在臺灣讀醫學。我整理東亞醫學史文獻，研究機器如何辨讀古書，也寫程式、刻印、拍照。我希望讀者能從一個字回到原頁，從一個數字找到它的出處。

I’m Chen-Yu Chu, a medical student in Taiwan. I work with historical medical texts, machine learning and open data. I also carve seals, take photographs and contribute to open source.

## 數位人文 · 古書裡的字

**一百多年前，Coffee 怎麼譯？** 1871 年《西藥略釋》的[轉錄稿](https://github.com/poplolioi11/bodleian-sinica1798-xiyao-lueshi-1871/blob/a3db20b42a317cb55e42132d7aa31a1bfb892367/book.txt#L8091-L8095)裡，Coffee 對應的是「架啡」。這個「架」是當時的譯字，還是辨識時的誤讀？得回到原頁才能判斷。

我用 AI 輔助轉錄，標出原圖位置，記下疑讀與修訂。每一版都列出核對過的範圍，未校訂的文字仍可能有誤。

- [《醫林蒙求》](https://github.com/poplolioi11/irin-mogyu-kyoto-rb00001220)　從京都大學藏本的訓點，看日本讀者如何讀漢文醫書。
- [《一本堂醫事說約》](https://github.com/poplolioi11/ippondo-iji-setsuyaku-kyoto-rb00000467)　對照原圖，細讀句讀、訓點與版面。
- [《司天考驗圖》](https://github.com/poplolioi11/ms-chin-c25-sitian-kaoyantu)　對照天文手稿中圖像與文字的位置。

[查閱醫學史文獻索引 →](projects/medical-history.md)

## 辨識與觀測

**古籍辨識**　直排、異體字與罕字是光學文字辨識（OCR）的難題。我用預先留出的書頁，檢查修正能否適用於其他書。

**強化學習**　模型每次都玩得一樣好嗎？可查閱 [Space Invaders 的逐局成績](https://huggingface.co/poplolioi11/deep-rl-unit3-atari-20261105) 和 [LunarLander 的模型與評估紀錄](https://huggingface.co/poplolioi11/deep-rl-unit1-ppo-LunarLander-v2-20261105)。

<details>
<summary>看 Space Invaders 的 100 局成績分布</summary>

<a href="https://huggingface.co/poplolioi11/deep-rl-unit3-atari-20261105"><img src="assets/space-invaders-holdout.png" width="620" alt="DQN 模型在 100 個保留回合的得分分布，平均 265.6 分"></a>

這兩份課程實驗分別用 DQN 玩 Space Invaders，用 PPO 玩 LunarLander。模型頁附訓練設定、權重與評估紀錄。

</details>

**天文與數學**　我用公開的光變曲線估計行星凌日的時間，比較測光方法對結果的影響。另有一份[二元替換圖的組合數學研究](https://doi.org/10.5281/zenodo.23615596)。

## 公共資料與開源協作

[臺灣公共圖書館統計](https://github.com/poplolioi11/tw-public-library-statistics)可查[借閱趨勢](https://poplolioi11.github.io/tw-public-library-statistics/?profile=national-ncl-book-loans-panel&from=2020&to=2024)，也可下載資料。[公立館保存修護索引](https://github.com/poplolioi11/tw-public-museum-conservation)保留各館年報的原詞、單位與頁碼。

**開源專案採用的修正**

- [Choices.js](https://github.com/Choices-js/Choices/pull/1459)　修正畫面仍顯示已選項目，送出表單時卻遺失該值的問題。
- [VS Code CSS](https://github.com/microsoft/vscode-css-languageservice/pull/541)　修正 XYZ 色彩空間的程式碼補全範本。
- [MUI X](https://github.com/mui/mui-x/pull/24091)　調整臺灣繁體中文介面用語。

## 文字與畫面

刻印時，我留意字與字之間的空隙。做網頁時，我也在意留白怎麼改變閱讀的節奏。

[一卦](https://yigua.art/)讓讀者循卦象讀《周易》，獲 [CSS Design Awards Special Kudos](https://www.cssdesignawards.com/sites/yi-gua/50511/)。[御三家錦鯉](https://github.com/poplolioi11/gosanke-koi)用 ASCII 字元畫出魚、水波和氣泡。

<details>
<summary>展開《一卦》與《御三家錦鯉》的畫面</summary>

<a href="https://yigua.art/"><img src="assets/yigua.jpg" width="47%" alt="一卦，從卦象進入《周易》原文"></a> <a href="https://poplolioi11.github.io/gosanke-koi/"><img src="assets/gosanke-koi.jpg" width="50%" alt="御三家錦鯉，以 ASCII 字元畫出錦鯉與水波"></a>

</details>

---

<details>
<summary><strong>研究方法與資料格式</strong></summary>

文獻資料以館藏識別碼和原圖位置標記來源，保留疑讀、修訂與版本，提供可閱讀的文字和 JSON、TEI XML 等格式。各版本分別列出重用條件。

模型實驗記錄執行環境、訓練設定、資料切分與評估指標。強化學習課程另以保留的隨機種子測試，並公開模型及逐回合紀錄。

</details>

<details>
<summary><strong>課程證書與驗證</strong></summary>

<a href="https://github.com/poplolioi11/poplolioi11/blob/main/assets/certificates/previews/huggingface-deep-rl-excellence-2026-11-05.jpg"><img src="assets/certificates/previews/huggingface-deep-rl-excellence-2026-11-05.jpg" width="288" alt="Hugging Face 深度強化學習課程優秀結業證書"></a>

- **Hugging Face**　深度強化學習優秀結業證書 · [PDF](assets/certificates/huggingface-deep-rl-excellence-2026-11-05.pdf) · [發證名單](https://huggingface.co/datasets/huggingface-projects/Deep-RL-Course-Certification/blob/7eea1febf8fdc6533b2d5092fa29b4eea35e4b20/certified_users.csv#L2)
- **Kaggle**　[中階機器學習](https://www.kaggle.com/learn/certification/poplolioi11/intermediate-machine-learning) · [電腦視覺](https://www.kaggle.com/learn/certification/poplolioi11/computer-vision)

[所有證書與官方驗證 →](assets/certificates/README.md)

</details>
