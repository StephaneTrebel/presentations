# SnowCamp 2027

SliDesk theme for talks at [SnowCamp 2027](https://snowcamp.io/) (Grenoble, 14–16 January 2027).

Source code, issues and contributions: [github.com/lgatellier/slidesk-snowcamp-theme](https://github.com/lgatellier/slidesk-snowcamp-theme).

## Install

```sh
slidesk theme install @lgatellier/snowcamp
```

The theme is installed in `themes/@lgatellier__snowcamp/` and its CSS is loaded automatically.

## Cover slide

Add the `cover` class to your first slide to get the SnowCamp banner:

```
## My talk title .[cover]
```

![Cover slide](preview/cover.webp)

## Sponsors slide

A "Merci aux sponsors" slide with the 2027 sponsors (Étoile, Flocon) and partners:

```
!include(themes/@lgatellier__snowcamp/sponsors.sdf)
```

![Sponsors slide](preview/sponsors.webp)

## Layout classes

### `.[title-top]`

Title at the top of the slide (see `title_top.sdf`).

![title-top layout](preview/title-top.webp)

### `.[text-left]`

Left-aligned text and headings (see `text_left.sdf`).

![text-left layout](preview/text-left.webp)

### `.[split]`

Two columns, using `<div class="content"><div>…</div><div>…</div></div>` (see `splited.sdf`).

![split layout](preview/split.webp)

### `.speaker`

Speaker block with a round photo (see `speaker-single.sdf` and `speakers.sdf`).

![One speaker](preview/speaker.webp)

![Two speakers](preview/speakers.webp)
