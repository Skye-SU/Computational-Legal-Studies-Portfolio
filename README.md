# Bilingual Legal Text Analysis: Matrimonial Property Judgments in the UK and China

- **Read Executed Notebook in Browser (No Setup Needed):** [Open via Jupyter nbviewer ↗](https://nbviewer.org/github/Skye-SU/Computational-Legal-Studies-Portfolio/blob/main/notebooks/01_legal_text_processing.ipynb)
- **Notebook & Visuals:** [`notebooks/01_legal_text_processing.ipynb`](notebooks/01_legal_text_processing.ipynb) · [`assets/`](assets/)

---

## Background

This repository contains an exploratory computational text-analysis extension of my Master's thesis at Lingnan University (*[Marital Property in Chinese Judgments & UK Precedents](https://commons.ln.edu.hk/soc605_stdwork/26/)*, selected as Outstanding Thesis).

Whereas the thesis used qualitative **Grounded Theory** coding (`NVivo 15`) on 101 Chinese divorce judgments alongside 20 stakeholder interviews and UK appellate precedents, this notebook builds a reproducible Python and `spaCy` pipeline across **166 court documents** (`55` England & Wales High Court Family Division HTML judgments and `111` Shanghai divorce PDF judgments) to examine how statutory principles appear in surface-level judicial vocabulary.

---

## Workflow Overview

### 1. Bilingual Corpus Construction (`Step 1`)
- **UK Judgments (`n = 55`):** Collected 2024 Family Division decisions (`EWHC/Fam`) from BAILII via `requests` and `BeautifulSoup` with academic rate-limiting (`mean length = 2,719 words`).
- **Chinese Judgments (`n = 111`):** Extracted full text from Shanghai trial-court divorce judgment PDFs using `pdfplumber` (`mean length = 921 words`), retaining `case_id`, `jurisdiction`, and `source_type` metadata in structured `pandas` tables.

### 2. Preprocessing & Feature Extraction (`Steps 2–3`)
- **Dual-Language NLP (`spaCy`):** Applied English lemmatization (`en_core_web_sm`) and Chinese word segmentation (`zh_core_web_sm`), stripping HTML/PDF formatting noise, paragraph numbering, and legal boilerplate stopwords.
- **Rule-Based & Dictionary Features:** Used regular expressions to extract monetary figures and division ratios, and constructed normalized dictionary term-frequency scores comparing welfare/needs vocabulary against tangible asset/property vocabulary.

### 3. Exploratory Lexical Comparison (`Steps 4–5`)

| England & Wales (`EWHC/Fam`, `n = 55`) | Shanghai Trial Courts (`n = 111`) |
|:---:|:---:|
| ![UK WordCloud](assets/wordcloud_uk.png) | ![China WordCloud](assets/wordcloud_cn.png) |
| Higher relative prominence of welfare and family-care terms (*child*, *needs*, *care*). | Higher relative prominence of tangible asset and transaction terms (*财产 / property*, *支付 / payment*, *房屋 / housing*). |

Descriptive two-sample comparisons (`Welch's t-test` and `Cohen's d`) summarize the divergence in dictionary term scores across the two corpora:

| Lexical Dimension | UK Mean (`n = 55`) | China Mean (`n = 111`) | `p`-value (Welch's *t*) | Effect Size (`Cohen's d`) |
|---|---:|---:|---:|---:|
| Needs & Welfare Terms | 3.12 | 0.45 | `< 0.0001` | `1.15` |
| Property & Asset Terms | 1.59 | 6.31 | `< 0.0001` | `0.70` |

---

## Scope & Methodological Caveats

- **Exploratory supplement, not standalone causal proof:** Cross-lingual dictionary counts capture surface lexical salience rather than full doctrinal reasoning. In particular, comparing reasoned English High Court judgments (`EWHC/Fam`) with concise Chinese first-instance divorce judgments reflects differences in **court hierarchy and judicial drafting conventions** alongside substantive statutory framing (*Matrimonial Causes Act 1973* vs. *PRC Civil Code*).
- **Data availability:** Step 1 downloads the UK HTML corpus directly from BAILII. Raw Chinese judgment PDFs are excluded from this public repository due to source redistribution constraints; placing local PDFs under `data/china_judgments/` reproduces the full bilingual run, while the notebook falls back gracefully to UK-only execution if local PDFs are absent.

---

## Reproduction

```bash
git clone https://github.com/Skye-SU/Computational-Legal-Studies-Portfolio.git
cd Computational-Legal-Studies-Portfolio
pip install -r requirements.txt
python -m spacy download en_core_web_sm
python -m spacy download zh_core_web_sm
jupyter notebook notebooks/01_legal_text_processing.ipynb
```
