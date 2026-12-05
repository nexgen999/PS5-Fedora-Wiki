---
title: Customization
order: 6
---

## Fedora palette

The theme colours are the shadcn CSS variables, redefined in
[`docs/css/fedora.css`](css/fedora.css) from the official Fedora brand colours:

| Colour           | Code      | Usage                                |
| ---------------- | --------- | ------------------------------------ |
| Fedora Dark Blue | `#294172` | Sidebar headings                     |
| Fedora Blue      | `#3C6EB4` | Links, buttons (5.1:1 on white)      |
| New Fedora Blue  | `#51A2DA` | Focus rings, dark mode               |
| Fedora Blue 5    | `#E8EFF8` | Hover backgrounds, separators        |
| Friends Magenta  | `#DB3279` | Secondary accent                     |

Body text is `#1C2740` on white (≈ 14:1) and `#E8EFF8` on `#101827` in dark mode
(≈ 13:1), to stay comfortable to read.

To change a colour, edit the matching variable in `docs/css/fedora.css`:

```css
:root {
  --primary: #3c6eb4; /* links and buttons */
}
```

## Layout

Navigation is a 240 px column on the left; the theme's "On this page" summary is
hidden so the documentation gets the full remaining width (see
`docs/css/fedora.css`).

## Languages

The site is bilingual, powered by `mkdocs-static-i18n`:

- French is the default language and is served at `/`;
- every page can be translated with the `.en.md` suffix, and is then served at
  `/en/…`;
- with `fallback_to_default: true`, a page that is not translated yet simply
  shows the default language, so you never duplicate the whole wiki;
- the FR / EN switch in the header comes from `docs/js/lang-switch.js`, because
  the shadcn theme has no language selector of its own.

## Extensions and plugins

- `mkdocs-static-i18n` — French / English versions of every page.
- `mkdocs-glightbox` — images zoom into a lightbox, with the alt text as caption.
- `mkdocs-video` — `![type:video](…)` embeds a YouTube or Vimeo player.
- `mkdocs-minify-plugin` — minifies the generated HTML, CSS and JS.

See [Writing a page](redaction.md) for the markup of images, videos and download
buttons.

## Theme options

The options used in `mkdocs.yml`:

- `show_title` — shows the site name in the top bar;
- `show_stargazers` — shows the repository star count;
- `hide_source_files` — does not publish the Markdown sources;
- `pygments_style` — light and dark syntax highlighting;
- `katex_options` — required as soon as `pymdownx.arithmatex` is enabled.

!!! note "katex_options"
    Leaving `katex_options` empty (`{}`) is enough. With `null`, version 0.13.0 of
    the theme raises an `AttributeError` as soon as `pymdownx.arithmatex` is
    enabled.
