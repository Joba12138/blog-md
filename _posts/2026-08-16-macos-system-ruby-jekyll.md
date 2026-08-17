---
title: 十二、macOS 系统自带 Ruby，装不了 Jekyll
date: 2026-08-16 21:40:00 +0800
categories: [开发环境]
tags: [macos, ruby, jekyll, chirpy]
description: gem install 报 /Library/Ruby/Gems/2.6.0 没写权限时，不要 sudo。Chirpy 还要求 Ruby 3.x，4.0 会直接装不上。
---

今天把博客从 `jekyll new` 换成 Chirpy，卡在第一行：

```console
gem install bundler jekyll
```

报错：

```text
ERROR:  While executing gem ... (Gem::FilePermissionError)
    You don't have write permissions for the /Library/Ruby/Gems/2.6.0 directory.
```

## 不要 sudo

`/usr/bin/ruby` 是 macOS 自带的 2.6，gem 家目录在 `/Library/Ruby/Gems/2.6.0`。那是系统目录，本来就不该往里面塞博客依赖。`sudo gem install` 能装进去，以后权限、升级、和系统更新全是坑。

机器上其实已经有 Homebrew 的 Ruby，只是 PATH 没指过去，所以 `which ruby` 仍是系统那份。

## Chirpy 还不能用 Ruby 4

Homebrew 默认的 `ruby` 现在是 **4.0.2**。Chirpy 7.6 的 gemspec 写的是 `Ruby ~> 3.1`，也就是 3.1 以上、不到 4.0。用 4.0 跑 `bundle install` 会直接版本冲突。

需要的是 keg-only 的 3.4：

```bash
brew install ruby@3.4
```

然后把 PATH 放到 `~/.zshrc` 前面（不要用默认的 `/opt/homebrew/opt/ruby`，那是 4.0）：

```bash
export PATH="/opt/homebrew/opt/ruby@3.4/bin:$PATH"
export PATH="/opt/homebrew/lib/ruby/gems/3.4.0/bin:$PATH"
```

`source ~/.zshrc` 之后确认：

```bash
which ruby
# /opt/homebrew/opt/ruby@3.4/bin/ruby
ruby -v
# ruby 3.4.x
```

## 站点里用 Bundler，不要全局装 Jekyll

Chirpy 用 starter 的 `Gemfile`，主题是 `jekyll-theme-chirpy`。在仓库根目录：

```bash
bundle config set --local path 'vendor/bundle'
bundle install
bundle exec jekyll serve
```

本地是 <http://127.0.0.1:4000>。生产构建：

```bash
JEKYLL_ENV=production bundle exec jekyll b
```

把 `_site/` 同步到服务器，Nginx 指过去即可。Jekyll 不用在生产环境常驻。
