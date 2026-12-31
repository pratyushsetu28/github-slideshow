![Markdown Slide Deck architecture banner](docs/assets/banner.svg)

# Markdown Slide Deck

A GitHub/Jekyll learning repository for editing Markdown slides and publishing a static presentation.

[Source](https://github.com/pratyushsetu28/github-slideshow) · [Portfolio](https://pratyushsetu28.github.io/pratyushsetu28/)

## Purpose

This repository is an earlier GitHub training exercise. Slide content is stored as Markdown, Jekyll combines content with layouts and configuration, and the result can be served locally or published as static files. It demonstrates Git-based editing and publishing workflows rather than an AI application.

## Architecture and files

```mermaid
flowchart LR
  Posts["Markdown slide posts"] --> Jekyll["Jekyll + GitHub Pages gems"]
  Layouts["Layouts / configuration / static assets"] --> Jekyll
  Jekyll --> Site["Generated static presentation"]
  Site --> Browser["Local browser / GitHub Pages"]
```

- `_posts/`: slide/content documents with front matter.
- `_layouts/` and supporting static files: presentation structure.
- `_config.yml`: Jekyll site configuration.
- `Gemfile` / `Gemfile.lock`: Ruby dependencies. The manifest includes `github-pages >= 207`, `html-proofer >= 3.13.0` and Windows timezone support.

## Run locally

Install Ruby and Bundler compatible with the checked-in lockfile. Use a local Ruby environment rather than changing the operating system's bundled Ruby.

```sh
git clone https://github.com/pratyushsetu28/github-slideshow.git
cd github-slideshow
bundle install
bundle exec jekyll serve --host 127.0.0.1
```

Open the local URL printed by Jekyll, normally `http://127.0.0.1:4000`. Check `_config.yml` for any `baseurl` that adds a path prefix. Edit a Markdown slide, retain the required front matter and refresh the presentation. To produce static output:

```sh
bundle exec jekyll build
```

Jekyll writes to `_site/` by default. A GitHub Pages deployment requires that repository's own Pages configuration; the presence of a `github-pages` gem does not prove a published site exists.

## Working with this archive

The default branch enforces pull requests. Documentation changes follow that branch protection rather than writing directly to the branch. The old tutorial text is available in Git history; the source remains a small training archive.

This update inspected the Ruby manifest, configuration and content structure. Ruby dependency installation, slide rendering and deployment were not rerun. A lockfile/toolchain upgrade may be needed on a current Ruby version. No credentials, external datasets or model downloads are needed for local static rendering.

## References

- [Jekyll with Bundler](https://jekyllrb.com/tutorials/using-jekyll-with-bundler/) — reproducible gem invocation.
- [Jekyll directory structure](https://jekyllrb.com/docs/structure/) — posts, layouts and generated output.
- [GitHub Pages and Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll) — repository publishing configuration.
