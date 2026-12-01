# Hidden Tide

**The Hitchhiker's Guide to the Ocean's Hidden Data** - a playful, ocean-native guide to AI-native discovery from free ocean data that already exists. Live at [hiddentide.com](https://hiddentide.com).

## What this repo is
A single static site. No framework, no build step, no dependencies. Just open `index.html`.

- `index.html` - the main guide (the Big Idea, the 42 ideas, the Four, Category Zero, the data estate).
- `method.html` - the methods reference ("the manual in the glovebox").
- `roster.html` - the expedition roster (who is diving on what).
- `roster.json` - **the crew list. This is the file the roster reads.** Edit it to add a crew member; the page updates automatically.
- `netlify.toml` - Netlify config (publish = `.`, no build).
- `robots.txt` + `sitemap.xml` - crawler and AI-answer-engine discovery (all bots welcomed).
- `llms.txt` - a structured brief for LLMs / AI answer engines, with the honesty framing up top so the project is represented accurately (candidates, not results).
- `favicon.svg` - tab icon.
- `logbook/` - the Dispatches, as static pages: entries 01-08 (`we-pulled-the-bytes`, `the-keepers-thermometer`, `meteotsunamis-and-beach-deaths`, `sperm-whales-and-whalers`, `one-third-for-the-birds`, `calendar-or-clock`, `where-the-seamounts-are`, `victorian-cable-breaks`). Their images are in `logbook/img/` (one folder per post from entry 03 on). Downloadable tables live in `logbook/data/<slug>/` (entry 08: the cable-interruption rows and events, CC BY 4.0, with a README). The `/logbook/` index itself is proxied from the content engine (see `netlify.toml`); files in this folder win over the proxy. That index does not list the static Dispatches, so the home page's `#logbook` section links them: add a card there for every new entry. Since 1 December 2026 every entry opens with a "Key points" box of bullets (what this is about, what we found, why it matters, how sure we are), in plain language and leading with a measured result.
- `talk/` - the "Unlock with AI" talk. `talk/` is the landing (watch / click-through-slides + downloadable resources); `talk/slides/` is the self-contained deck, instrumented with per-slide GA events (`slide_view` / `slide_dwell`). The deck carries **no** base gtag of its own (Netlify injection provides it) to avoid double-counting.

Each page's `<head>` also carries: meta description, canonical URL, Open Graph + Twitter cards, `theme-color`, and (on the home page) a `WebSite` JSON-LD structured-data block for clean entity attribution by search and AI engines.

### After go-live (manual, one-time)
Verify the site in Google Search Console and Bing Webmaster Tools and submit `sitemap.xml`. (Optional: add a 1200x630 `og:image` for richer social/link previews - not included, needs a real image asset.)

## Deploy
Hosted on Netlify, auto-deploys on every push to `main`. Domain (hiddentide.com) is on Infomaniak DNS pointed at Netlify. No build command; publish directory is the repo root.

## Analytics (heads-up: not in this repo)
Site-wide analytics is **Google Analytics 4** (property `hiddentide`, Measurement ID `G-M7205EX2SL`). The gtag.js tag is **not** in these HTML files. It is injected into every served page's `<head>` via **Netlify Snippet Injection** (Site configuration -> Build & deploy -> Post processing -> Snippet Injection), so it covers the root and every current and future subpage automatically with no per-file edits. Because it lives in Netlify config rather than git, it will not be visible in the codebase and will not follow a host migration - re-add it if the site ever moves. Do **not** also paste the base gtag into a page (double-tagging inflates page views); the `/talk` deck therefore carries only its custom per-slide events, not a second base tag. Enhanced Measurement is on (page views, scroll, outbound clicks, downloads, YouTube video engagement).

## Join the crew (claim a dive)
Pick any idea (the 42) or a Category Zero engine, then add yourself to `roster.json` via a pull request (or open a "claim a dive" issue and a maintainer adds you). One object:

```json
{
  "title": "The Barnacled Cartographer",
  "handle": "@yourhandle",
  "github": "https://github.com/yourhandle",
  "diving": "#11 The Shrimp Are Doing Your Oceanography",
  "link": "index.html#idea-11",
  "since": "2026-07-10",
  "status": "scout",
  "statusText": "scouting",
  "blurb": "one honest line on what you are up to"
}
```

`status` is one of `scout` / `build` / `found` (amber / teal / pink chips). `title` is your Guide-given expedition name. The first four entries are the AI Dreamers that charted the map, kept honestly labelled `(AI)`.

## The one rule
If you find something, it only counts once it **replicates on data you did not use to find it**. See `method.html`.
