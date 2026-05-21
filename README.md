# 图解 Lucene

Lucene 内部机制图解：倒排索引、Analyzer、BM25、Segment、FST、DocValues、BKD Tree、HNSW 与 Codec 文件格式

## 在线阅读

**GitHub Pages 渲染站点：**

https://hqqw2h-lgtm.github.io/lucene-visualizer/

> 注意：https://github.com/.../blob/main/index.html 是 GitHub 的源码查看页面，只会展示 HTML 源码。请使用上面的 GitHub Pages 地址阅读渲染后的网页。

## 本地预览

这个仓库是纯静态站点，不需要构建步骤。

`ash
python -m http.server 8080
`

然后访问：

`	ext
http://localhost:8080/
`

## 仓库结构

- index.html：目录入口
- styles.css / ooks.css：站点样式，视具体系列而定
- *.html：章节页面
- .nojekyll：禁用 GitHub Pages 的 Jekyll 处理

## 部署说明

当前站点通过 GitHub Pages 部署：

- Source branch: main
- Source folder: /
- Pages URL: https://hqqw2h-lgtm.github.io/lucene-visualizer/
