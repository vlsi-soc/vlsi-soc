# Maintaining the VLSI-SoC website

How to keep https://vlsi-soc.com up to date. For a quick start, see `README.md`.

The site is a static Jekyll site. Every push to `main` builds it and publishes it to
GitHub Pages through `.github/workflows/jekyll.yml`, usually within 1–2 minutes.
There is no staging site: **pushing to `main` is publishing**.

## Setup

1. Get write access to the `vlsi-soc` GitHub organization.
2. Install Ruby 3.x and Bundler (`gem install bundler`). The deploy pipeline uses Ruby 3.4.
3. Clone and install:

   ```bash
   git clone git@github.com:vlsi-soc/vlsi-soc.git
   cd vlsi-soc
   bundle install
   ```

4. Preview with `bundle exec jekyll serve` and open http://localhost:4000.
   Restart the server after changing `_config.yml`.

Small text fixes can be made directly on github.com (pencil icon, then *Commit changes*).
They deploy straight away, so check the live site afterwards.

## Repository layout

Each page is a short `.md` file that includes HTML blocks from `_includes/`, and those
blocks read their content from `_data/`. To change what a page says, find its data file.

| Path | What it is |
| --- | --- |
| `*.md` (root) | One file per page: `index`, `committee`, `submission`, `specialsession`, `phd`, `program`, `registration`, `travel`, `sponsorship`, `prevconference` |
| `_data/*.yml` | The content: names, dates, texts, lists |
| `_includes/*.html` | Reusable page blocks (navigation, footer, hero banner, keynotes, deadlines…) |
| `_layouts/default.html` | The page shell shared by every page |
| `_config.yml` | Site title, URL, build settings and the list of excluded files |
| `_config_archive.yml` | Extra settings used only when freezing a past edition |
| `css/`, `js/` | Styles and front-end scripts |
| `img/` | Speaker photos in the root, plus `carousel/`, `logos/`, `accommodation/`, `event/` |
| `docs/` | Public downloads (calls for papers, camera-ready instructions, sponsor form…) |
| `scripts/` | Python tool that generates the keynote-speaker banner images |
| `templates/` | Organizer paperwork. Must stay out of the published site (see Gotchas) |
| `<year>/` (e.g. `2026/`) | Frozen copy of a past edition, served at `/<year>/`. Do not edit |

| Data file | Controls |
| --- | --- |
| `conference.yml` | Name, edition, location, dates, venue, and `show_full_nav` |
| `home_intro.yml` | Home page intro text and theme |
| `news.yml` | News items on the home page, newest first |
| `deadlines.yml` | Important dates box |
| `carousel.yml` | Slider images at the top of each page |
| `topics.yml` | Conference tracks and topics |
| `keynotes.yml` | Keynote and tutorial speakers, panel, bios, abstracts |
| `special_sessions.yml` | Call for special sessions and accepted sessions |
| `phd_forum.yml` | PhD & Student Forum page |
| `organizing_committee.yml`, `program_committee.yml`, `steering_committee.yml` | Committee page |
| `sponsors.yml` | Logo bar and sponsor list |
| `contacts.yml` | Contact people in the footer (shows "To be announced" when empty) |
| `previous_conferences.yml` | Past editions list; `highlight: true` marks the current one |

Any `conference.yml` value set to `"TBA"` is hidden or replaced with "to be announced" in
the hero banner.

## The yearly cycle

1. **Archive the finished edition** under `/<year>/`, following "Archiving a past edition"
   in `README.md`, and tag the source as `vlsi-soc-<year>`.
2. **Reset the data for the next edition:** `conference.yml` first, then `_config.yml`
   (`title`), `deadlines.yml`, `news.yml`, committees, `contacts.yml`, and
   `previous_conferences.yml` (add the new year with `highlight: true` and give the archived
   year `url: "/<year>/"`).
3. **Keep the edition pages hidden** until they have new content. The pages
   `submission`, `specialsession`, `phd`, `program`, `registration`, `travel` and
   `sponsorship` carry `published: false` in their front matter, and the menu hides them
   while `show_full_nav: false` is set in `conference.yml`.
4. **Go live:** once those pages are updated, remove `published: false` from each and set
   `show_full_nav: true`.

## Common tasks

### Text, dates, news, people

- **News item:** add an entry at the top of `news.yml` with `date`, `title`, `content`.
- **Deadline:** edit the `date` string in `deadlines.yml`. It is plain text, shown as written.
- **Committee member:** add `name` and `affiliation` under the right role or track.
- **Long page text** (fees, travel, submission guidelines, sponsorship): edit the page's
  `.md` file directly; these pages hold their text inline.

### Images, logos and PDFs

- **Speaker photo:** put it in `img/` and set `photo:` in `keynotes.yml` to the file name only.
- **Sponsor logo:** put it in `img/logos/` and add `name`, `url`, `logo` to `sponsors.yml`.
- **Slider image:** put it in `img/carousel/` and add `src` and `alt` to `carousel.yml`.
  The order in the file is the order on screen.
- **Keynote banner:** edit a config in `scripts/banner*.json`, then run
  `python scripts/generate_speaker_banner.py --config scripts/banner1.json` (needs Pillow).
  It writes the PNG into `img/carousel/`.
- **Public download:** put it in `docs/` and link it as `/docs/<file name>`.

### The technical program

`program.md` holds the schedule as hand-written HTML: one `tp-day` heading and one table
per day, one row per time slot. The row's class sets its colour: `rr` regular session,
`rs` special session, `rk` keynote, `rik` industrial keynote, `rp` panel, `rb` break,
`rsoc` social event. The legend at the top of the file lists them all.

Each paper is one list item. The search box on the page reads these items directly, so keep
their structure intact:

```html
<li data-id="141" data-poster="0"><b>141</b> Paper title
  <span class="tp-auth">Author One and Author Two</span><span class="tp-spk">Speaker: Author Two · University</span><span class="tp-fmt">16 min talk + 4 min Q&amp;A</span></li>
```

- **Remove a paper:** delete its `<li>`, then fix the paper count in the session description.
- **Move a paper:** move the `<li>` and update both sessions' counts.
- **Change a speaker:** edit the `tp-spk` span only.
- **Poster:** add `class="tp-po"` and set `data-poster="1"`.
- **Session chair:** keep `data-chair` equal to the visible name; the search uses it.
- Write `&` as `&amp;` inside the HTML.

After a program change, preview locally, search for the paper ID and check the session,
time and room.

## Publishing

1. Check the change at http://localhost:4000.
2. Commit with a message that says what changed, e.g. `Remove paper 147`.
3. `git push origin main`.
4. Watch the *Deploy Jekyll to Pages* run in the repo's **Actions** tab (or `gh run watch`).
5. Hard-refresh vlsi-soc.com (Ctrl+Shift+R) and check the change.

If a run fails, the site keeps serving the last good version: read the error in the
*Build with Jekyll* step, fix it and push again. To undo a change, `git revert <commit>`
and push.

## Gotchas

- **Everything in the repo is public.** The repo is public, and Jekyll publishes every
  file and folder not listed under `exclude:` in `_config.yml`. Keep `templates/` (and any
  other internal paperwork) in that list, and never commit personal data such as author
  lists with emails or signed agreements.
- Never delete `CNAME` (it must contain `vlsi-soc.com`) or `.github/workflows/jekyll.yml`.
- Do not edit files under `<year>/`; they are a frozen snapshot. Change the source at the
  `vlsi-soc-<year>` tag and re-archive if a past edition really needs a fix.
- YAML errors break the whole build: indent with spaces, never tabs, and quote values that
  contain `:` or `"`.
- File names are case-sensitive on the server. Use lowercase names without spaces for new
  images and PDFs.
- If a paper disappears from the program search, its `<li>` lost its `data-id`, its `<b>`
  number or its `tp-spk` span.
- Keep one logical change per commit, so a single `git revert` undoes it.
