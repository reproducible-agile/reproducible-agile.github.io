# Reproducible Computational Geosciences

[![Join the chat at https://gitter.im/reproducible-agile](https://badges.gitter.im/reproducible-agile/reproducible-agile.github.io.svg)](https://gitter.im/reproducible-agile?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

[Go to workshop website](https://reproducible-agile.github.io/2017/)

## Site management

The design is based on [Hyde](https://github.com/poole/hyde) by Mark Otto.
The site builds with Ruby 3.3 (tested with 3.3.8 on Ubuntu 26.04), either the system Ruby or one managed with [`rvm`](https://rvm.io/).

```bash
# once: install required software (system Ruby on Ubuntu)
sudo apt install ruby-dev ruby-bundler build-essential
# or with rvm: rvm install 3.3 && rvm use 3.3

# install the gems into a folder outside of the repository
export BUNDLE_PATH=$HOME/.local/share/bundle/reproducible-agile
bundle install

# build and serve the site at http://127.0.0.1:4000/
bundle exec jekyll serve
```

### Ribbon

A generic "Fork me" ribbon has been added and can be configured (text, link) in the file `_config.yml`. The color is configured in `public/css/agile.css`. The ribbon appears on all pages via `_layouts/default.html`, and stylesheets are included in `_includes/head_default.html` if enabled.

### Exclude pages from menu

If you do not want a page to appear in the left hand side menu, include the parameter `exclude_from_nav: true` in the page's frontmatter.

### Privacy

External CDN links were replaced with local copies as follows:

- `https://cdnjs.cloudflare.com/ajax/libs/anchor-js/3.2.1/anchor.min.js` saved to `public/js/`
- `https://cdnjs.cloudflare.com/ajax/libs/github-fork-ribbon-css/0.2.0/gh-fork-ribbon.min.css` saved to `public/css/` (same for IE9 variant `.ie.min.css`)

Google Fonts stored locally using https://google-webfonts-helper.herokuapp.com.
Font Awesome manually downloaded from https://fontawesome.com/v4.7.0/.
