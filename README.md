# staticsite
Repo for hosting static sites

## Local build
Don't forget to use `chruby` to select the proper ruby version:
```sh
source /opt/homebrew/opt/chruby/share/chruby/chruby.sh
chruby 3.4.7
bundle install
```
Start up the webserver:
```sh
bundle exec jekyll serve
```