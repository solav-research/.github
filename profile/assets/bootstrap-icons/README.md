# Bootstrap Icons — SOLAV README Assets

This folder contains a small, curated set of section icons used in selected SOLAV GitHub README files. These icons are navigational and decorative aids only; they are not SOLAV logos or part of the official logo artwork.

## Source and license

- **Library:** [Bootstrap Icons](https://github.com/twbs/icons)
- **Version:** 1.13.1
- **License:** MIT
- **License notice:** [LICENSE.txt](LICENSE.txt)

The SVG path artwork is sourced from the Bootstrap Icons 1.13.1 release. SOLAV's local variants use fixed fills for reliable appearance in GitHub Markdown.

## Available icons

| Glyph | Light variant | Dark variant | Use |
|---|---|---|---|
| journal-check | journal-check.svg | journal-check-dark.svg | Research assessment and document control |
| book-half | book-half.svg | book-half-dark.svg | Scholarly communication and research model |
| shield-check | shield-check.svg | shield-check-dark.svg | Integrity, safeguards, and responsibility |
| people | people.svg | people-dark.svg | Participation and accessibility |

## Colour pairing

| GitHub appearance | Fill |
|---|---|
| Light | #286C62 — established SOLAV institutional green |
| Dark | #8CCFC1 — supporting mint accent for dark surfaces |

The dark mint is an interface-support colour for these small icons. It does not alter the logo gradients or establish an expanded SOLAV logo palette.

## Usage in GitHub Markdown

In the organization profile README (located at the profile directory), use both variants together so GitHub can select the appropriate file for the viewer's appearance:

```html
<img src="./assets/bootstrap-icons/journal-check.svg#gh-light-mode-only" width="20" height="20" alt="" />
<img src="./assets/bootstrap-icons/journal-check-dark.svg#gh-dark-mode-only" width="20" height="20" alt="" />
```

For another repository, use the corresponding raw GitHub URL instead of the relative path. Keep the icons modest in size and reserve them for major sections. Avoid repeating an icon on every paragraph.

The copyright and permission notice for Bootstrap Icons is included in [LICENSE.txt](LICENSE.txt).
