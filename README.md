# Applied-Hydrology

Chow、Maidment、Mays《Applied Hydrology》（McGraw-Hill, 1988）的 LaTeX 重排，供個人研讀。目前完成第 I 部分 Hydrologic Processes 與第 II 部分 Hydrologic Analysis（第 1–12 章，原書第 1–415 頁）。

## 編譯

```bash
latexmk -xelatex main.tex
```

## 檔案

| 路徑 | 內容 |
|---|---|
| `main.tex` | 版面設定、巨集、全書結構 |
| `cover.tex`、`authors.tex`、`preface.tex` | 封面、作者簡介、序言 |
| `chapter1.tex`–`chapter6.tex` | 第 I 部分內文 |
| `chapter7.tex`–`chapter12.tex` | 第 II 部分內文 |
| `figures/` | 各圖，檔名即原書圖號；除 `.png`（照片）裁自掃描檔外，都是 TikZ |
| `PROOFREADING.md` | 校對方式、疑點、頁次與式號對照 |

`chapter13.tex`–`chapter15.tex`、`notation.tex`、`index.tex` 仍是空檔，在 `main.tex` 中以註解停用。

公式、圖、表、例題與習題都沿用原書編號。`\origpage{n}` 標記原書第 n 頁的起點。

原書著作權屬出版社所有。
