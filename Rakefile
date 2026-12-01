require 'html-proofer'
require 'yaml'
require 'date'

# A post joins a series through its front matter. Liquid cannot report a wrong
# value there, the post just renders without its series navigation, so catch
# it here instead.
def check_series_front_matter
  known = Dir['_series/*.md'].map { |file| File.basename(file, '.md') }
  seen = {}
  errors = []

  Dir['_posts/*.md', '_drafts/*.md'].sort.each do |file|
    front_matter = File.read(file, encoding: 'utf-8')[/\A---\r?\n(.*?)\r?\n---\s*$/m, 1]
    next unless front_matter

    data = YAML.safe_load(front_matter, permitted_classes: [Date, Time]) || {}
    series = data['series']
    next unless series

    part = data['series_part']
    errors << "#{file}: no _series/#{series}.md for series '#{series}'" unless known.include?(series)
    unless part.is_a?(Integer) && part >= 1
      errors << "#{file}: series_part must be a whole number, 1 or higher, got #{part.inspect}"
    end

    first = seen[[series, part]]
    errors << "#{file}: same series_part as #{first}" if first
    seen[[series, part]] ||= file
  end

  abort(errors.join("\n")) unless errors.empty?
end

# rake test
desc "build and test website"

task :test do
  check_series_front_matter

  sh "bundle exec jekyll build"
  
  # Load config from YAML file
  config = YAML.load_file('.htmlproofer.yaml')
  site_url = YAML.load_file('_config.yml')['url']
  
  options = {
    allow_hash_href: config['allow_hash_href'] || true,
    allow_missing_href: config['allow_missing_href'] || false,
    ignore_empty_mailto: true,
    # Check links to this site against the build. A new page is not on the
    # live site until it is deployed.
    swap_urls: { %r{\A#{Regexp.escape(site_url)}/} => '/' },
    typhoeus: {
      headers: {
        "User-Agent" => "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36",
        "Accept" => "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8",
        "Accept-Language" => "en-US,en;q=0.5"
      },
      connecttimeout: 30,
      timeout: 60,
      ssl_verifypeer: true,
      followlocation: true
    },
    hydra: {
      max_concurrency: 10
    }
  }
  
  # Convert ignore_urls strings to regexes
  if config['ignore_urls']
    options[:ignore_urls] = config['ignore_urls'].map do |pattern|
      if pattern.start_with?('/') && pattern.end_with?('/')
        Regexp.new(pattern[1..-2])
      else
        pattern
      end
    end
  end
  
  # Convert ignore_files strings to regexes
  if config['ignore_files']
    options[:ignore_files] = config['ignore_files'].map do |pattern|
      if pattern.start_with?('/') && pattern.end_with?('/')
        Regexp.new(pattern[1..-2])
      else
        pattern
      end
    end
  end
  
  proofer = HTMLProofer.check_directory('./_site', options)
  retries_left = 2
  begin
    proofer.run
  rescue SystemExit
    # External sites fail now and then. When external links are the only
    # failures, check those links again, up to twice, before failing the run.
    failures = proofer.failed_checks
    raise unless retries_left.positive?
    raise unless failures.all? { |failure| failure.check_name == 'Links > External' }

    urls = failures.map { |failure| failure.description[/\AExternal link (\S+) failed/, 1] }
    raise if urls.include?(nil)

    retries_left -= 1
    sleep 10
    proofer = HTMLProofer.check_links(urls.uniq, options)
    retry
  end
end
