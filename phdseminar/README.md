# PhD Research Seminar

Static seminar page for https://sergeichuprov.github.io/phdseminar/.
GitHub Pages serves `index.html` directly. No build, package installation, or JavaScript is required.

## Prototype content

All session dates, times, and topics are examples. Speakers and locations are unconfirmed.
The university, department, and contact details come from the existing homepage.

## Update the page

1. Edit the featured session in `index.html`: date, year, title, speaker, description, time, location, and the abstract link.
2. Under `#schedule`, edit or copy a `<details class="seminar">` block for each session. Give it a unique `id`. For a featured talk, put a unique ID on its inner `.session-details` element and link to that ID (for example, `#abstract-jan-22`) so the abstract opens when followed.
3. Update each `<time datetime="…">` value as well as its visible text. Use the correct U.S. Central offset: `-06:00` for CST or `-05:00` for CDT.
4. Change the term label when needed. Abstracts are optional: replace the abstract paragraph with “Abstract to be announced” when details are pending.
5. Once the schedule is real, remove the prototype notice and example labels, and remove `<meta name="robots" content="noindex">` to allow indexing.

The about text is proposed copy for review; adjust it to match the seminar's final arrangements.
The layout and colors are in `styles.css`. All styles are scoped to this folder.

## Local preview

From the repository root:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/phdseminar/. Check both desktop and mobile widths.
Each schedule row opens with a mouse click or with Enter/Space when focused.
