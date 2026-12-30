source "https://rubygems.org"

ruby "~> 4.1.0" # Synced from MikeMcQuaid/.github

gem "jekyll"

# needed for Ruby >=3.0
gem "webrick"

# needed for Ruby >=3.4
gem "base64"
gem "csv"

# stops message being printed every startup
gem "faraday-retry"

gem "nokogiri"

group :jekyll_plugins do
  gem "jekyll-asciidoc"
  gem "jekyll-optional-front-matter"
  gem "jekyll-redirect-from"
  gem "jekyll-relative-links"
  gem "jekyll-seo-tag"
  gem "jekyll-sitemap"
  gem "jekyll-titles-from-headings"
end

group :development do
  gem "rake"
end

group :test do
  gem "html-proofer"
end

# Use the Ruby 4.1 fix from eventmachine/eventmachine#1027 until it is released.
gem "eventmachine", github: "eventmachine/eventmachine", ref: "79f05e4c2853167c4f70fe39c1a9555ff04cf5f1"
