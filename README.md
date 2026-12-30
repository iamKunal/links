# links

Link page served at https://links.stackpwn.in via GitHub Pages.

A single Jekyll page driven by YAML. Styling and icons come from [LittleLink](https://github.com/sethcottle/littlelink) (MIT, see `LICENSE.md`).

## Editing

- **Links and sections:** `_data/links.yml`. Each section has a title and a list of links; each link has `title`, `url`, `style` and `icon`.
  - `style` is a `button-<style>` class in `css/brands.css` (for example `github`, `linked`, `x`, `default`).
  - `icon` is a file name in `images/icons/` without `.svg`.
- **Name, tagline, avatar, theme:** `_data/profile.yml`.
- **Look:** section and other local styles are in `css/custom.css`. `css/style.css`, `css/brands.css` and `css/reset.css` are LittleLink's files, kept unmodified so they are easy to update.
- **Markup:** `index.html`.

## Preview

```sh
bundle install
bundle exec jekyll serve --port 4001
```

Then open http://localhost:4001.
