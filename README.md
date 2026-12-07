# duck-bin.github.io

Personal site — CV and introduction, in English and Korean.
Built with [Hugo](https://gohugo.io/) and the
[hugo-coder](https://github.com/luizdepra/hugo-coder) theme, deployed to
GitHub Pages by GitHub Actions. Project rules: [CLAUDE.md](CLAUDE.md).

## Run locally

You need **Hugo v0.171+** and **Dart Sass** on your `PATH`. Since v0.170 Hugo
no longer ships its own Sass compiler, and the theme's styles need one.
Install Dart Sass with `scoop install sass` or `choco install sass` (Windows),
or `brew install sass/sass/sass` (macOS).

```bash
git clone --recurse-submodules https://github.com/duck-bin/duck-bin.github.io.git
cd duck-bin.github.io
hugo server
```

Then open <http://localhost:1313/>. Under `hugo server`, missing content shows
up as yellow **TODO** badges; they never appear on the live site.
If the theme folder is empty, run `git submodule update --init`.

## Where things live

| To change | Edit |
|---|---|
| News | `data/news.yaml` |
| Research cards | `data/research.yaml` |
| Home intro | `content/_index.en.md`, `content/_index.ko.md` |
| About / CV | `content/about.*.md`, `content/cv.*.md` |
| Projects | `content/projects/` |
| Links, Substack URL, menus | `hugo.toml` |
| Styles | `assets/css/custom.css` |
| Photo / CV PDF | `static/images/avatar.jpg`, `static/cv/Hyunbin_CV.pdf` |

Don't edit `themes/hugo-coder/`; to change a theme template, copy it to the
same path under `layouts/`.

## Deploy

A push to `main` builds and publishes the site
([workflow](.github/workflows/hugo.yml)). Pull requests are built as a check
but not deployed. The site is also rebuilt once a day, so new Substack posts
show up without a commit.
