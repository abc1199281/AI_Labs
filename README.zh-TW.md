[English](README.md) | [繁體中文](README.zh-TW.md)

# AI Labs

[abc1199281.github.io](https://abc1199281.github.io) 部落格的實驗程式碼配套 repository。

`experiments/` 下的每個目錄對應一篇部落格文章。Notebooks、圖片與結果均可在 Google Colab（免費版）上重現。

---

## 實驗列表

| 實驗 | 說明 | 部落格文章 |
|---|---|---|
| [turboquant-dsp](experiments/turboquant-dsp/) | 以 DSP 與訊號處理視角分析 TurboQuant KV Cache 量化 | [abc1199281.github.io](https://abc1199281.github.io) |

---

## Repository 結構

```
experiments/
└── <部落格文章-slug>/
    ├── README.md          ← 完整部落格文章內容（英文，source of truth）
    ├── README.zh-TW.md    ← 繁體中文版
    ├── notebooks/         ← Jupyter notebooks
    └── figures/           ← 文章引用的輸出圖片
```

---

*本 repository 所有量測均為業餘專案。Notebooks 相容 Google Colab，無需特殊硬體。*
