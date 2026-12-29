# fraschispa.github.io

Personal academic website, published with GitHub Pages at https://fraschispa.github.io.

GitHub rebuilds the site by itself after every commit. To edit a page, open the file on GitHub and press the pencil icon.

| To change | Edit |
|---|---|
| Home page | `index.md` |
| Curriculum | `cv.md` |
| Journal articles | `_data/articles.yml` (newest first; add `code:` with a GitHub or OSF link to show the icon, `selected:` with one sentence to show the article on the home page) |
| Chapters and proceedings | `_data/chapters.yml` |
| Work in progress | `_data/progress.yml` |
| Name, role, motto on the home page | `_includes/hero.html` |
| Personal paragraph on the home page | `_includes/personal.html` |
| ORCID and GitHub links at the bottom of every page | `_layouts/default.html` |
| Instagram link under the photographs | `instagram:` in `_config.yml` |
| Courses | `teaching.md` |
| Contact details | `contact.md` |
| Photography page | `photography.md`; upload pictures to `assets/photography/` and they appear in the gallery, in file name order; captions and proportions are in `_data/photos.yml` |
| Photo | replace `assets/photo.jpg` |
| University logo | `assets/unipi-logo.svg`, the unmodified file from www.unipi.it (delete it to remove the logo). The university does not allow recolouring or redrawing it |

To preview locally: `gem install jekyll -v 3.10.0`, then `jekyll serve`.
