# Applied-Hydrology

Chow、Maidment、Mays《Applied Hydrology》（McGraw-Hill, 1988）的 LaTeX 重排，供個人研讀。掃描檔的內容已全部轉錄：第 1–15 章、作者索引與主題索引。

作為底本的掃描檔缺原書第 466–492 頁與第 528–560 頁，因此第 14 章停在 §14.4 開頭，第 15 章停在 §15.5 開頭，兩章都沒有參考文獻與習題。

## 編譯

```bash
latexmk -xelatex main.tex
```

## 檔案

| 路徑 | 內容 |
|---|---|
| `main.tex` | 版面設定、巨集、全書結構 |
| `cover.tex`、`copyright.tex`、`authors.tex`、`preface.tex` | 封面、版權頁、作者簡介、序言 |
| `chapter1.tex`–`chapter6.tex` | 第 I 部分內文 |
| `chapter7.tex`–`chapter12.tex` | 第 II 部分內文 |
| `chapter13.tex`–`chapter15.tex` | 第 III 部分內文（第 14、15 章不完整） |
| `index.tex` | 作者索引與主題索引 |
| `figures/` | 各圖，檔名即原書圖號；除 `.png`（照片）裁自掃描檔外，都是 TikZ |
| `PROOFREADING.md` | 校對方式、疑點、頁次與式號對照 |

原書沒有符號表，`notation.tex` 是空檔，`main.tex` 未載入。索引的頁碼是 1988 年版的頁碼，在 PDF 中可點選跳轉。

公式、圖、表、例題與習題都沿用原書編號。`\origpage{n}` 標記原書第 n 頁的起點。

原書著作權屬出版社所有。
