# Portfolio of Atharva Martiwar

Live at **https://atharvamartiwar.github.io**

I work as a forward deployed AI engineer in pharma R&D. This site shows that work, and part of it is a working demo of how I think retrieval should behave: cite the source, and say so when there is no answer.

## Try these

1. Press `Ctrl K` (or `⌘K`) and ask "How do you test a RAG system?"
2. Ask "Can you fly a helicopter?" It refuses instead of guessing.
3. Open **Agentic CDISC pipeline** and send the first plan back. The filter drops placebo subjects, and a check catches it.

## How the search works

There is no server and no language model. Everything runs in the browser over a small set of written facts.

```
question
  ├─ BM25 over stemmed words ───────────┐
  │                                      ├─ reciprocal-rank fusion ─ top 4, with sources
  └─ cosine over character trigrams ────┘
```

| Step | Why |
|---|---|
| BM25 | Exact terms such as `CDISC` or `ADLS` must match |
| Character trigrams | Catches spelling variants and typos |
| Rank fusion (`1 / (60 + rank)`) | The two scores are on different scales, so ranks are merged instead |
| Coverage check | If too little of the question is found in the record, the answer is a refusal that names the missing words |

**Limits:** it matches words, not meaning, so a question phrased with unrelated vocabulary can miss. In a client system the trigram leg would be an embedding model, and the answers would be tested against a gold set.

## What is in the page

- One `index.html`, with no build step
- Tailwind CSS and three.js from a CDN
- A WebGL particle field that follows your scroll position
- Dark and light themes with matched text contrast, keyboard navigation and reduced-motion support

## Run it locally

```bash
git clone https://github.com/atharvamartiwar/atharvamartiwar.github.io
cd atharvamartiwar.github.io
python3 -m http.server 8000
```

Then open http://localhost:8000.

Built with the help of Claude.
