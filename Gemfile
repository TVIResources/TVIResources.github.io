source "https://rubygems.org"

gem "jekyll", "~> 4.4"
gem "webrick", "~> 1.8"

gem "tzinfo-data"

group :jekyll_plugins do
  gem "jekyll-paginate"
  gem "jekyll-sitemap"
  gem "jekyll-gist"
  gem "jekyll-feed"
  gem "jemoji"
  gem "jekyll-include-cache"
  gem "jekyll-algolia"
  gem "jekyll-seo-tag"
  gem "minimal-mistakes-jekyll"

  # Modern Sass pipeline
  gem "jekyll-sass-converter", "~> 3.0"
end

# Temporary guardrail: Dart Sass 3.0 removes @import. Minimal Mistakes 4.28.x
# still uses @import internally, so keep sass-embedded below 2.0 until the theme
# migrates. Remove this pin after migrating assets/css/main.scss to the
# theme-supported module syntax (@use/@forward).
gem "sass-embedded", "~> 1.0", "< 2.0"

gem "csv", "~> 3.3"
gem "bigdecimal", "~> 3.1"
gem "ostruct", "~> 0.6.3"
gem "faraday-retry"