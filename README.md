# saifeddinebennaamia.github.io

Personal website of Saifeddine Ben Naamia, served by GitHub Pages at
<https://saifeddinebennaamia.github.io>. It's a plain Jekyll site with no external theme, so GitHub builds it automatically on every push to `main`.

## Where to edit things

| What | File |
| --- | --- |
| Name, role, affiliation, social links | `_config.yml` |
| About page (bio, interests, news) | `index.md` |
| Profile photo | `assets/img/` (then update the path in `index.md`) |
| CV entries | `_data/cv.yml` |
| CV PDF | `assets/files/cv.pdf` |
| Projects | `_data/projects.yml` |
| Papers | `_data/papers.yml` (PDFs go in `assets/files/`) |
| Ideas / blog posts | `_posts/YYYY-MM-DD-title.md` |
| Colors and layout | `assets/css/style.css` |

## Preview locally (optional)

```sh
bundle install
bundle exec jekyll serve
# open http://localhost:4000
```
