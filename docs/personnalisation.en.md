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

## Categories and sub-categories

The theme builds the sidebar from the `nav` section of `mkdocs.yml`. To group
pages, simply nest lists:

```yaml
nav:
  - Accueil: index.md
  - Système:
      - Installation:
          - Guide d'installation: guides/ps5-setup-guide.md
          - Commandes: commandes.md
      - Personnalisation: personnalisation.md
  - Wiki:
      - Installation du wiki: installation.md
      - Écrire une page: redaction.md
```

A name followed by `:` and no file creates a category; a name followed by a
`.md` file creates a link. The theme then shows:

- a first-level category (`Système`) as a section heading, not clickable;
- a sub-category (`Installation`) as a collapsible block, open when one of its
  pages is active;
- the pages of the deepest level below.

!!! note "Menu depth"
    The stock theme only renders two levels of categories: beyond that, pages on
    the fourth level are dropped from the sidebar. The wiki therefore ships a
    template override,
    [`overrides/templates/sidebar_section.html`](https://github.com/nexgen999/PS5-Fedora-Wiki/blob/main/overrides/templates/sidebar_section.html),
    enabled by `theme.custom_dir: overrides` in `mkdocs.yml`: sub-categories are
    rendered recursively, so a path such as "Installing applications › Gaming ›
    Steam › Millennium add-on › Overview" is shown in full.

### Section index

A category title is not clickable in the theme. So that a category stays
reachable, every category that itself contains sub-categories starts with an
`index.md` page (titled "Index") listing its pages and sub-categories: this is
the case for "First boot", "Installing applications", "Gaming" or "Steam". A
category whose children are all pages needs no index: the sidebar lists them
directly.

### Collapsible categories

Top-level categories are collapsible: only the one containing the current page
is open on load, and its title sticks to the top of the sidebar while
scrolling. This variant comes from `overrides/templates/sidebar.html`;
sub-categories open on click, and open automatically when they contain the
displayed page.

Two things to know:

- pages are ordered by their front matter (`order: 3`), categories by their
  position in `nav`;
- every category name must also be added to the i18n `nav_translations`,
  otherwise the English build keeps the French title. Titles containing `:` must
  be quoted in both `nav` and `nav_translations`.

For categories in the top bar instead, the theme offers `topbar_sections: true`:
the sidebar then only lists the pages of the active category.

## Layout

Navigation is a 256 px column on the left; the theme's "On this page" summary is
hidden so the documentation gets the full remaining width (see
`docs/css/fedora.css`).

The theme fixes the height of sidebar entries (30 px), so a label wrapping onto
two lines used to overlap the next entry. `docs/css/fedora.css` makes those
heights flexible, adds a little breathing room between entries and tightens the
indentation of nested levels, so deep menus stay readable.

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
