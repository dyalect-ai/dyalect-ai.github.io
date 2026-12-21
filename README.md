<div align="center">

<img src="docs/assets/banner.svg" alt="dyalect-ai.github.io" width="100%">

**English** · [简体中文](README.zh-CN.md)

<h3>One page that forwards dyalect-ai.github.io to the research blog</h3>

`meta refresh + location.replace · robots.txt · no 404.html`

[Overview](#overview) · [Highlights](#highlights) · [Keep it minimal](#keep-it-minimal)

<img alt="Hosting" src="https://img.shields.io/badge/hosting-GitHub%20Pages-000000?labelColor=F4F3EF">
<img alt="Redirect" src="https://img.shields.io/badge/redirect-meta%20refresh-000000?labelColor=F4F3EF">

</div>

## Overview

The organization root of Dyalect's GitHub Pages. Nothing lives here: this repository exists only so that `https://dyalect-ai.github.io` resolves, and its single page forwards to the research blog.

## Highlights

| | |
| :--- | :--- |
| **Root** | <https://dyalect-ai.github.io/> redirects to `/blog/` |
| **Blog** | <https://dyalect-ai.github.io/blog/>, source in [`dyalect-ai/blog`](https://github.com/dyalect-ai/blog) |
| **Redirect** | A `<meta http-equiv="refresh">` plus a `location.replace`: works with JavaScript disabled and carries the query string and hash across |
| **Not a 301** | GitHub Pages serves static files, so there is no server-side redirect |
| **`robots.txt`** | Lives here because crawlers only read it at the root of a domain; it points them to the blog's sitemap, and the copy in the blog repository is never read |

## Keep it minimal

Keep this repository minimal. Adding a `404.html` here would override the blog's own not-found page for every path under the domain, so don't.
