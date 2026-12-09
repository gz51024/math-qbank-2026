# 2026 数学模考题库

**在线浏览（推荐）： https://gz51024.github.io/math-qbank-2026/**

> 仓库里的 HTML 是源码，直接点开 papers/ 下的文件看到的是代码；
> 请访问上面的 GitHub Pages 地址查看渲染好的检索站点。

## 站点结构

- 首页：93 份试卷目录（按地区分组）
- 每份试卷一个页面：逐题卡片，题目以原卷截图呈现，附题型、分值、难度、知识点标签
- `index.json` / `index.csv`：1565 道题的结构化索引，可用于组题检索

## 数据字段说明

| 字段 | 含义 |
|---|---|
| qid | 题目唯一编号 |
| year / region / exam | 年份、地区、考试名称 |
| qno | 题号 |
| qtype | 题型（单选/多选/填空/解答） |
| score | 分值 |
| kp_tags | 知识点标签 |
| difficulty | 难度（易/中/难） |
| src_pdf / src_pages | 来源 PDF 与页码 |
