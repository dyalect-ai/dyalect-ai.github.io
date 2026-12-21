<div align="center">

<img src="docs/assets/banner.svg" width="100%" alt="Dyalect on GitHub Pages">

**English** · [简体中文](README.zh-CN.md) &nbsp; / &nbsp; [Local preview](#local-preview) &nbsp; / &nbsp; [Read the blog](https://dyalect-ai.github.io/blog/)

</div>

## One address for the Dyalect research blog.

Visitors to [dyalect-ai.github.io](https://dyalect-ai.github.io/) land on the [research blog](https://dyalect-ai.github.io/blog/). The redirect works with JavaScript disabled. Articles and navigation live in [dyalect-ai/blog](https://github.com/dyalect-ai/blog).

<p align="center"><strong>Root URL</strong> &nbsp; → &nbsp; <strong>Static redirect</strong> &nbsp; → &nbsp; <strong>/blog/</strong></p>

## Local preview

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/ with JavaScript enabled and disabled. Check the redirect destination in each case. Local preview serves only the redirect. Keep robots.txt at the domain root and leave the blog’s 404 page in the blog repository.

Keep the root free of a custom `404.html` so project sites retain their own error pages.

## Explore

[Redirect page](index.html) &nbsp; · &nbsp; [Crawler rules](robots.txt)
