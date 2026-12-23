# Some Assembly Required

A relationship guide for couples, by a couple. One long document, read in one
sitting — not a blog, not a collection of essays. The content lives in
`index.md`; `WORKBOOK.md` is the living project tracker and is excluded from
the build.

## Brand

This site uses the **BoundlessDuo design system**.

- Source of truth: https://github.com/theboundlessduo/boundlessduo-brand
- Browsable version: https://claude.ai/artifact/FxWiBwM3CCKjUS7qaugf4N
- Local copies live at `assets/css/tokens.css`, `assets/css/main.css` and
  `assets/css/reading.css`. They are **synced, not authored here** — run
  `bash scripts/sync-brand.sh` (or `scripts/sync-brand.ps1`) to refresh them.
  Never hand-edit any of them; a change belongs in the brand repo.
- `assets/css/site.css` is this repo's own, and is the only stylesheet here
  that may be edited. `_includes/head.html` is hand-pasted from the brand
  repo's `site/head.html` and is deliberately not synced — re-read the brand
  copy when it changes.

Rules that apply to every change in this repo:

1. **No raw hex or pixel values.** Use `var(--brand)`, `var(--ink)`,
   `var(--space-5)`, `var(--radius-lg)`. If a value you need has no token, say
   so rather than inventing one. Where you mean "this page's accent", write
   `var(--accent)`, not `var(--heart)` — in this collection `--accent` is dusk.
2. **Both themes.** `data-theme` is `light` (Marble) or `dark` (Lamplight) and
   is set before paint in `_includes/head.html`. Check any visual change in both.
2b. **Collections.** `data-collection` is `travel` or `readingbook`, and
   **absent means travel**. This is the readingbook site: `_layouts/default.html`
   sets `readingbook` on `<html>` and `head.html` links `reading.css` after
   `main.css`. That order is not negotiable.
3. **Never publish real names.** All content is credited to BoundlessDuo. No
   bylines, no names in footers, metadata or captions.
4. **No faces in imagery**, and no media binaries beyond the small brand marks
   already in `assets/img/` — host elsewhere and reference by URL.
5. Long-form text: use `var(--measure)`, `var(--body-size)` and
   `var(--body-leading)` rather than fixed values — 64ch / 19px / 1.75 here.
   Fraunces is display-only across the brand **except** as readingbook's body
   face, which is this site. That is why the Google Fonts link in `head.html`
   matters more here than on the travel site.
6. **Caps are for tags, chips and table column headers only.** Never a
   tracked-out eyebrow over a heading — that is sentence case.

## The essay wrapper

`_layouts/essay.html` wraps the rendered markdown in `.essay-body` inside
`.essay`. **Do not flatten it.** The title, dateline and standfirst are
paragraphs too, so a rule aimed at `.essay p` indents the standfirst and hangs
the opening initial off the dateline instead of off the prose. See
`site/APPLYING.md` §2.1 in the brand repo.

Page furniture comes from front matter, not from the markdown body:
`title`, `dateline`, `standfirst`. `index.md` must not open with an `# H1` —
the layout supplies it.

## Local preview

```
bundle install
bundle exec jekyll serve
```

Served as a project site at `theboundlessduo.github.io/some-assembly-required/`,
so asset links go through `relative_url`. An absolute `/assets/...` path
resolves to the org root, which publishes nothing.
