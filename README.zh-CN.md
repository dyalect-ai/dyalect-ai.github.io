<div align="center">

<img src="docs/assets/banner.svg" width="100%" alt="Dyalect on GitHub Pages">

[English](README.md) · **简体中文** &nbsp; / &nbsp; [本地预览](#本地预览) &nbsp; / &nbsp; [访问博客](https://dyalect-ai.github.io/blog/)

</div>

## 从组织主页直达 Dyalect 研究博客。

访问 [dyalect-ai.github.io](https://dyalect-ai.github.io/) 会进入[研究博客](https://dyalect-ai.github.io/blog/)。关闭 JavaScript 后跳转仍然有效。文章和导航由 [dyalect-ai/blog](https://github.com/dyalect-ai/blog) 维护。

<p align="center"><strong>根域名</strong> &nbsp; → &nbsp; <strong>静态跳转</strong> &nbsp; → &nbsp; <strong>/blog/</strong></p>

## 本地预览

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

分别在开启和关闭 JavaScript 的浏览器中访问 http://127.0.0.1:8000/，核对目标地址。本地只提供跳转页。robots.txt 需要保留在域名根目录，404 页面由博客仓库维护。

根目录不要添加自定义 `404.html`，以免覆盖项目站点自己的错误页面。

## 继续阅读

[跳转页面](index.html) &nbsp; · &nbsp; [爬虫规则](robots.txt)
