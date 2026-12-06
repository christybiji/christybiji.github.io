source "https://rubygems.org"

gem "base64"
gem "bigdecimal"
gem "csv"
gem "logger"
gem "mutex_m"

# Matches the Jekyll version and plugin set that GitHub Pages uses to build the site.
# Run Jekyll with `bundle exec`, like so:
#
#     bundle exec jekyll serve
gem "github-pages", group: :jekyll_plugins

# If you have any plugins, put them here!
group :jekyll_plugins do
  gem "jekyll-remote-theme"
  gem "jekyll-include-cache"
  gem "jekyll-email-protect"
end

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: [:mingw, :mswin, :x64_mingw, :jruby]

# Performance-booster for watching directories on Windows
# Version updated to 0.2: https://github.com/luost26/academic-homepage/issues/23
gem "wdm", "~> 0.2" if Gem.win_platform?

gem "webrick", "~> 1.7"
gem "kramdown-parser-gfm"
gem "faraday-retry"
