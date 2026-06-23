# Sentiment Spark ⚡

A lightweight, lexicon-and-rule-based sentiment analysis engine — built on top of **VADER** (Valence Aware Dictionary and sEntiment Reasoner). It's specifically attuned to sentiment expressed in social media, and works great on text from other domains too.

Sentiment Spark scores text from **negative → neutral → positive** without needing any training data, and it runs fast enough for real-time use.

---

## ✨ Features

- **No training required** — uses a human-curated sentiment lexicon.
- **Social-media aware** — understands emoji, slang, emoticons, and acronyms (e.g. `lol`, `meh`, `:)`).
- **Context sensitive** — handles negation ("not good"), intensifiers ("very good"), and punctuation/capitalization emphasis ("GOOD!!!").
- **Fast & dependency-light** — pure Python, ready for real-time pipelines.
- **Four-part output** — `positive`, `neutral`, `negative`, and a normalized `compound` score.

---

## 📦 Installation

```bash
pip install vaderSentiment
```

Or from this repository:

```bash
git clone https://github.com/kchopda95-dot/sentiment-spark.git
cd sentiment-spark
pip install -e .
```

---

## 🚀 Quick Start

```python
from vaderSentiment.vaderSentiment import SentimentIntensityAnalyzer

analyzer = SentimentIntensityAnalyzer()

sentences = [
    "Sentiment Spark is absolutely amazing! 😍",
    "This is the worst thing ever.",
    "It's okay, I guess.",
]

for sentence in sentences:
    scores = analyzer.polarity_scores(sentence)
    print(f"{sentence:<45} {scores}")
```

### Understanding the output

```python
{'neg': 0.0, 'neu': 0.32, 'pos': 0.68, 'compound': 0.85}
```

| Key        | Meaning                                                        |
|------------|----------------------------------------------------------------|
| `pos`      | Proportion of text that is positive                            |
| `neu`      | Proportion of text that is neutral                             |
| `neg`      | Proportion of text that is negative                            |
| `compound` | Normalized aggregate score from **-1 (most negative)** to **+1 (most positive)** |

A common rule of thumb for the `compound` score:

- **positive:** `compound >= 0.05`
- **neutral:** `-0.05 < compound < 0.05`
- **negative:** `compound <= -0.05`

---

## 🧠 How It Works

Sentiment Spark combines a curated lexicon of words (each rated for sentiment intensity) with a set of grammatical and syntactical rules that capture how sentiment is *expressed* and *emphasized* in real text:

1. **Punctuation** — `Great!!!` is more intense than `Great`.
2. **Capitalization** — `AMAZING` is more intense than `amazing`.
3. **Degree modifiers** — `extremely good` vs. `marginally good`.
4. **Contrastive conjunctions** — "but" shifts sentiment weight.
5. **Negation** — "not great" flips polarity.

---

## 📁 Project Structure

```
.
├── vaderSentiment/          # Core analyzer + lexicons
│   ├── vaderSentiment.py
│   ├── vader_lexicon.txt
│   └── emoji_utf8_lexicon.txt
├── additional_resources/    # Lexicon-building tools & source data
├── setup.py
└── README.md
```

---

## 📜 Credits & License

This project builds on the original **VADER** by C.J. Hutto.

> Hutto, C.J. & Gilbert, E.E. (2014). *VADER: A Parsimonious Rule-based Model for Sentiment Analysis of Social Media Text.* Eighth International Conference on Weblogs and Social Media (ICWSM-14). Ann Arbor, MI, June 2014.

Licensed under the terms in [LICENSE.txt](LICENSE.txt).
