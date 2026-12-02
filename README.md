# OILS — Open Innovation in Life Sciences · homepage prototype ("field notebook" edition, placeholders)

Static single page, no build step. Runs as is on GitHub Pages.

## Publish on GitHub Pages
1. Create a repository (for example `oils-website`).
2. Upload the **contents** of this folder (`index.html`, `assets/`, `img/`, `.nojekyll`, `README.md`) to its root.
3. *Settings → Pages → Deploy from a branch → main → / (root) → Save*.
4. The site appears at `https://<your-username>.github.io/oils-website/` after a minute.

## Files
| Path | What it is |
| --- | --- |
| `index.html` | The whole page: markup, styles, scripts |
| `assets/oils-logo.svg` | OILS logo, two blues (`#0037A0`, `#5CBEFA`), vector |
| `assets/oils-logo-white.svg` | OILS logo for dark backgrounds (used in "Night lab" mode) |
| `assets/favicon.svg` | Tab icon |

## Interactions
- **Night lab** button (top centre) switches the whole page to a navy theme.
- Windows with a title bar can be **dragged** (desktop) and **minimised** with ×.
- Call-out lines draw themselves on load; the island leans toward the cursor.
- Live Zurich time top right.
- Respects "reduce motion" system settings.

## Still placeholders
The next-event card, project facts beyond the 2026 hackathon, and the newsletter form (connect it to a form service such as Formspree or Tally).

## Graphics
All images and inline icons are **dashed placeholders** (`.phd` boxes and `.obj.phi` chips in `index.html`).
To fill one, replace the placeholder element with an `<img>` — for example
`<span class="obj phi" aria-hidden="true"></span>` → `<img class="obj" src="img/your-icon.webp" alt="">`.
Put the image files in a new `img/` folder.
