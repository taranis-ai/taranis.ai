# Taranis AI Website

This repository contains the website and documentation for the OSINT tool [Taranis AI](https://github.com/taranis-ai/taranis-ai).

## Develop

### Requirements

* [Git LFS](https://git-lfs.com/) for the videos and other large assets
* [Go](https://go.dev/doc/install) 1.27 or later for Hugo modules
* [Hugo](https://github.com/gohugoio/hugo/releases) 0.172.4 or later, standard edition
* [Node.js LTS](https://nodejs.org/) and npm (see `.nvmrc`)
* [htmltest](https://github.com/wjdp/htmltest) and either [prek](https://github.com/j178/prek) or [pre-commit](https://github.com/pre-commit/pre-commit) for local checks

Install the locked dependencies and start the local server. The npm script puts
the project's Dart Sass compiler on Hugo's path. Hugo downloads the theme and
documentation modules on the first build.

```bash
npm ci --ignore-scripts
npm run hugo -- server
```

If an older build left read-only fonts in `public/`, move that generated
directory aside before rebuilding. Bootstrap 5.3 still requires Dart Sass 1.x.

Commits need to be signed off after pushing to be eligible for merge.
See [basecamp/gh-signoff](https://github.com/basecamp/gh-signoff/blob/main/README.md) for details.

### Documentation

The pages under `/docs/` are maintained in the application repository at
[`taranis-ai/docs/user`](https://github.com/taranis-ai/taranis-ai/tree/master/docs/user).
Hugo imports them as a module (see `[[module.imports]]` in `hugo.toml`), so every
build fetches the latest docs from `master`. Edit them there, not here.

To preview the docs from a local application checkout, run

```bash
HUGO_MODULE_REPLACEMENTS="github.com/taranis-ai/taranis-ai -> $(realpath ../taranis-ai)" npm run hugo -- server
```

Docs changes merged to `master` in the application repository trigger the
GitHub Pages deployment of this site.

### Media

Edit `content/en/media/index.html` to add talks or publications. Store slide
PDFs in `static/`. For each paper, add a `media/publication` shortcode under
`#publications`, newest publication year first. Put the conference year in
`venue` and the summary between the shortcode tags.

Run `./htmltest.sh` to check the site and its internal links. Check external
paper links separately.

## Deploy

The [Pages workflow](.github/workflows/gh_pages.yaml) builds `master` with
[Docsy](https://github.com/docsy/docsy) and checks that `public/docs/index.html`
exists before publishing. When upgrading Hugo, update the version and Linux
amd64 package checksum in the workflow and the minimum version in `hugo.toml`.

To check the production build locally, run

```bash
npm run hugo -- --gc --minify --baseURL https://taranis.ai/
test -s public/docs/index.html
```
