source "https://rubygems.org"

# GitHub Pages builds this site with `actions/jekyll-build-pages` (v1.0.13),
# which runs the `github-pages` gem — pages-gem 232, i.e. Jekyll 3.10.0 on
# Ruby 3.3 — and, before building, checks that this Gemfile can be satisfied by
# the gems in that image (`bundle check --dry-run` in the action's entrypoint).
# Anything the image does not have makes it print "the github-pages gem can't
# satisfy your Gemfile's dependencies", so nothing is listed here beyond the
# pages gem itself.
#
#   versions   https://pages.github.com/versions/
#   action     https://github.com/actions/jekyll-build-pages
#   guide      https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll
#
# `:jekyll_plugins` makes Jekyll require the gem, which pulls in jekyll-feed,
# jekyll-redirect-from, jekyll-remote-theme, jekyll-seo-tag and kramdown at the
# versions GitHub Pages uses. webrick is deliberately absent: it is already a
# dependency of github-pages, and `bundle exec jekyll serve` gets it from there.
gem "github-pages", "~> 232", group: :jekyll_plugins
