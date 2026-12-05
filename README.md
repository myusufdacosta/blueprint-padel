# Blueprint Padel

A full client website for a padel coaching business in Cape Town: positioning, copy, photography curation, SEO and deployment.

**Live site:** [blueprintpadel.co.za](https://www.blueprintpadel.co.za)

## What it is

A multi-page static site that sells three coaching programmes and books everything through WhatsApp, which is how the client's players actually prefer to book.

| Page | Purpose |
|---|---|
| `index.html` | Home: programmes overview, method teaser, coach, Google reviews |
| `academy.html` | Monthly group Academy: curriculum, schedule, peak and off-peak pricing |
| `private.html` | One-on-one coaching and lesson packs |
| `junior.html` | Three-phase junior performance pathway |
| `method.html` | The four-layer coaching method in depth |
| `pricing.html` | All programmes compared, payment options, FAQ (the printed QR code points here) |
| `visit.html` | Both venues, directions, court availability |
| `coaches.html` | Built but not yet linked, ready for when the coaching team grows |
| `404.html` | Branded not-found page |

## What went into it

- **Search visibility:** every page has its own title and description aimed at a local search ("padel lessons Cape Town", "junior padel coaching"), schema.org JSON-LD (Service, Offer catalogue, Person, Place), a sitemap, robots.txt and Open Graph images for link previews on WhatsApp and social
- **AI search:** an `llms.txt` summary of programmes, prices and venues so AI assistants describe the business accurately
- **Conversion:** WhatsApp-first booking with prefilled enquiry messages, a floating WhatsApp button, a free placement assessment as the low-risk first step, and real Google reviews
- **Print to web:** a high-error-correction QR code (SVG for print, PNG for digital) on flyers at the venues, linking straight to pricing
- **Performance:** plain HTML and one shared stylesheet, no framework or build step; images are compressed JPEGs with lazy loading below the fold
- **Installable:** favicons, Apple touch icon and a web manifest

## How it evolved

The first version was two single-file landing pages with base64-embedded images, exploring two positionings: a performance-led Academy site and a warmer personal-coach site. It grew into this multi-page build, led by the structured Academy positioning, as the client added private and junior programmes. The single-page versions are kept in `_archive/single-page/`.

## Tech stack

- Static HTML and CSS, no build step
- Deployed on Vercel (upload the repo root as the project)

## Status

Live and in active use by the client. Maintained as venues, programmes and pricing change. Deployment and editing notes for the client are in `README.txt`.

---

Built by [Yusuf Da Costa](https://github.com/myusufdacosta). Open to freelance and contract work.

## Screenshots

These show the earlier single-page version.

### Hero section
![Blueprint Padel hero](Screenshots/blueprint-hero.png)

### Pricing
![Blueprint Padel pricing](Screenshots/blueprint-pricing.png)
