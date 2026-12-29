<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/field-vermilion.jpg">
  <img src="assets/field-indigo.jpg" width="100%" alt="Chen-Yu Chu · 曲宸宇">
</picture>

**ROC Medical One｜Rare books · History of medicine · Seal carving · Photography**

**Selected work**　[Xi yao lue shi](https://github.com/poplolioi11/bodleian-sinica1798-xiyao-lueshi-1871) · [FFS Atelier](https://github.com/poplolioi11/ffs-atelier) · [Lean 4 proof](https://github.com/poplolioi11/binary-word-parity-lean)

**[繁體中文](README.md)**　 [ORCID](https://orcid.org/0009-0003-9738-6914) · [Zenodo](https://zenodo.org/search?q=creators.orcid%3A%220009-0003-9738-6914%22) · [Hugging Face](https://huggingface.co/models?author=poplolioi11)

**[Historical texts and sources →](projects/historical-sources.md)**  
Find medical texts, classics, astronomical manuscripts and records of care by subject.

## Research and data

- **Digital humanities** · [Medical history](projects/medical-history.md) · [Illustrated Analects](https://github.com/poplolioi11/kyoto-rb00009915-lunyu-xiangdang-tujie-1812) · [Dianshizhai Pictorial](https://github.com/poplolioi11/bsb-dianshizhai-hospital-care-1886)
- **Historical OCR and collation** · Rare and variant characters, and how well corrections transfer across books. [Fourteen or Forty-Four?](https://datasetcatalog.nlm.nih.gov/dataset?q=0003563146)
- **Astronomy** · I use public light curves to study transit timing and depth, comparison star selection, photometry methods and eclipsing binaries.
- **Combinatorics** · [Isomorphisms of binary rewrite graphs](https://doi.org/10.5281/zenodo.23615596) · [Parity imbalance](https://github.com/poplolioi11/binary-word-parity-lean) · [Quadratic and cubic cases](https://github.com/poplolioi11/binary-avoidance-polynomial-parity)
- **Taiwan open data** · [Public libraries](https://github.com/poplolioi11/tw-public-library-statistics) · [Lending trends](https://poplolioi11.github.io/tw-public-library-statistics/?profile=national-ncl-book-loans-panel&from=2020&to=2024) · [Museum conservation](https://github.com/poplolioi11/tw-public-museum-conservation)

## Software and design

- **Drawing** · [FFS Atelier](https://github.com/poplolioi11/ffs-atelier) draws formulas, photos and SVGs one stroke at a time.
- **Web projects** · [Yigua (website)](https://yigua.art/) · [Gosanke Koi](https://poplolioi11.github.io/gosanke-koi/) · [Yunlong](https://github.com/poplolioi11/yunlong) · [Rain Lake](https://github.com/poplolioi11/rain-lake)
- **Reinforcement learning** · Coursework in [Space Invaders (DQN)](https://huggingface.co/poplolioi11/deep-rl-unit3-atari-20261105) and [LunarLander (PPO)](https://huggingface.co/poplolioi11/deep-rl-unit1-ppo-LunarLander-v2-20261105).
- **Merged contributions** · [Choices.js form data](https://github.com/Choices-js/Choices/pull/1459) · [VS Code CSS completions](https://github.com/microsoft/vscode-css-languageservice/pull/541) · [MUI X translation](https://github.com/mui/mui-x/pull/24091)

<a href="https://yigua.art/"><img src="https://raw.githubusercontent.com/poplolioi11/poplolioi11/main/assets/yigua.jpg" width="620" alt="Yigua · Read the Yijing through its hexagrams"></a>

[Yigua · Read the Yijing through its hexagrams →](https://yigua.art/)

---

<details>
<summary><strong>Selected texts and transcription notes</strong></summary>

- [*Xi yao lue shi*](https://github.com/poplolioi11/bodleian-sinica1798-xiyao-lueshi-1871) · Chinese and English drug names from 1871. See [架啡 and Coffee in the transcription](https://github.com/poplolioi11/bodleian-sinica1798-xiyao-lueshi-1871/blob/a3db20b42a317cb55e42132d7aa31a1bfb892367/book.txt#L8091-L8095).
- [*Irin mōgyū*](https://github.com/poplolioi11/irin-mogyu-kyoto-rb00001220) · Japanese reading marks in Kyoto University’s copy of a medical text in Literary Chinese.
- [*Ippondō iji setsuyaku*](https://github.com/poplolioi11/ippondo-iji-setsuyaku-kyoto-rb00000467) · Punctuation and reading marks linked to the page images.
- [*Si tian kao yan tu*](https://github.com/poplolioi11/ms-chin-c25-sitian-kaoyantu) · Diagrams and text in an astronomical manuscript.
- [James Legge’s *Yî King*](https://github.com/poplolioi11/yigua-legge-1882) · 450 passages from the 1882 English translation.

Alongside medical texts, I work with hospital reports, charity ledgers, [Korean royal maternity diaries](https://github.com/poplolioi11/aks-k2-3619-v01-royal-maternity-diary), [a directory of Edo physicians](https://github.com/poplolioi11/chiba-300055488-edo-ika-jinmeiroku) and [an account of music lessons in an asylum](https://github.com/poplolioi11/brierre-de-boismont-asylum-music-1860).

Does a passage in *Qi zheng lüe shu* read fourteen or forty-four? The [supplement](https://zenodo.org/records/25193741) records 32 editorial decisions across 31 passages in two copies, including cases where the evidence is too thin to settle a reading. [NLM catalog](https://datasetcatalog.nlm.nih.gov/dataset?q=0003563146)

My AI-assisted transcriptions include shelfmarks, image locations, uncertain readings and revisions. Each release lists its review coverage and reuse terms. Please check unverified passages against the original pages before citing them. Formats include TXT, JSON and TEI XML.

</details>

<details>
<summary><strong>Datasets and merged changes</strong></summary>

The library data cover branches, holdings and circulation, with [Excel, CSV, Parquet, JSONL and SQLite downloads](https://github.com/poplolioi11/tw-public-library-statistics/releases/tag/v0.13.0). The museum index records the terms, units and page numbers in each annual report.

- **Choices.js** · Fixed a case where a grouped option appeared selected but its value was missing from the submitted form.
- **VS Code CSS** · Corrected completion snippets for XYZ color spaces.
- **MUI X** · Revised Traditional Chinese interface text for Taiwan.

</details>

<details>
<summary><strong>Reinforcement learning results</strong></summary>

The model pages include training environments, parameters, weights and evaluations on held-out seeds. The chart shows scores for 100 Space Invaders episodes, with a mean of 265.6.

<a href="https://huggingface.co/poplolioi11/deep-rl-unit3-atari-20261105"><img src="assets/space-invaders-holdout.png" width="620" alt="Space Invaders DQN scores over 100 held-out episodes, with a mean of 265.6"></a>

</details>

<details>
<summary><strong>Web project previews</strong></summary>

<a href="https://yigua.art/"><img src="assets/yigua.jpg" width="47%" alt="Yigua, a reading interface for the Book of Changes"></a> <a href="https://poplolioi11.github.io/gosanke-koi/"><img src="assets/gosanke-koi.jpg" width="50%" alt="Gosanke Koi, fish and ripples drawn with ASCII characters"></a>

Yigua received [Special Kudos from CSS Design Awards](https://www.cssdesignawards.com/sites/yi-gua/50511/). The [Gosanke Koi source code](https://github.com/poplolioi11/gosanke-koi) covers fish movement, ripples and bubbles.

</details>

<details>
<summary><strong>Course credentials and verification</strong></summary>

<a href="https://github.com/poplolioi11/poplolioi11/blob/main/assets/certificates/previews/huggingface-deep-rl-excellence-2026-11-05.jpg"><img src="assets/certificates/previews/huggingface-deep-rl-excellence-2026-11-05.jpg" width="288" alt="Hugging Face Deep Reinforcement Learning Certificate of Excellence"></a>

- **Hugging Face** · Deep Reinforcement Learning, Certificate of Excellence · [PDF](assets/certificates/huggingface-deep-rl-excellence-2026-11-05.pdf) · [Issuer record](https://huggingface.co/datasets/huggingface-projects/Deep-RL-Course-Certification/blob/7eea1febf8fdc6533b2d5092fa29b4eea35e4b20/certified_users.csv#L2)
- **Kaggle** · [Intermediate Machine Learning](https://www.kaggle.com/learn/certification/poplolioi11/intermediate-machine-learning) · [Computer Vision](https://www.kaggle.com/learn/certification/poplolioi11/computer-vision)

[All credentials and issuer links →](assets/certificates/README.md)

</details>

<details>
<summary><strong>My role</strong></summary>

I choose the questions, sources, methods and tools, shape the design and take part in screening, testing and proofreading. The role of AI varies by project. Each repository describes the work behind the transcriptions, software or proofs and what has been checked.

</details>
