

# Installing packages with a Gemfile on Elastic Beanstalk

To use RubyGems to install packages that your application requires, include a `Gemfile` file in the root of your project source.

**Example Gemfile**  

```ruby
source "https://rubygems.org"
gem 'sinatra'
gem 'json'
gem 'rack-parser'
```

Elastic Beanstalk does the following in your application directory. For more information about Bundler, see the [Gemfiles](https://bundler.io/man/gemfile.5.html) and [Bundle](https://bundler.io/man/bundle.1.html) pages on the Bundler.io website. For when these steps run, see [Instance deployment workflow](platforms-linux-extend.workflow.md).

1. If a `Gemfile` is present, runs `bundle install`. If your source bundle contains a `vendor/cache` directory, Bundler installs gems only from `vendor/cache`.

1. If your `Rakefile` defines an `assets:precompile` task, runs `bundle exec rake assets:precompile` on every instance. During an application deployment, if it defines a `db:migrate` task, runs `bundle exec rake db:migrate` on only one instance in the environment. To skip these tasks, set `RAILS_SKIP_ASSET_COMPILATION` or `RAILS_SKIP_MIGRATIONS` to `true`.

In deployment mode (the default), Bundler requires a `Gemfile.lock` that matches your `Gemfile` and installs gems into `vendor/bundle`. If the lock file needs an update, the deployment fails. To fix it, regenerate `Gemfile.lock` or set `BUNDLER_DEPLOYMENT_MODE` to `false`.

Bundler doesn't install gems in the groups listed in the `BUNDLE_WITHOUT` environment property. To install all groups, set `BUNDLE_WITHOUT` to an empty value.

If there's no `Procfile`, Elastic Beanstalk starts your application with Puma. Include `puma` in your `Gemfile` and `Gemfile.lock` so that it runs your version with your bundle. To use another application server, such as Passenger, add it to your `Gemfile` and start it from a [Procfile](ruby-platform-procfile.md).