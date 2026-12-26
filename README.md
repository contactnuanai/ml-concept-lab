# ML concept lab

Eight interactive labs for machine learning and AI concepts that courses often rush past. Make a guess, move the controls, and see why it works.

**Live app:** https://rachandeepkaur.github.io/ml-concept-lab/

## Labs

| Lab | What you do |
|---|---|
| Open weights vs open source | Switch on weights, licence, code and data to see what each lets you do |
| Chunking | Cut six document types five ways and see which chunks still answer the question |
| Double descent | Grow a model and watch test error fall, spike and fall again |
| Data leakage | Score over 90% on pure noise, then fix the pipeline |
| Quantization | See how one outlier ruins the other weights |
| KV cache | Trade memory for speed, token by token |
| High dimensions | Find out why "near" stops meaning much |
| Base rates | See why an accurate detector can be mostly wrong |

Each lab also has a short explanation and a Python snippet.

## Run it locally

There is no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## How it works

Everything is in `index.html`: plain HTML, CSS and JavaScript with no dependencies. Charts are calculated in the browser. Quiz answers and control settings are saved in `localStorage`. Fonts load from Google Fonts.

## Good to know

- The chunking lab ranks chunks with TF-IDF and uses word overlap in place of embeddings. It asks one question per document, so it is a demonstration, not a benchmark.
- Double descent uses linear regression on cosine features, with 20 training points and the median of 21 random datasets.

## Add a lab

Add an object to the `LABS` array (id, title, question, controls, draw function, explanation, code) and an entry with the same id to `LOOK` for its colours and drawing.

## Design credit

The visual direction draws on the MIT-licensed [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) design data.
