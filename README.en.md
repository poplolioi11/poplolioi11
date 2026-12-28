<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/field-vermilion.jpg">
  <img src="assets/field-indigo.jpg" width="100%" alt="Chen-Yu Chu · 曲宸宇">
</picture>

**[繁體中文](README.md)**　 [ORCID](https://orcid.org/0009-0003-9738-6914) · [Zenodo](https://zenodo.org/search?q=creators.orcid%3A%220009-0003-9738-6914%22) · [Hugging Face](https://huggingface.co/models?author=poplolioi11)

I’m Chen-Yu Chu, a medical student in Taiwan. I transcribe historical medical texts from East Asia and study how machines read old books. I also write software, carve seals and take photographs.

I want readers to be able to trace a character back to the page it came from, or a number back to the source that reported it.

## Reading old books

**How did a Chinese medical book spell “coffee” in 1871?** In my [transcription of *Xi yao lue shi*](https://github.com/poplolioi11/bodleian-sinica1798-xiyao-lueshi-1871/blob/a3db20b42a317cb55e42132d7aa31a1bfb892367/book.txt#L8091-L8095), the entry reads 架啡. Is that first character a historical spelling or a transcription error? To tell the difference, we need the original page.

In my digital humanities work, I link AI-assisted transcriptions to library images and record uncertain readings and corrections. Each release explains which passages have been checked. Drafts can still contain errors.

- [*Irin mōgyū*](https://github.com/poplolioi11/irin-mogyu-kyoto-rb00001220) · Reading marks in a Kyoto University copy show how Japanese readers approached a medical text in Literary Chinese.
- [*Ippondō iji setsuyaku*](https://github.com/poplolioi11/ippondo-iji-setsuyaku-kyoto-rb00000467) · Compare punctuation and reading marks with their positions on the page.
- [*Si tian kao yan tu*](https://github.com/poplolioi11/ms-chin-c25-sitian-kaoyantu) · Explore the relationship between diagrams and text in an astronomical manuscript.

[Browse the medical history collections →](projects/medical-history.md)

## Models and observations

**Text recognition** · Where does OCR stumble on vertical text, variant forms and rare characters? I test corrections on material set aside in advance to see whether they carry over to other books.

**Reinforcement learning** · How consistent is a trained agent from one game to the next? My coursework includes [episode scores for Space Invaders](https://huggingface.co/poplolioi11/deep-rl-unit3-atari-20261105) and [model weights and evaluations for LunarLander](https://huggingface.co/poplolioi11/deep-rl-unit1-ppo-LunarLander-v2-20261105).

<details>
<summary>See the distribution of scores across 100 Space Invaders episodes</summary>

<a href="https://huggingface.co/poplolioi11/deep-rl-unit3-atari-20261105"><img src="assets/space-invaders-holdout.png" width="620" alt="Space Invaders DQN scores over 100 held-out episodes, with a mean of 265.6"></a>

I used DQN for Space Invaders and PPO for LunarLander. Both model pages include training settings, weights and evaluation records.

</details>

**Astronomy and mathematics** · I estimate planetary transit times from public light curves and compare photometry methods. I also study [binary substitution graphs](https://doi.org/10.5281/zenodo.23615596).

## Open data and software

[Explore library lending trends](https://poplolioi11.github.io/tw-public-library-statistics/?profile=national-ncl-book-loans-panel&from=2020&to=2024) or download the [Taiwan public library statistics](https://github.com/poplolioi11/tw-public-library-statistics). My [museum conservation index](https://github.com/poplolioi11/tw-public-museum-conservation) preserves each museum’s terms, units and page references so readers can compare annual reports.

**Selected changes merged upstream**

- [Choices.js](https://github.com/Choices-js/Choices/pull/1459) · Fixed a case where an option looked selected but its value was missing from submitted form data.
- [VS Code CSS](https://github.com/microsoft/vscode-css-languageservice/pull/541) · Corrected completion snippets for XYZ color spaces.
- [MUI X](https://github.com/mui/mui-x/pull/24091) · Revised Traditional Chinese interface text for Taiwan.

## Type and image

When I carve a seal, I look at the spaces between the characters. On a screen, those gaps help set the pace of reading.

[Yigua](https://yigua.art/) uses hexagrams to guide readers through the *Book of Changes*. It received [Special Kudos from CSS Design Awards](https://www.cssdesignawards.com/sites/yi-gua/50511/). [Gosanke Koi](https://github.com/poplolioi11/gosanke-koi) draws fish, ripples and bubbles with ASCII characters.

<details>
<summary>View Yigua and Gosanke Koi side by side</summary>

<a href="https://yigua.art/"><img src="assets/yigua.jpg" width="47%" alt="Yigua, a reading interface for the Book of Changes"></a> <a href="https://poplolioi11.github.io/gosanke-koi/"><img src="assets/gosanke-koi.jpg" width="50%" alt="Gosanke Koi, fish and ripples drawn with ASCII characters"></a>

</details>

---

<details>
<summary><strong>Methods and data formats</strong></summary>

I use shelfmarks and image coordinates to locate text, track uncertain readings and record revisions across releases. I publish readable text alongside JSON and TEI XML, with reuse terms for each version.

For model experiments I record the environment, training settings, data splits and metrics. In my reinforcement learning coursework I evaluate on held-out seeds and publish checkpoints and episode logs.

</details>

<details>
<summary><strong>Course credentials and verification</strong></summary>

<a href="https://github.com/poplolioi11/poplolioi11/blob/main/assets/certificates/previews/huggingface-deep-rl-excellence-2026-11-05.jpg"><img src="assets/certificates/previews/huggingface-deep-rl-excellence-2026-11-05.jpg" width="288" alt="Hugging Face Deep Reinforcement Learning Certificate of Excellence"></a>

- **Hugging Face** · Deep Reinforcement Learning, Certificate of Excellence · [PDF](assets/certificates/huggingface-deep-rl-excellence-2026-11-05.pdf) · [Issuer record](https://huggingface.co/datasets/huggingface-projects/Deep-RL-Course-Certification/blob/7eea1febf8fdc6533b2d5092fa29b4eea35e4b20/certified_users.csv#L2)
- **Kaggle** · [Intermediate Machine Learning](https://www.kaggle.com/learn/certification/poplolioi11/intermediate-machine-learning) · [Computer Vision](https://www.kaggle.com/learn/certification/poplolioi11/computer-vision)

[All credentials and issuer links →](assets/certificates/README.md)

</details>
