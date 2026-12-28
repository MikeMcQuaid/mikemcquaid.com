require 'rake'
require 'rake/clean'
require 'etc'

task default: :test

task :jekyll do
  require 'jekyll'
  Jekyll::Commands::Build.process({ strict_front_matter: true })
end

desc 'Run html proofer to validate the HTML output.'
task test: :jekyll do
  require 'html-proofer'

  HTMLProofer.check_directory(
    './_site',
    # TODO: enable
    allow_hash_href: false,
    allow_missing_href: false,
    cache: {
      timeframe: {
        external: '1h'
      }
    },
    check_external_hash: true,
    check_favicon: true,
    check_opengraph: true,
    check_html: true,
    check_img_http: true,
    disable_external: ENV['SKIP_EXTERNAL_LINKS'] == 'true',
    # TODO: enable
    enforce_https: false,
    # TODO: disable
    ignore_empty_alt: true,
    ignore_files: [
      %r{/making-dizzy-shine-with-ajax/}
    ],
    ignore_status_codes: [0, 301, 302, 303, 400, 415, 418, 429, 521],
    ignore_urls: [
      %r{^https://twitter.com/},
      %r{^https://web\.archive\.org/web/},
      %r{^https://www\.linkedin\.com/},
      %r{^https://docs\.github\.com/en/},
      %r{^https://stackoverflow\.com/},
      %r{^https://mikemcquaid\.com/},
      %r{^https://www\.patreon\.com/},
      %r{^https://news\.ycombinator\.com/},
      %r{^https://brenebrown\.com/},
      %r{^https://app\.thestorygraph\.com/},
      %r{^https://archive\.org/download/},
      %r{^https://ibanez\.fandom\.com/wiki/},
      %r{^https://ibanez\.wikia\.com/wiki/},
      %r{^https://www\.mendeley\.com(?:/|$)},
      %r{^https://www\.cholangiocarcinoma\.org/donate/?$},
      %r{^https://positive-internet\.com/?$},
      %r{^https://www\.macports\.org/?$},
      "https://comp-soc.com/",
      "https://www.yelp.com",
      "https://chatgpt.com",
      'https://basecamp.com/shapeup',
      'https://rands-leadership.slack.com/archives/CUAAP1A3G',
      'https://www.scotlandis.com/scotsoft-2022/developer-conference/',
      'https://fellowship.mlh.io',
      'https://shepherd.com/best-books/becoming-a-great-open-source-software-engineer',
      'https://fs.blog/chestertons-fence/',
      'https://github.com/pulls',
      %r{^https://github\.com/issues\?},
      'https://www.manning.com/books/git-in-practice?a_bid=5688bbf4&a_aid=MikeMcQuaid',
      'https://blogs.oracle.com/java/annoucing-javaone-2014-rock-stars-v2',
      'https://www.mailmunch.com/blog/sales-funnel/',
      'https://www.kickstarter.com/projects/homebrew/brew-test-bot',
      'https://www.tripadvisor.com',
      'https://thewirecutter.com/blog/work-from-home-with-kids/',
      'https://thewirecutter.com/reviews/our-favorite-learning-apps-for-tablets-and-smartphones/',
      'http://www.computerweekly.com/news/450419369/How-to-avoid-technical-debt-in-open-source-communities',
      'https://podcasts.apple.com/sk/podcast/balancing-dads/id1483910799',
      'https://www.nytimes.com/2015/02/15/magazine/how-one-stupid-tweet-ruined-justine-saccos-life.html',
      'https://github.com/Homebrew/brew.sh/blob/bc5a12b3c94335a577629dbeffe225d88c000a75/_layouts/index.html#L4',
      'https://github.com/BrewTestBot',
      'https://www.numerama.com/tech/260469-comment-github-contribue-a-lessor-du-developpement-en-open-source.html',
      'https://github.com/MikeMcQuaid/GitInPractice#git-in-practice',
      'https://github.com/Homebrew/brew#donations',
      %r{^https://github\.com/.+/blob/.+#.+},
      'https://stackexchange.com/users/3692/mike-mcquaid',
      'https://stackoverflow.com/help/minimal-reproducible-example',
      'https://www.meetup.com/openuk-glasgow-edinburgh/events/296929069/',
      'https://venturebeat.com/business/github-says-fridays-are-for-open-source-work/',
      'https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en',
      'https://www.newscientist.com/article/2527761-flood-of-ai-garbage-is-pushing-open-source-developers-to-the-limit/',
      'https://www.splinter.com/meet-the-tweet-deleters-people-who-are-making-their-tw-1793845430'
    ],
    parallel: { in_processes: Etc.nprocessors },
    # GitHub's file viewer can return 503 while the raw file is available.
    swap_urls: {
      %r{\Ahttps://github\.com/([^/]+/[^/]+)/blob/([^?#]+)\z} => 'https://raw.githubusercontent.com/\1/\2'
    },
    validation: {
      report_eof_tags: true,
      report_invalid_tags: true,
      report_mismatched_tags: true,
      report_missing_doctype: true,
      report_missing_names: true,
      report_script_embeds: true
    }
  ).run
end
