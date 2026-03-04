# frozen_string_literal: true

source 'https://rubygems.org/'

git_source(:github) do |repo_name|
  repo_name = "#{repo_name}/#{repo_name}" unless repo_name.include?('/')
  "https://github.com/#{repo_name}.git"
end

gem 'rails', '~> 7.2.0'                  # https://github.com/rails/rails
gem 'psych', '4.0.0'
gem 'elastic-apm'
gem 'dalli'                              # https://github.com/mperham/dalli (memcache)
gem 'connection_pool', '~> 2.2'
gem 'devise'                             # https://github.com/plataformatec/devise (Authentication)
gem 'graphiql-rails'                     # https://github.com/rmosolgo/graphiql-rails
gem 'graphql'                            # https://github.com/rmosolgo/graphql-ruby
gem 'graphql-batch'
gem 'haml'                               # https://github.com/haml/haml
gem 'jbuilder', '~> 2.5'                 # Build JSON APIs with ease. Read more: https://github.com/rails/jbuilder
gem 'jquery-rails'                       # Use jquery as the JavaScript library
gem 'jwt', '~> 2.0'                      # https://github.com/jwt/ruby-jwt
gem 'passenger'                          # https://github.com/phusion/passenger
gem 'rack-cors'                          # https://github.com/cyu/rack-cors (CORS)
gem 'term-ansicolor'                     # https://github.com/flori/term-ansicolor
gem 'xmlrpc'                             # https://github.com/ruby/xmlrpc
gem 'rails_semantic_logger'              # https://github.com/rocketjob/rails_semantic_logger
gem 'nokogiri', '>= 1.11.4'
gem 'sentry-ruby'                        # https://github.com/getsentry/sentry-ruby
gem 'sentry-rails'
gem 'ed25519'
gem 'bcrypt_pbkdf'
gem 'rexml'

group :development, :test, :ci do
  gem 'pry-byebug'
  gem 'simplecov'                        # https://github.com/colszowka/simplecov (Codecoverage)
  gem 'rspec-rails'
  gem 'webmock'
  gem 'vcr'
  gem 'factory_bot_rails'
  gem 'license_finder'
  gem 'puma', '>= 5.3.1'
  gem 'dotenv-rails'
  gem 'rspec-json_expectations', '~> 2.2'

  # Capybara, the library that allows us to interact with the browser using Ruby
  gem 'capybara'

  gem 'graphql-schema_comparator'
end

group :development, :ci do
  gem 'bundler-audit', require: false    # https://github.com/rubysec/bundler-audit (Audit Gemfile)
  gem 'capistrano', '~> 3.16.0'
  gem 'capistrano-rails'                 # https://github.com/capistrano/rails (deployment)
  gem 'capistrano-rbenv'                 # https://github.com/capistrano/rbenv
  gem 'capistrano-rbenv-install'         # https://github.com/capistrano-plugins/capistrano-rbenv-install/
  gem 'capistrano-bundler'               # https://github.com/capistrano/bundler
  gem 'capistrano-linked-files'          # https://github.com/runar/capistrano-linked-files
  gem 'capistrano-shell', require: false # https://github.com/marshall-lee/capistrano-shell
  gem 'rubocop'                          # https://github.com/bbatsov/rubocop (static code analyzer)
  gem 'rubocop-rspec'
  gem 'sshkit'                           # https://github.com/capistrano/sshkit
  gem 'version_sorter'                   # https://github.com/defunkt/version_sorter (sort git tags in deployment)
  gem 'better_errors'                    # https://github.com/charliesome/better_errors (nice error pages in development)
  gem 'asciidoctor'
end

group :development do
  gem 'foreman'
  gem 'listen'                           # https://github.com/guard/listen
  gem 'pry-rails'                        # https://github.com/pry/pry/wiki/Setting-up-Rails-or-Heroku-to-use-Pry
  gem 'web-console', '>= 3.3.0'          # Access an IRB console on exception pages or by using <%= console %> anywhere in the code.
end

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem 'tzinfo-data', platforms: %i[mingw mswin x64_mingw jruby]

gem 'ffi', '~> 1.15'

gem "sprockets-rails"
