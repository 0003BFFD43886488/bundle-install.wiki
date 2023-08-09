`https://github.com/notebook-t/bundle-install.wiki.git`

# Quickstart
Jekyll is a static site generator. It takes text written in your favorite markup language and uses layouts to create a static website. You can tweak the site’s look and feel, URLs, the data displayed on the page, and more.

Prerequisites 
[Permalink](https://jekyllrb.com/docs/#prerequisites)

Jekyll requires the following:

- Ruby version 2.5.0 or higher
- RubyGems
- GCC and Make

See [Requirements](https://jekyllrb.com/docs/installation/#requirements) for guides and details.

Instructions
[Permalink](https://jekyllrb.com/docs/#instructions)
Install all 
[prerequisites](https://jekyllrb.com/docs/installation/).

Install the jekyll and bundler 
[gems](https://jekyllrb.com/docs/ruby-101/#gems).

```Shell
gem install jekyll bundler
```
Create a new Jekyll site at `./myblog.`

```Shell
jekyll new myblog
```
Change into your new directory.
```Shell
cd myblog
```

Build the site and make it available on a local server.
```Shell
bundle exec jekyll serve
```
Browse to http://localhost:4000/
