# Chat with the Python rulebook, with receipts

A RAG chatbot over 16 Python Enhancement Proposals. It cites the exact section, and says "I don't know" when the documents do not hold the answer.

![How the bot tells answerable questions from the rest](assets/result.png)

## Results

- The right passage is in the top 3 for 63% of 30 questions, and in the top 5 for 73%
- Combining keyword and meaning-based search lifts recall@3 from 0.53 to 0.63
- Refuses 9 of 12 questions the documents cannot answer
- A planted malicious document came back as result number 1. The scanner caught it

## What is inside

- BM25 from scratch, LSA and rank fusion
- Retrieval scored before any language model is added
- Chunk size experiment
- Citation check and prompt-injection test

## Run it

```bash
git clone https://github.com/tusharkhanna575/Chat-with-Your-Knowledge-Base-Building-a-Powerful-RAG-Chatbot.git
cd Chat-with-Your-Knowledge-Base-Building-a-Powerful-RAG-Chatbot
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Set `GEMINI_API_KEY` as an environment variable to use Gemini. Without it, the notebook runs offline on a rule-based fallback. **The saved results come from the offline run.**

| File | What it is |
|---|---|
| `main.ipynb` | The full project |

## Data

16 PEPs, public domain or CC0.

## Limits

30 questions, written by me. Misses are mostly vocabulary gaps, which neural embeddings may fix.

---

Day 18 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).
