# odin-homepage

The Homepage project from [The Odin Project](https://www.theodinproject.com/lessons/node-path-advanced-html-and-css-homepage), the final project of the Advanced HTML and CSS course. A responsive homepage built to a design given in three sizes: desktop, tablet and phone.

![The homepage hero, with the name GTDae and an About me panel](docs/screenshot.jpg)

**Live:** https://gtdae.github.io/odin-homepage/

## The three layouts

| Width | Header | Projects | Contact |
|-------|--------|----------|---------|
| Under 600px | Picture with the name over it, About me underneath | One column | Text above the picture |
| 600px to 999px | Picture floats left, About me text wraps round it, name at the top right | Two columns | Side by side from about 650px |
| 1000px and up | Picture and About me card side by side | Three columns | Side by side |

Measured in headless Chrome at 11 widths from 320px to 1920px: no sideways scrolling and nothing sticking out past the edge at any of them.

## How the responsiveness is done

Most of it uses no media queries at all.

- **The page column** is `width: min(100% - 2rem, 68rem)`. It fills a phone and stops growing on a wide monitor.
- **Pictures** have `max-width: 100%` and `height: auto`, so they shrink with their box and keep their shape.
- **The project grid** is `repeat(auto-fit, minmax(min(100%, 17.5rem), 1fr))`, as many columns as fit.
- **The contact section** is a wrapping flex row. The picture and the text sit side by side until there is no room, then stack.
- **Project screenshots** come in two sizes. `srcset` and `sizes` let the browser pick the small one when the card is small.

Three media queries do the rest:

1. From 600px, the section headings move from the centre to the left.
2. From 600px to 999px, the tablet header. The picture is floated, so the text wraps round it. The About me card is an ordinary block, and blocks ignore floats, so its background runs behind the picture. That one float gives the whole overlapping effect in the design.
3. From 1000px, the header becomes a two column grid.

The slanted block of colour behind the header is a plain box with `clip-path: polygon(...)` cutting one corner off.

## What is different from the design

- **Colours and fonts** are GTHD's, which the brief allows.
- **No stock photos.** The header picture and the contact picture are SVGs drawn for this page.
- **The project cards are real.** Fifteen of my own projects, newest first, with screenshots and working links. The nine added for the Getting Hired course include four back end projects that are not deployed yet, so those link to their code only.
- **No phone number, email or street address.** This is a public page. Contact is through GitHub.
- **One social link,** GitHub.

## Accessibility

Checked with axe at 320px and 1440px, no violations. Landmarks (`header`, `main`, `footer`), one `h1`, a skip link, alt text on every picture, a name on every icon link, and visible focus outlines.

## Credits

See [CREDITS.md](CREDITS.md).
