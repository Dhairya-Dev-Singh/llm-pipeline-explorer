# LLM Pipeline Explorer

A beginner-friendly, single-file web app for exploring how text is tokenized and how sentence embeddings can be visualized in 3D.

**Live demo:** https://llm-pipeline-explorer-red-phi.vercel.app/

## Features

- Build a vocabulary from editable training sentences and view word counts.
- Keep the most frequent words with a slider.
- Tokenize sentences into coloured chips, with character pieces for unknown words.
- Plot sentence vectors in an interactive 3D chart.
- Compare sentence pairs with cosine similarity.
- Try optional meaning-based embeddings using Transformers.js and `Xenova/all-MiniLM-L6-v2`.
- Add your own sentence to the chart and inspect its nearest matches.

## Run locally

The app is contained in `index.html`. It uses browser-loaded CDN scripts and requires no npm, framework, backend, or API key.

1. Clone or download this repository.
2. Open `index.html` in a browser.
3. Click **Build vocabulary**, **Tokenize**, or **Embed and plot** to explore.

Meaning-based embeddings may need the page served over HTTP. With Python installed, run:

\`\`\`sh
python3 -m http.server 8000
\`\`\`

Then visit http://localhost:8000.

## Deploy with Vercel

Import this repository into Vercel as a static site. No build command or output directory is needed.

## Technologies

- HTML, CSS, and plain JavaScript
- Plotly.js for the interactive 3D chart
- Transformers.js and `Xenova/all-MiniLM-L6-v2` for optional meaning-based vectors
