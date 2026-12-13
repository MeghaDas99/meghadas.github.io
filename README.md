# Megha Das — personal website

Live at **https://meghadas99.github.io** (once the repository is named `meghadas99.github.io`).

Plain HTML + CSS, hosted on GitHub Pages. No build step: edit a file, commit, and the site updates in a minute or two.

## Where to edit what

| What | File |
|---|---|
| Home page title / tagline | `index.html` |
| Bio, photo, interest tags | `about.html` (photo: `images/megha.jpg`) |
| Research topics | `research.html` — one `<div class="card">` per topic |
| Publications | loaded automatically from ORCID; just keep ORCID up to date |
| CV summary + PDF | `cv.html` (instructions are in a comment at the top) |
| Contact details | `contact.html` |
| Colours, fonts, layout | `style.css` (colours are at the top, under `:root`) |

## Adding your CV PDF
1. Upload the file to the repository root, named exactly `CV.pdf`.
2. In `cv.html`, change `class="btn disabled"` to `class="btn solid"` and set the button text to `Download CV (PDF)`.

Hero image: ESO (CC BY 4.0).
