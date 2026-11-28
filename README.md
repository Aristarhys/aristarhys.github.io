# Development

The site is a Jekyll blog published to GitHub Pages by
[.github/workflows/jekyll-gh-pages.yml](.github/workflows/jekyll-gh-pages.yml).
That workflow builds with `actions/jekyll-build-pages@v1.0.13`, which runs the
`github-pages` gem 232 — **Jekyll 3.10.0 on Ruby 3.3**. The [Gemfile](Gemfile)
pins the same gem, so a local build is the same build that gets published.
Versions GitHub currently ships: https://pages.github.com/versions/

## With Ruby installed

Ruby 3.3 (the version Pages uses; 3.1+ should do), then:

```shell
bundle install
bundle exec jekyll serve --livereload
```

and open http://localhost:4000.

* `bundle exec jekyll build` writes `_site/` without starting a server.
* `_config.yml` is not reloaded by a running server — restart it after editing.
* The theme is a `remote_theme` (`jekyll/minima@1e8a445`), downloaded from
  GitHub on the first build, so that build needs network access.

## With Docker (no Ruby needed)

```shell
docker run --rm -it -p 4000:4000 -v "${PWD}:/srv/jekyll" -w /srv/jekyll \
  ruby:3.3 bash -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

For a one-off build, swap the last command for `bundle exec jekyll build`; the
result lands in `_site/` on the host.

## Updating Jekyll

Two pins have to move together, or local previews drift from the published site:

* `gem "github-pages"` in the [Gemfile](Gemfile), and
* `actions/jekyll-build-pages@…` in the workflow.

Check what Pages runs at https://pages.github.com/versions/ and what the action
bundles in
[its Gemfile](https://github.com/actions/jekyll-build-pages/blob/main/Gemfile),
then follow the
[Pages docs](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll):

```shell
bundle update github-pages
```

`Gemfile.lock` is committed on purpose — it is what makes the local Jekyll
version reproducible.
