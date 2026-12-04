# harshilshahxyz.github.io

Source for my personal site, served by GitHub Pages at <https://harshilshahxyz.github.io>.

Plain HTML and one stylesheet, with no build step. Each tab is its own page:

| File | Page |
| --- | --- |
| `index.html` | Home |
| `research.html` | Research |
| `industry.html` | Industry |
| `code.html` | Code |
| `reading.html` | Reading list |
| `skills.html` | Skills |
| `style.css` | Shared styles |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | Browser and home-screen icons |
| `photo.jpg` | Home page photo (square; shown as a circle) |
| `resume.pdf` | Résumé linked from the home page; replace the file to update it |
| `img/` | Project previews and the VoGro icon |
| `og.png` | Image shown when a link to the site is shared |

To preview locally, run `python3 -m http.server` in this folder and open <http://localhost:8000>.

When adding a page, add its tab to the `<nav>` in every HTML file.

## Conventions

- **Color tint.** A `<span class="dot" style="--c:#RRGGBB">` inside an entry (or inside a section with `class="group"`) tints the links and tab underline on hover. Each new color also needs a matching `--tint` line in `style.css`.
- **Pictures.** Book covers load from Open Library and company icons from each company's site favicon; neither is stored here. If one fails to load, the colored tile or dot shows instead.
- **Reading status.** To mark a book, wrap its title and add a tag:

  ```html
  <div class="meta"><h3><a href="…">Title</a></h3><span class="tag done">Finished</span></div>
  ```

  Use `class="tag"` without `done` for "Reading".
- **Stylesheet version.** Pages load `style.css?v=N`. Bump `N` in every HTML file whenever `style.css` changes, so browsers don't pair new pages with an old cached stylesheet.
