# Customer Support Analysis

DS-GA 1007 (Programming for Data Science), Fall 2026. Team TwoSeven: Lucas Liu, Weijun Fan, Shujun Chen.

We study how fast AmazonHelp and AppleSupport reply to customers on Twitter in late 2017:

1. **RQ1:** Do posting time and wording (polite or rude) affect the waiting time?
2. **RQ2:** How do support teams react to a planned peak (Amazon's Black Friday) vs an unplanned emergency (Apple's iOS 11.1 keyboard bug)?
3. **RQ3:** Which finds more useful similar past cases: keywords (TF-IDF) or sentence embeddings?

The results are combined in a small prediction system (`SupportAssistant`) that estimates the waiting time of a new question and shows similar past cases.

**The final code and results are in [`main.ipynb`](main.ipynb).** The notebooks in `piplines/` are earlier working drafts and are not part of the final submission.

## Data

We use the [Customer Support on Twitter](https://www.kaggle.com/datasets/thoughtvector/customer-support-on-twitter) dataset from Kaggle (about 2.8 million tweets, mostly October to December 2017). The data is not included in this repository.

1. Download the dataset from Kaggle (a free Kaggle account is needed).
2. Unzip it and put `twcs.csv` here:

```
data/twcs/twcs.csv
```

## Setup

Python 3.11 or newer is needed (pandas 3 does not support older versions).

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run

Open the notebook and run all cells from a fresh kernel (Kernel > Restart Kernel and Run All Cells):

```bash
jupyter lab main.ipynb
```

- The whole notebook takes about 7 minutes; language detection in Data Cleaning takes about 6 of them.
- The first run needs internet access to download the sentence-embedding model `all-MiniLM-L6-v2`, and encoding the tweets takes several more minutes. The vectors are then saved and reused.

The notebook writes these files to `data/`, and later sections read them:

- `cleaned_df.pkl`: the cleaned tweets (Data Cleaning).
- `cases.pkl`: one row per customer tweet with its first brand reply and waiting time (Data Cleaning).
- `rq3_embeddings.npz`: cached sentence embeddings (RQ3).
- `search_cases.pkl`, `search_emb.npy`: the library of past cases used by the prediction system (RQ3).

## Repository Layout

- `main.ipynb`: data cleaning, RQ1, RQ2, RQ3, the prediction system and the conclusion.
- `requirements.txt`: Python packages.
- `data/`: the dataset and generated files (not tracked by Git, except `rq1_manual_check.csv`).
- `piplines/`: earlier working notebooks.
- `docs/main_guide.md`: a detailed walkthrough of `main.ipynb` (in Chinese).
