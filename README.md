# Shpg

Shpg generates static HTML pages from Ruby data and ERB templates. A
site contains its own pages, shared layouts, reusable template fragments
called granules, and assets such as stylesheets.

## Install from source

With Ruby and Bundler installed, clone the repository and install the
command-line tool.

```sh
git clone https://github.com/mash-97/shpg.git
cd shpg
bundle install
bundle exec rake install
```

## Generate a two-page site

Start in a directory where you want to create a new folder called `mango`.
Run the page and generation commands from inside that folder, alongside
`config.rb` and `pages.rb`.

```sh
shpg create_site mango
cd mango
shpg create_page fazlee
shpg generate
```

Open `output/index.html` and `output/fazlee.html` to check the result.
The stylesheet is copied to `output/assets/style.css`.

## Edit a page

- Initialize page-specific data in the `setup` method of `fazlee/fazlee.rb`.
- Use that data in `fazlee/fazlee.erb` to render the page body.
- Edit `layouts/default_layout.erb` for the shared page structure and
  `granules/html_head.erb` for the reusable head fragment.
- Edit the original assets in `assets/`.

Run `shpg generate` again to rebuild the output after editing the source.
For a local preview, run `shpg server` from the site directory and open
[the index page](http://127.0.0.1:3000/). Press Ctrl+C to stop the server.
