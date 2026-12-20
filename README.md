# dyalect-ai.github.io

**One page that forwards dyalect-ai.github.io to the research blog.**

`meta refresh + location.replace · robots.txt · no 404.html`

The organization root of Dyalect's GitHub Pages. Nothing lives here: this repository
exists only so that `https://dyalect-ai.github.io` resolves, and its single page forwards
to the research blog.

| | |
|---|---|
| Root | <https://dyalect-ai.github.io/> → redirects to `/blog/` |
| Blog | <https://dyalect-ai.github.io/blog/> — source in [`dyalect-ai/blog`](https://github.com/dyalect-ai/blog) |

The redirect is a `<meta http-equiv="refresh">` plus a `location.replace`, so it works
with JavaScript disabled and carries the query string and hash across. There is no
server-side redirect: GitHub Pages serves static files, so this cannot be a 301.

`robots.txt` lives here because crawlers only read it at the root of a domain. It points them to
the blog's sitemap; the copy in the blog repository is never read.

Keep this repository minimal. Adding a `404.html` here would override the blog's own
not-found page for every path under the domain, so don't.
