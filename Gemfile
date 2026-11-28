source "https://rubygems.org"

# GitHub Pages builds this site with `actions/jekyll-build-pages` (v1.0.13),
# which runs the `github-pages` gem — pages-gem 232, i.e. Jekyll 3.10.0 on
# Ruby 3.3. Pinning the same gem group here is what the GitHub Pages docs
# recommend, and it is what makes `bundle exec jekyll build` on a laptop
# produce the site the workflow will publish.
#
#   gem list        https://pages.github.com/versions/
#   action          https://github.com/actions/jekyll-build-pages
#   guide           https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll
#
# `:jekyll_plugins` makes Jekyll require the gem, which pulls in jekyll-feed,
# jekyll-redirect-from, jekyll-remote-theme, jekyll-seo-tag and kramdown with
# the versions GitHub Pages uses.
gem "github-pages", "~> 232", group: :jekyll_plugins

# Ruby 3.0 removed webrick from the standard library and `jekyll serve` still
# needs it. The Pages docs suggest exactly this (`bundle add webrick`).
gem "webrick", "~> 1.9"
