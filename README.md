# saifeddinebennaamia.github.io

Personal website of Saifeddine Ben Naamia, live at <https://saifeddinebennaamia.github.io>.

Built with the free [Hugo Blox Academic CV](https://hugoblox.com/templates/academic-cv) template (MIT). A GitHub Actions workflow (`.github/workflows/deploy.yml`) builds and publishes the site on every push to `main`.

**One-time setup:** in the repo's *Settings → Pages*, set **Source** to **GitHub Actions**.

## Where to edit things

| What | File |
| --- | --- |
| Name, bio, links, education, experience, skills, awards | `data/authors/me.yaml` |
| Profile photo | `assets/media/authors/me.png` |
| Home page sections | `content/_index.md` |
| CV page layout | `content/experience.md` |
| CV PDF (Download CV button) | `static/uploads/resume.pdf` |
| Projects | `content/projects/<name>/index.md` |
| Papers | `content/publications/<name>/index.md` (or add `publications.bib`) |
| Ideas / blog posts | `content/blog/<name>/index.md` |
| Menu | `config/_default/menus.yaml` |
| Colors, fonts, site settings | `config/_default/params.yaml` |

## Preview locally (optional)

Needs Hugo Extended 0.161.1, Go and Node.js:

```sh
npm install
hugo server
```
