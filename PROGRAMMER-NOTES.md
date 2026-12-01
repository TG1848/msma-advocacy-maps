# MSMA Advocacy Maps: notes for integrating into msma.org

**Live version:** https://tg1848.github.io/msma-advocacy-maps/
**Source code:** https://github.com/TG1848/msma-advocacy-maps (public repo; the website itself is the `site/` folder)
**Questions:** advocacy@msma.org

## What it is

A **static website**: plain HTML, CSS and JavaScript. There is **no server code, no database, no build step and no framework**. Every path is relative, so the `site/` folder works from any URL path, for example `https://www.msma.org/advocacy-maps/`.

| Page | What it does |
|---|---|
| `index.html` | Home page: find legislators by address or current location, 2026 results, how-to guides, contact section |
| `map.html` | Interactive SVG map with State House, Senate, Congress, Counties and MSMA Council Districts levels, plus PDF handouts generated in the browser |
| `roster.html` | Sortable, filterable table of all 197 legislators |
| `leadership.html` | Legislative leadership |
| `committees.html` | Committee assignments (fill in automatically once the session begins) |
| `msma.html` | MSMA officers, council, sections, AMA delegation, staff |

### Files

```
site/
  *.html                 pages (each has its own header and footer markup)
  assets/site.css        all shared styles; brand colors are CSS variables at the top (:root)
  assets/site.js         shared helpers: data loading, address lookup, member cards
  assets/legislators.js  the 2027 roster: name, party, (I)/(N), district, leadership, counties
  assets/council.js      MSMA leadership and council districts (from the Nov 2026 directory)
  assets/msma-logo.png
  assets/MSMA-Legislator-Contact-Directory-2027.xlsx   downloadable directory (rebuilt nightly)
  data/live.json         Capitol office, phone, email, committees and bills (rebuilt nightly)
  data/status.json       time of the last nightly check
  geo-*.json             district boundaries (about 21 MB raw, about 5 MB gzipped)
updater/update_live.py   nightly data updater (Python 3.10+, standard library plus openpyxl)
updater/test_update_live.py   offline test: python updater/test_update_live.py
.github/workflows/update-and-publish.yml   runs the updater nightly and publishes to GitHub Pages
```

## Three ways to put it on msma.org (easiest first)

### Option A: subdomain pointing at GitHub (recommended; no server work)
Keep hosting on GitHub Pages, where the nightly updates already run, and give it an MSMA address.
1. DNS for msma.org (Network Solutions): add a **CNAME** record, host `maps`, value `tg1848.github.io`.
2. On GitHub, go to repo **Settings → Pages → Custom domain**, enter `maps.msma.org`, save, then check **Enforce HTTPS** once it becomes available.
3. Link to `https://maps.msma.org/` from the main site's navigation.

### Option B: embed in an existing msma.org page (iframe)
Works in WordPress, Wild Apricot and similar systems through a custom HTML block:
```html
<iframe src="https://tg1848.github.io/msma-advocacy-maps/map.html"
        title="MSMA Advocacy Maps: interactive House, Senate and MSMA Council map"
        style="width:100%;height:1400px;border:0" loading="lazy"
        allow="geolocation"></iframe>
```
- `allow="geolocation"` lets the "Use my current location" button work inside the frame.
- Deep links work: `map.html#house-134`, `map.html#senate-19`, `map.html#county-29019`, `map.html#council-5`, `index.html#find`.
- If you switch to Option A, change the `src` to `https://maps.msma.org/map.html`.

### Option C: self-host the files on msma.org
Copy the contents of `site/` to a folder on the web server, for example `/advocacy-maps/`. Requirements:
- It must be **served over http(s)**. The map loads its JSON with `fetch()`, which fails when files are opened directly from disk.
- Serve `.json` as `application/json`, and **turn on gzip or brotli for `.json`** (21 MB raw becomes about 5 MB).
- **Content-Security-Policy**, if the site sets one: the pages use inline `<script>` and `style` attributes, and the address lookup loads a JSONP script from `https://geocoding.geo.census.gov`. Allow `script-src 'self' 'unsafe-inline' https://geocoding.geo.census.gov`. Pages also link out to house.mo.gov, senate.mo.gov and open.pluralpolicy.com bill pages.
- **Keeping data fresh when self-hosting:** the nightly job updates `site/data/live.json` and the Excel directory. Pick one:
  1. Leave the GitHub workflow running, and have the server pull `site/data/live.json` and `site/assets/MSMA-Legislator-Contact-Directory-2027.xlsx` from the repo nightly (for example, a cron job running `git pull` or `curl` against raw.githubusercontent.com); or
  2. Run the updater on the server with cron: `pip install openpyxl`, then `python updater/update_live.py` daily. Optional environment variables: `OPENSTATES_API_KEY` (Senate details) and `SESSION_YEAR` (default 2027). It writes into `site/data/` and `site/assets/`. Keep requests to once a day; the Missouri House asks automated users not to poll its XML exports heavily.

## External services (all free, no keys except the optional one)
- **U.S. Census Geocoder**, for address to latitude/longitude. Called from the browser by JSONP (the service doesn't support CORS). District matching then happens in the browser against `geo-*.json`.
- **Missouri House XML exports** (documents.house.mo.gov), read by the nightly updater.
- **Open States API** (open.pluralpolicy.com), for Senate offices, committees and bills. Optional; needs a free key stored as the GitHub secret `OPENSTATES_API_KEY`.

## Editing content
- **Legislators:** `site/assets/legislators.js` (one JSON object, keyed by district).
- **MSMA leadership and council:** `site/assets/council.js`.
- **Branding:** CSS variables at the top of `site/assets/site.css`. The header and footer markup is repeated in each HTML page.
- **Privacy:** the site intentionally shows names, roles, specialties, cities and terms only. Do not add the directory's home addresses or personal phone numbers or emails.

## Browser support
Current Chrome, Edge, Firefox and Safari, on desktop and mobile. There are no external JavaScript libraries.
