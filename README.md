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

Three things move together:

* `gem "github-pages"` in the [Gemfile](Gemfile),
* `Gemfile.lock`, and
* `actions/jekyll-build-pages@…` in the workflow.

Why the lockfile is fussy: before building, the action checks this repo's
Gemfile against the gems inside its own image (`bundle check --dry-run`, in its
entrypoint) and prints

> The github-pages gem can't satisfy your Gemfile's dependencies.

when they disagree. The build still runs — on the image's versions — but the
warning means your lockfile no longer describes what publishes the site. So
resolve the lock with the image's own gems instead of the newest ones on
rubygems:

```shell
docker run --rm --entrypoint bash -v "${PWD}:/src" -w /src \
  ghcr.io/actions/jekyll-build-pages:v1.0.13 \
  -c "bundle lock --local && bundle lock --add-platform x64-mingw-ucrt"
```

The `--add-platform` keeps Windows in the lock for local previews; `bundle lock
--local` needs no network beyond that. Then check the same warning cannot fire:

```shell
docker run --rm --entrypoint bash -v "${PWD}:/src" \
  ghcr.io/actions/jekyll-build-pages:v1.0.13 \
  -c "bundle check --dry-run --gemfile /src/Gemfile"
```

A matching bump means: `github-pages` in both the Gemfile and the action tag,
then the two commands above. What Pages runs is at
https://pages.github.com/versions/; what the action bundles is in
[its Gemfile](https://github.com/actions/jekyll-build-pages/blob/main/Gemfile).
The [Pages docs](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll)
cover the rest.

Two things worth knowing: `webrick` is not in the Gemfile on purpose — it is a
dependency of `github-pages`, so `bundle exec jekyll serve` gets it from there —
and every extra gem you add here is a gem the action's image must also have,
which is exactly what that warning is about.
