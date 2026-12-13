# alagueroa.github.io

Personal website of Antoine Alaguero, built with Jekyll and served by GitHub Pages.
GitHub rebuilds the site after each push to `main`.

## Where things live

| What you see | File to edit |
| --- | --- |
| Papers (Papers page, and the latest three on the home page) | `_data/articles.yml` |
| Conferences, seminars and schools | `_data/talks.yml` |
| Positions, teaching, other work | `_data/positions.yml` |
| Education | `_data/education.yml` |
| Outreach and organisation of events | `_data/activities.yml` |
| Languages, expertise, skills | `_data/skills.yml` |
| Name, job title, institute, email, links, menu | `_config.yml` |
| Science page text and figures | `science/index.html` |
| Short intro and photo on the About page | `about/index.html` (top of the file) |
| Colours, fonts, layout | `css/main.css` |

Each `_data/` file starts with a comment listing its fields. Copy an existing
entry, paste it, and change the values. Keep the indentation (spaces, not tabs),
and put text containing a colon `:` in "quotes".

## Adding a paper

Put it at the **top** of `_data/articles.yml`, and the PDF in `assets/articles/`:

```yaml
- title: "Title of the paper"
  authors: "First Author, Antoine Alaguero, Third Author"
  year: 2026
  venue: "A&A, 700, A12"
  abstract: "The abstract…"
  links:
    - label: "View on ADS"
      url: "https://ui.adsabs.harvard.edu/abs/…"
    - label: "Download PDF"
      url: "/assets/articles/Alaguero+2026.pdf"
```

Your name is put in bold automatically.

## Adding a conference, seminar or school

Add it anywhere in `_data/talks.yml`; entries are sorted by date and grouped by year automatically.

```yaml
- kind: conference          # conference, seminar or school
  event: Protostars and Planets VIII
  place: Kyoto, Japan
  start: 2026-11-02         # YYYY-MM-DD
  end: 2026-11-07           # leave out for a one-day event
  contributions:
    - type: Contributed talk   # or Invited talk, Poster, Seminar
      title: "Title of the talk"
```

For a school, replace `contributions` with `description: "One sentence."`

## Adding a position, degree or outreach activity

Put it at the **top** of its section in `_data/positions.yml`, `_data/education.yml`
or `_data/activities.yml`. Dates are free text there, e.g. `when: September 2026 – present`.

## Previewing locally (optional)

```sh
gem install jekyll
jekyll serve
```

Then open http://localhost:4000.
