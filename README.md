# Multilingual Pizza Review Sentiment

Classify English and Malay pizza reviews as positive, neutral or negative.

## Approach

Compared recurrent architectures and translated versus original text. The selected pipeline translates and tokenises text before passing it through a masked LSTM.

## Findings

- The final translated masked LSTM achieved **91.27% test accuracy** and **0.90 macro F1**.
- Positive reviews had the strongest F1 (**0.95**), followed by negative (**0.91**) and neutral (**0.85**). Neutral sentiment is the clearest opportunity for improvement.
- The comparison is specific to the original split and translation pipeline.

## Explore the notebook

Open [multilingual-pizza-review-sentiment.ipynb](./multilingual-pizza-review-sentiment.ipynb) to read the analysis and see the saved results.

```bash
python -m pip install -r requirements.txt
jupyter lab
```

The notebook expects `Pizza reviews.csv` beside it. The original review text is supplied separately. The translation cells use an online provider, so rerunning them requires internet access.

## Saved visual result

![Confusion matrix for the final translated LSTM](./sentiment-confusion-matrix.webp)
