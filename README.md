# links

Link page served at https://links.stackpwn.in via GitHub Pages.

Plain HTML and CSS, no build step. Based on [LittleLink](https://github.com/sethcottle/littlelink) (MIT, see `LICENSE.md`).

## Editing

- **Links:** each button is one `<a>` in `index.html`. The second class (`button-github`, `button-default`, ...) picks the colours from `css/brands.css`; the icon is a file in `images/icons/`.
- **Theme:** set the class on `<html>` to `theme-auto`, `theme-light` or `theme-dark`.
- **Look:** page colours, fonts and sizes are in `css/style.css`; per-button colours are the `--button-text`, `--button-background` and `--button-border` variables in `css/brands.css`.

## Preview

```sh
python3 -m http.server 4001
```

Then open http://localhost:4001.
