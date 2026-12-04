# kaustubanand.com

Personal academic website of Kaustub P. Anand, built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll template.

- Bio: `_pages/about.md`
- Publications: `_bibliography/papers.bib`
- CV page: `_data/cv.yml` (PDF: `Kaustub_CV.pdf`)
- Projects: `_projects/`
- News: `_news/`

Local preview: `bundle install && bundle exec jekyll serve`, then open http://localhost:4000.

Before adding photos, strip location metadata, e.g. `exiftool -all= photo.jpg`.
