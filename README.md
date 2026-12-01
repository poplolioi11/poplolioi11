# 曲宸宇 · Chen-Yu Chu

<img src="assets/research-focus.png" width="100%" alt="兩項研究主軸：數位人文（館藏影像與可追溯文本）和機器學習（光學文字辨識與模型評估）｜Digital humanities and machine learning">

我是臺灣的醫學生，目前的研究以**數位人文與機器學習**為主。我整理可回查底本的醫學史文獻，也探索古籍文字辨識、資料品質與模型評估。兩條研究線交會在一個問題：如何讓人看出一筆文字或一項結果來自哪裡、經過哪些核對，以及可以用到什麼程度。

I’m a medical student in Taiwan working across **digital humanities and machine learning**. I build source-linked historical medical corpora and explore how to evaluate text recognition on historical documents. I aim to make each result traceable to its source, checks, and limits of use.

[ORCID](https://orcid.org/0009-0003-9738-6914) · [Zenodo 研究成果｜Research outputs](https://zenodo.org/search?q=creators.orcid%3A%220009-0003-9738-6914%22) · [Hugging Face 模型｜Models](https://huggingface.co/models?author=poplolioi11)

## 數位人文｜Digital humanities

研究重點是東亞醫學史與漢文文獻的數位轉錄。我用館藏識別碼和影像位置連結轉錄文字，保存疑讀、改讀及版本紀錄，讓讀者能回查底本。我發布可讀文字與 JSON／TEI 結構資料，並在各版本標註覆核範圍與重用條件。

I work on East Asian medical history and Literary Sinitic texts. My datasets link transcriptions to collection images and document uncertain readings, corrections, and review coverage in versioned text, JSON, and TEI.

- [醫學史文獻索引｜Medical history collections](projects/medical-history.md) · 依底本與發行版查閱醫學史、醫療照護與慈善史材料。
- [《醫林蒙求》｜Irin mōgyū](https://github.com/poplolioi11/irin-mogyu-kyoto-rb00001220) · 京都大學藏本的附圖像定位轉錄，保留訓點、疑讀與覆核資訊。
- [《一本堂醫事說約》｜Ippondō iji setsuyaku](https://github.com/poplolioi11/ippondo-iji-setsuyaku-kyoto-rb00000467) · 依版面與原圖定位整理文字、句讀與訓點。
- [《司天考驗圖》｜Si tian kao yan tu](https://github.com/poplolioi11/ms-chin-c25-sitian-kaoyantu) · 以圖文區域定位整理天文史手稿，供對讀與檢索。

<a href="https://yigua.art/"><img src="assets/yigua.jpg" width="460" alt="一卦網站首頁，呈現卦象與原典的閱讀入口｜Yigua, an interface for reading hexagrams and source texts"></a>

[一卦｜Yigua](https://yigua.art/) 將《周易》底本、卦象與閱讀介面接在一起。網站獲 [CSS Design Awards Special Kudos](https://www.cssdesignawards.com/sites/yi-gua/50511/)。

## 機器學習｜Machine learning

目前著重古籍光學文字辨識（OCR）與評估方法，關注直排版面、異體字與罕字造成的誤讀，以及怎麼用獨立保留的資料檢驗修正能否泛化。另以強化學習課程專案練習訓練、整理評估設定、保留測試與發布模型。

My focus is historical-document OCR and model evaluation, including failure analysis for vertical layouts, variant characters and rare glyphs. In reinforcement-learning coursework, I publish checkpoints and evaluation records and use held-out seeds to examine performance.

- [Space Invaders · DQN](https://huggingface.co/poplolioi11/deep-rl-unit3-atari-20261105) · 課程實驗的模型與逐回合評估資料。
- [LunarLander · PPO](https://huggingface.co/poplolioi11/deep-rl-unit1-ppo-LunarLander-v2-20261105) · 訓練設定、模型權重與評估紀錄。

<a href="https://huggingface.co/poplolioi11/deep-rl-unit3-atari-20261105"><img src="assets/space-invaders-holdout.png" width="620" alt="Space Invaders DQN 課程實驗的 100 個保留回合回報分布，平均 265.6 分｜Distribution of 100 held-out episode returns, mean 265.6 points"></a>

## 自然科學與其他探索｜Further interests

目前從公開天文觀測資料切入，分析光變曲線、估計凌日時間，並比較不同測光方法的結果。另保留[二元替換圖的數學研究](https://doi.org/10.5281/zenodo.23615596)、[臺灣公共圖書館統計](https://github.com/poplolioi11/tw-public-library-statistics)與[公立館保存修護索引](https://github.com/poplolioi11/tw-public-museum-conservation)作為跨領域專案。

I’m also exploring observational astronomy through public light curves and transit-timing analysis. My other work includes combinatorics and source-linked public data on Taiwan’s libraries and museum conservation.

## 研究方法與能力｜Methods and skills

| 能力｜Skill | 怎麼應用｜In practice |
| --- | --- |
| 文獻溯源與資料整理 · Source tracing and data curation | 以館藏識別碼、影像定位、疑讀與版本固定文本證據，輸出可閱讀及可運算的格式。 Link text units to collection sources and release them in readable and structured formats. |
| 實驗設計與結果核對 · Evaluation and error analysis | 記錄環境、設定、保留資料與指標，查結果是否受資料切分或處理方式影響。 Record run settings and test splits and check how processing choices affect results. |
| 公開交付與協作 · Open research and collaboration | 發布版本化資料、模型與方法說明，曾為 [MUI X 臺灣繁中語系](https://github.com/mui/mui-x/pull/24091)和 [VS Code CSS 補全](https://github.com/microsoft/vscode-css-languageservice/pull/541)提交已合併的修改。 Publish versioned research outputs and contribute fixes to upstream projects. |

## 課程證書與驗證｜Course credentials

<a href="https://github.com/poplolioi11/poplolioi11/blob/main/assets/certificates/previews/huggingface-deep-rl-excellence-2026-11-05.jpg"><img src="assets/certificates/previews/huggingface-deep-rl-excellence-2026-11-05.jpg" width="288" alt="Hugging Face 深度強化學習課程優秀結業證書｜Deep Reinforcement Learning Certificate of Excellence"></a>

- **Hugging Face · Deep Reinforcement Learning** — 優秀結業證書｜Certificate of Excellence. [開啟 PDF｜View PDF](assets/certificates/huggingface-deep-rl-excellence-2026-11-05.pdf) · [發證名單｜Issuer record](https://huggingface.co/datasets/huggingface-projects/Deep-RL-Course-Certification/blob/7eea1febf8fdc6533b2d5092fa29b4eea35e4b20/certified_users.csv#L2)
- **Kaggle · Intermediate Machine Learning / Computer Vision** — 課程完成證書｜Course completion. [中階機器學習](https://www.kaggle.com/learn/certification/poplolioi11/intermediate-machine-learning) · [電腦視覺](https://www.kaggle.com/learn/certification/poplolioi11/computer-vision)

[所有證書、圖片預覽與官方驗證｜All credentials, previews and issuer links](assets/certificates/README.md)
