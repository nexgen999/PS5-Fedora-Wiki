---
title: Wiki setup
order: 5
---

The documentation is built with [MkDocs](https://www.mkdocs.org/) and the
[mkdocs-shadcn](https://github.com/asiffer/mkdocs-shadcn) theme.

## Requirements

- Python 3.10 or newer
- `pip`

## Local environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

The site is then served on <http://127.0.0.1:8000> and reloads on every change to
`docs/` or `mkdocs.yml`.

## Build the static site

```bash
mkdocs build --strict
```

The output goes to `site/` (`--strict` turns warnings into errors, which keeps a
broken site from being published).

## Add a page

1. Create a Markdown file in `docs/`.
2. Reference it in the `nav` section of `mkdocs.yml`.
3. Set an `order` in the page front matter to control its place in the sidebar:

```yaml
---
title: My page
order: 4
---
```

For a translated page, use the language suffix: `my-page.md` (French) and
`my-page.en.md` (English).
