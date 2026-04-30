# GitHub Pages quickstart

Host a free static site (HTML / CSS / JS) at `https://<username>.github.io/<repo>/`. No domain, no server, no build pipeline required.

## The 5-step recipe

```bash
# 1. Create a new public repo
gh repo create my-site --public --clone
cd my-site

# 2. Add an index.html (root or /docs)
mkdir docs
echo '<h1>Hello</h1>' > docs/index.html

# 3. Commit + push
git add . && git commit -m "init" && git push -u origin main

# 4. Enable Pages on /docs (or omit path for repo root)
gh api -X POST /repos/USERNAME/my-site/pages \
  -f 'source[branch]=main' \
  -f 'source[path]=/docs'

# 5. Wait ~30–60 seconds, visit:
#    https://USERNAME.github.io/my-site/
```

## Reference table

| Want | How |
|---|---|
| Site at `username.github.io/repo/` (project site) | Any public repo, enable Pages |
| Site at `username.github.io` (user site, root) | Repo named exactly `<username>.github.io`, push `index.html` to root |
| Serve from repo root instead of `/docs` | Use `-f 'source[path]=/'` in step 4 |
| Custom 404 page | Add `404.html` next to `index.html` |
| Disable Pages | `gh api -X DELETE /repos/USER/REPO/pages` |
| Force a rebuild | Push any commit, or repo Settings → Pages → "Re-run deployment" |
| Set repo description + website + topics | `gh repo edit USER/REPO --description "..." --homepage "https://..." --add-topic foo --add-topic bar` |
| Custom domain (when you eventually buy one) | Add a `CNAME` file containing `mydomain.com`; set DNS `CNAME mydomain.com → username.github.io` |

## Polish a Pages-hosted repo

After the site is live, fill in the repo's About sidebar so visitors immediately understand the project and can find the live URL:

```bash
gh repo edit USER/REPO \
  --description "One-line summary of what it is" \
  --homepage "https://username.github.io/repo/" \
  --add-topic github-pages --add-topic static-site --add-topic <relevant-topics>
```

Then write a `README.md` at the repo root. Minimum viable structure:

```markdown
# project-name

One-line summary.

## Try it now

→ **[username.github.io/project-name](https://username.github.io/project-name/)**

(One paragraph: how it works, what to paste, what comes out.)

## How it works / Build from source

(Optional: tech stack, build steps, repo layout.)
```

## Limits (per GitHub account)

- 100 GB/month bandwidth
- 10 builds per hour (push fewer, larger commits if hit)
- 1 GB repo size for content served by Pages
- HTTPS automatic and enforced — don't disable

## Gotchas

1. **`GITHUB_TOKEN` env var blocks `gh`.** If `gh auth status` shows the wrong account, prefix with `unset GITHUB_TOKEN &&` for the operation, or rename the env var in your shell rc (e.g. `~/.GitHubToken`) to something like `GH_PAT_PERSONAL` so `gh` ignores it.

2. **Browser cache is aggressive.** After editing the site, Pages rebuilds in 30–60s but your browser may still show the old version — hard refresh with `Cmd+Shift+R`.

3. **No SSR / no secrets / no env vars.** Pages serves files exactly as committed. Anything you commit (including API keys) is permanently in git history. Don't put secrets in client-side code; require the visitor to bring their own key.

4. **Redirects need workarounds.** Pages doesn't support server-side redirects. Use a `<meta http-equiv="refresh">` in HTML or a JS-based router for SPAs (with `404.html` fallback).

## When NOT to use Pages

For server-side code (database, auth, secret API keys, scheduled jobs):

| Need | Use |
|---|---|
| Tiny JS/TS function with global edge runtime | **Cloudflare Workers** — free `*.workers.dev` |
| Go / Rust / Docker server | **Fly.io** or **Render** — free tiers, deploy from Dockerfile |
| Next.js / Nuxt with serverless functions | **Vercel** or **Netlify** — first-class framework support |
| Long-running Python notebook / Gradio / Streamlit | **Hugging Face Spaces** — free CPU tier |

For pure HTML / CSS / JS sites, calculators, dashboards, browser-only tools — Pages is the path of least resistance.

## Real-world example

[`guybernstein.github.io/he2en-tts`](https://guybernstein.github.io/he2en-tts/) — single-file `index.html` text-to-speech app, ~600 lines vanilla JS, zero dependencies, calls three different REST APIs from the browser. Source: [`GuyBernstein/he2en-tts`](https://github.com/GuyBernstein/he2en-tts), site served from `/docs`.
