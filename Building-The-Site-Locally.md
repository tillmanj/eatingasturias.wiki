## Ruby Dependencies
the first step is to make sure you have the Ruby dependencies installed:

```bash
apt install ruby bundler
```

## Webrick
Now, if you are running Ruby 3.0.0 or above, you'll need to also install webrick. This will modify Gemfile and Gemfile.lock, please be careful not to check these in with your modifications:
```ruby
ruby --version
ruby 3.1.2p20 (2022-04-12 revision 4491bb740a) [x86_64-linux-gnu]
bundle add webrick
[...]
```

## Jekyll Installation
Install Jekyll via Ruby:
```bash
gem install bundler jekyll
```
This will also install [Bundler](http://bundler.io/) for easier gem management later on

You may also need to add Nokogiri against the Windows MSYS2 [standard system libraries](https://nokogiri.org/tutorials/installing_nokogiri.html#installing-using-standard-system-libraries):
```bash
ridk exec pacman -S mingw-w64-ucrt-x86_64-libxslt
gem install nokogiri --platform=ruby -- --use-system-libraries
```

## Clone the existing site:
```bash
git clone https://github.com/tillmanj/eatingasturias
```
*see the Github docs for more on [cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)*

### Install/Update Plugins and Extensions
Using *Bundler* that we installed earlier, we add all the Ruby gem plugins necessary to run the site. This is the last step before the site can be run locally.
```bash
bundle install
git add Gemfile Gemfile.lock
```

## Start the server
To (finally) see the site live and running locally on your machine, run the following command from the root folder of the site:
```bash
bundle exec jekyll s --config _config.yml --watch --unpublished --incremental --livereload
```