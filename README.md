# AlexInLog

Source for [AlexInLog](https://alexinlog.github.io/), built with Jekyll and Chirpy.

## Preview

Use Ruby 3.4.5 and Bundler 2.6.9. On a fresh checkout, fetch the same
static assets as the Pages workflow into the ignored directory and install the locked gems.

```sh
git init assets/lib
git -C assets/lib remote add origin https://github.com/cotes2020/chirpy-static-assets.git
git -C assets/lib fetch --depth 1 origin 5cde3f0076b62e45fc68291893cf7d93e122adb7
git -C assets/lib checkout --detach FETCH_HEAD
bundle install
bundle exec jekyll serve --drafts
```

For later previews run just `bundle exec jekyll serve --drafts`.
Open <http://localhost:4000/>. For the Pages build, run
`JEKYLL_ENV=production bundle exec jekyll build` and inspect `_site/`.

## Articles

Put publishable Markdown in `_posts/YYYY-MM-DD-slug.md` with a title, date and tags
in YAML front matter. The permalink is `/posts/slug/`. Keep slugs stable because
giscus maps discussions to paths. Reserve `/ito/` for the performance dashboard.

Use fenced `cpp` blocks for C++ and `text` for diagrams. Set `code_lang: cpp` to
highlight inline code in prose. Prism 1.30.0 (core, clike, c and cpp) is bundled
in `assets/prism/cpp.js`. Rouge provides the fallback when JavaScript is disabled.

Keep private drafts and layout samples outside this checkout. Jekyll draft flags
do not protect files in a public repository.

## Publishing

Set the repository's Pages source to GitHub Actions. **Publish blog** runs automatically
on pushes to `main` unless all changes are limited to `README.md`, `AGENTS.md`,
`LICENSE.chirpy` and `.gitignore`. You can also run it manually from `main`.

[giscus](https://giscus.app/) uses the Blog Comments category in GitHub Discussions.
Posts default to comments and reactions enabled. Set `comments: false` in a post’s
front matter to opt out. The widget uses Russian and follows the system theme.
The local include overrides Chirpy’s theme sync and enables discussion metadata.
