<div align="center">

<img src="docs/assets/banner.svg" alt="dyalect-ai.github.io" width="100%">

[English](README.md) · **简体中文**

<h3>一个页面，把 dyalect-ai.github.io 转发到研究博客</h3>

`meta refresh + location.replace · robots.txt · no 404.html`

[概览](#概览) · [亮点](#亮点) · [保持最小](#保持最小)

<img alt="Hosting" src="https://img.shields.io/badge/hosting-GitHub%20Pages-000000?labelColor=F4F3EF">
<img alt="Redirect" src="https://img.shields.io/badge/redirect-meta%20refresh-000000?labelColor=F4F3EF">

</div>

## 概览

这是 Dyalect 的 GitHub Pages 的组织根。这里什么内容都没有：这个仓库只为让 `https://dyalect-ai.github.io` 能解析，它唯一的页面转发到研究博客。

## 亮点

| | |
| :--- | :--- |
| **根** | <https://dyalect-ai.github.io/> 重定向到 `/blog/` |
| **博客** | <https://dyalect-ai.github.io/blog/>，源码在 [`dyalect-ai/blog`](https://github.com/dyalect-ai/blog) |
| **重定向** | `<meta http-equiv="refresh">` 加 `location.replace`：关闭 JavaScript 也能用，并带上 query string 和 hash |
| **不是 301** | GitHub Pages 只提供静态文件，没有服务端重定向 |
| **`robots.txt`** | 放在这里是因为爬虫只读域名根目录的这个文件；它指向博客的 sitemap，博客仓库里的那份不会被读 |

## 保持最小

保持这个仓库最小。在这里加 `404.html` 会覆盖博客自己的 404 页面，影响这个域名下的所有路径，所以不要加。
