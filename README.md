# Hossein Moosavi Shoar — Academic Website

Personal academic site, built on the [al-folio](https://github.com/alshedivat/al-folio)
Jekyll theme. Pushes to `main` build automatically via GitHub Actions and deploy
to https://hossein-moosavi-shoar.github.io (~5 min).

## Where things live
| Content | File |
|---|---|
| Bio / homepage | `_pages/about.md` |
| Publications | `_bibliography/papers.bib` |
| News items | `_news/` (one `.md` per item, newest first) |
| CV data | `_data/cv.yml` (PDF re-rendered by rendercv on push) |
| CV PDF download | `assets/pdf/cv.pdf` |
| Theme config | `_config.yml` |

## Updating
Edit a file → commit → `git push`. No local Ruby needed.
`build.bat` gives a local preview (requires the local Ruby install).
