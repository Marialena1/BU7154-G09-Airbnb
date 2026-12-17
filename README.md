# What Predicts Successful Airbnb Bookings? Sydney and Buenos Aires

Group project for **BU7154 Foundations of Business Analytics**, Trinity Business School, Trinity College Dublin.
Group 09 (random seed `BU7154G09`).

Airbnb does not publish bookings, so we use the number of reviews a listing has as a proxy for bookings and ask which
listing and host features go with more reviews, in two cities: **Sydney** (English-speaking) and **Buenos Aires**
(mostly Spanish-speaking). The analysis uses count models (Poisson and Negative Binomial), text-mining variables built
from reviews and listing descriptions, robustness checks (log-linear OLS and a hurdle model) and a pooled two-city
comparison.

This repository holds the code and the executed notebooks, with all outputs, as evidence of the results reported in
the group report.

## Contents

| File | What it is |
|---|---|
| `notebooks/Airbnb_Project_Guided_Sydney.ipynb` | Full analysis for Sydney (Steps 1 to 7), run in Google Colab |
| `notebooks/Airbnb_Project_Guided_Buenos_Aires.ipynb` | Full analysis for Buenos Aires (Steps 1 to 7), plus the two-city comparison (pooled model with city interactions) and the report figures |
| `translation/Translation_Buenos_Aires.ipynb` | Translation of a random sample of Buenos Aires reviews into English, run locally in Python |

The notebooks follow the course's guided notebook: the lecturer's instructions and questions are kept, and each
"Questions for your report" cell holds our answers.

## Data

Data come from [Inside Airbnb](https://insideairbnb.com/get-the-data/) (`listings.csv.gz` and `reviews.csv.gz`
for each city). The raw files are not included here because of their size; download them from Inside Airbnb.

| City | Inside Airbnb snapshot | Downloaded | Listings | Reviews |
|---|---|---|---|---|
| Sydney | 16 September 2026 | 27 October 2026 | 20,833 | 829,163 |
| Buenos Aires | 23 September 2026 | 29 October 2026 | 29,753 | about 1.2 million |

Both cities are below the 50,000-listing limit, so no listings were sampled out. Column meanings follow the
Inside Airbnb Data Dictionary (listings detail, version 4.3).

`desc_concreteness` also needs the concreteness ratings of Brysbaert, Warriner and Kuperman (2014)
(`Concreteness_ratings_Brysbaert_et_al_BRM.txt`), available from the authors.

## How to run the analysis notebooks

1. In Google Drive, create `MyDrive/airbnb_project/Sydney/` and `MyDrive/airbnb_project/Buenos_Aires/` and put each
   city's two Inside Airbnb files (and the concreteness ratings) in its folder. For Buenos Aires, also add the
   translated review file produced by `translation/Translation_Buenos_Aires.ipynb`.
2. Open the notebook in Google Colab and run the **Settings** cell first (it mounts Google Drive).
3. Run the cells in order. Each step saves its output to Drive, so later steps can be rerun without the earlier ones.
4. **Do not rerun these cells**, which created samples that were later coded by hand or used during development
   (each has a note above it in the notebook):
   - **Cell 13h** (both notebooks): created the blind hand-coding samples. Rerunning it would overwrite the answer keys
     that Cell 13i compares our coding with.
   - **Stage 1 pilot** and **Stage 2 development sample** (Buenos Aires only): the samples used to develop the
     keyword rules.
5. Run Sydney before Buenos Aires: the two-city cells at the end of the Buenos Aires notebook read files that both
   notebooks save in `MyDrive/airbnb_project/comparison/`.

The notebooks in this repository were rerun from a fresh session on 17 December 2026 in this way, so the outputs
shown are those of a single, complete run.

## Translation of Buenos Aires reviews

About 81% of Buenos Aires comments are not in English, too many to translate on free Colab. We therefore:

- detected each review's language with `py3langid`;
- drew a random sample of 50,000 reviews with the group seed and removed reviews of fewer than 5 words, leaving
  **44,747** reviews, of which **35,679** are non-English;
- translated them into English with the Helsinki-NLP OPUS-MT models (Spanish, Portuguese and other Romance
  languages, French, German, Italian, Russian) through Hugging Face `transformers`, and with Argos Translate for
  less common languages;
- checked random samples per language by reading them next to the originals, corrected wrongly detected languages,
  and translated a small number of reviews by hand where the machine translation lost the meaning.

The translated sample is used in two ways: in the main analysis, sentiment is scored on all English comments plus the
translated sample (option A); as a robustness check, only on the comments in the random sample (option B).

## Software

Python 3 with pandas, NumPy, statsmodels, SciPy, scikit-learn, matplotlib, vaderSentiment and py3langid
(Google Colab); transformers and argostranslate for the translation (local Python 3.13).

## Use of generative AI

Generative AI was used for help with code and for a small number of manual translations. The group report's AI-use
statement describes how.
