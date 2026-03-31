[English](README.md) | [繁體中文](README.zh-TW.md)

# AI Labs

Experiment code and analysis companion to [abc1199281.github.io](https://abc1199281.github.io).

Each directory under `experiments/` corresponds to a blog post. Notebooks, figures, and results are reproducible on Google Colab (free tier).

---

## Experiments

| Experiment | Description | Blog Post |
|---|---|---|
| [turboquant-dsp](experiments/turboquant-dsp/) | TurboQuant KV cache quantization analyzed through a DSP and signal processing lens | [abc1199281.github.io](https://abc1199281.github.io) |

---

## Repository Structure

```
experiments/
└── <blog-post-slug>/
    ├── README.md          ← full blog post content (English, source of truth)
    ├── README.zh-TW.md    ← Traditional Mandarin version
    ├── notebooks/         ← Jupyter notebooks
    └── figures/           ← output figures referenced in the post
```

---

*All measurements in this repository were conducted as side projects. Colab-compatible notebooks require no special hardware.*
