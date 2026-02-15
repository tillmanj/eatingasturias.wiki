This is a collection of hints and reminders for dealing with small annoyances that crop up when using or running the Jekyll static site generator.

# Multiple Jekyll Environments
If you want to have multiple environments for jekyll development (such as a local dev environment separate from your production environment) you can do that by abusing precedence in config files.

By running:
```bash
bundle exec jekyll s --config _config.yml,_config_dev.yml --watch --unpublished --incremental --livereload
```
we can serve a site using two confog files. The second (_dev) overwrites the first and allows you to do things like this:
```yaml
#
# This file should NEVER be checked in to GitHub. It is full of secrets and lies
#

# Don't generate feed files in dev
environment: development

# Don't minify SCSS in dev
# See https://github.com/jekyll/jekyll-sass-converter#usage
sass:
  style: expanded
```

# Updates
I like to update my Jekyll install as often as I remember to, which works out to a couple times a month in practice.

```bash
bundle outdated
...
bundle update
```
Most of what you will see as output from `bundle outdated` are soft dependencies of things in `group :jekyll-plugins`. However, they are also enumerated in `group :ruby_gems` for checking against. You can run `bundle update --conservative --group ruby_gems` to see if any of them have updates that don't break dependencies in `jekyll_plugins` or elsewhere in the gemfile