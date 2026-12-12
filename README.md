# 高中数学模考题库（2022-2026届）

**在线浏览（推荐）： https://gz51024.github.io/math-qbank-2026/**

> 仓库里的 HTML 是源码，直接点开 papers/ 下的文件看到的是代码；
> 请访问上面的 GitHub Pages 地址查看渲染好的检索站点。

**PDF 下载（LaTeX 电子化版）：**

- [2027届高三年级12月七校联合学业质量评价 数学（PDF，6页）](https://raw.githubusercontent.com/gz51024/math-qbank-2026/main/latex/2027%E5%B1%8A%E4%B8%83%E6%A0%A112%E6%9C%88%E8%81%94%E8%80%83.pdf)
  - 逐题 LaTeX 转录，公式清晰可复制；[在线浏览 HTML 版](https://gz51024.github.io/math-qbank-2026/latex/2027%E5%B1%8A%E4%B8%83%E6%A0%A112%E6%9C%88%E8%81%94%E8%80%83.html)
- [2026--2027学年第一学期12月调研考试 数学·南京七校（PDF，5页）](https://raw.githubusercontent.com/gz51024/math-qbank-2026/main/latex/2027%E5%B1%8A%E5%8D%97%E4%BA%AC%E4%B8%83%E6%A0%A112%E6%9C%88%E8%B0%83%E7%A0%94.pdf)
  - 逐题 LaTeX 转录，公式清晰可复制；[在线浏览 HTML 版](https://gz51024.github.io/math-qbank-2026/latex/2027%E5%B1%8A%E5%8D%97%E4%BA%AC%E4%B8%83%E6%A0%A112%E6%9C%88%E8%B0%83%E7%A0%94.html)
- [2026--2027学年度高三年级第一学期教学质量调研(二) 数学·如皋（PDF，5页）](https://raw.githubusercontent.com/gz51024/math-qbank-2026/main/latex/2027%E5%B1%8A%E5%A6%82%E4%BB%98%E6%95%99%E5%AD%A6%E8%B4%A8%E9%87%8F%E8%B0%83%E7%A0%94%E4%BA%8C.pdf)
  - 逐题 LaTeX 转录，公式清晰可复制；[在线浏览 HTML 版](https://gz51024.github.io/math-qbank-2026/latex/2027%E5%B1%8A%E5%A6%82%E4%BB%98%E6%95%99%E5%AD%A6%E8%B4%A8%E9%87%8F%E8%B0%83%E7%A0%94%E4%BA%8C.html)

## 内容规模

- 共 **996 份试卷、约 2 万道题**
- 覆盖：2026届 93 份 / 2025届 141 份 / 2024届 70 份 / 2023届 43 份 / 2022届 88 份 / 未标注年份 561 份
- 地区：江苏、浙江、广东、湖北、山东、福建、湖南、安徽、河北、天津等

## 站点结构

- 首页 `index.html`：试卷总目录，带**届别筛选**（全部/2026届/…/未标注）
- `papers/`：每份试卷一个页面
  - 文字版 PDF：逐题卡片（题号/题型/分值/难度/知识点标签 + 原卷截图）
  - 扫描版 PDF（无文字层）：整页卡片，试卷名以 `u-` 开头
- `index.json` / `index.csv`：全量题目结构化索引

## 数据字段

| 字段 | 含义 |
|---|---|
| qid | 届别-slug-题号 |
| year | 届别（0 = 未标注） |
| region / exam | 地区、考试名称 |
| qno / qtype / score | 题号、题型（单选/多选/填空/解答/整页）、分值 |
| kp_tags | 知识点标签（按题号位置的启发式标注） |
| difficulty | 难度 1-5 |
| feature_tags | 特殊标记（新定义/压轴/扫描版） |
| src_pdf / src_pages | 来源 PDF 文件名与页码 |

## 已知事项

- 未标注年份的 561 份为无文字层扫描版，届别待人工补充（卷头通常印有学年信息）。
- 知识点标签基于题号位置的启发式映射，仅供参考，后续可人工校正。
