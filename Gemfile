source 'https://rubygems.org'
gemspec

rails_version = ENV['RAILS_VERSION'] || '8-1'

gem 'rake'
gem 'rspec'

if ENV.fetch('COVERAGE', nil) == 'true'
  gem 'simplecov'
  gem 'simplecov-cobertura'
end

eval_gemfile("gemfiles/rails-#{rails_version}.gemfile")

rails_branch = rails_version == 'edge' ? 'main' : "#{rails_version}-stable"
git 'https://github.com/rails/rails.git', branch: rails_branch do
  gem 'activesupport'
  gem 'activerecord'
end
