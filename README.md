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

To preview locally, run `python3 -m http.server` in this folder and open <http://localhost:8000>.

When adding a page, add its tab to the `<nav>` in every HTML file.
