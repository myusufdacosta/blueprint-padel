BLUEPRINT PADEL — SITE v3
=========================

7 pages. Shared stylesheet, shared image folder.


DEPLOYING TO VERCEL
-------------------
IMPORTANT: open this folder, select everything INSIDE it (Ctrl+A), and drag
those items onto Vercel. Do NOT drag the folder itself — that adds a nesting
layer and every image and stylesheet 404s.

File paths in the Vercel upload preview should read:
    assets/img/2e27e240.jpg          <- correct
NOT:
    blueprint-site/assets/img/...    <- wrong, start over


PAGES
-----
index.html     Home        Intro, programs overview, method teaser, coach, reviews
academy.html   Academy     Full academy detail, R2 500 / R2 800
private.html   Private     Full private coaching detail, R750/hr
junior.html    Junior      Full junior programme detail, from R350/hr
method.html    Method      The four-layer progression in depth
pricing.html   Pricing     All three programs compared, payment, FAQ  <-- QR TARGET
visit.html     Visit       Venues, directions, court availability, socials

coaches.html   NOT LIVE — built and ready, but hidden (see below)

404.html       Branded "page not found" — Vercel serves this automatically
sitemap.xml    Lists all 7 live pages for search engines
robots.txt     Allows crawling, points at the sitemap
favicon.ico    Browser tab icon (BP monogram)
site.webmanifest  App icon + name if someone adds the site to their phone


SEO / STRUCTURED DATA
---------------------
Every indexed page carries JSON-LD schema.org markup describing the
business, both venues, and the programs with real prices. Test it at:
  https://search.google.com/test/rich-results

Deliberately NOT included, with reasons:

  Review / star-rating markup.  Google has not shown review stars for a
  business marking up reviews of itself since Sept 2019 ("self-serving
  reviews"), and that explicitly includes third-party widgets. Your star
  rating in search comes from the Google Business Profile, not the website.

  FAQ markup.  Google removed FAQ rich results entirely on 7 May 2026.

  Venue GPS coordinates.  We don't have verified lat/long for either Aura
  venue. Wrong coordinates are worse than none.

  Opening hours.  Weekday coaching hours are confirmed (Mon-Fri 9am-3pm)
  but weekend times are still TBC. Add once Hasan confirms.


BIGGEST REMAINING SEO WIN (not a website task)
----------------------------------------------
The Google Business Profile. That is where the 5.0 / 27 reviews and the
map pin come from. If it still shows the old Arturf address in Paarden
Eiland, fixing it is worth more than anything left on the site.

Also worth doing: submit sitemap.xml in Google Search Console
(search.google.com/search-console) so pages get found faster.


COACHES PAGE — CURRENTLY OFF
----------------------------
coaches.html is fully built with Coach Hasan already on it, plus a
commented-out template block for adding a second coach.

It is deliberately hidden three ways:
  - the nav link is commented out on all 7 pages
  - the page carries a noindex tag so Google won't list it
  - it is not in sitemap.xml

TO SWITCH IT ON:
  1. In all 7 pages, find "COACHES TAB" in the nav and delete the
     comment wrapper around the link.
  2. In coaches.html, delete the noindex meta tag near the top.
  3. Add coaches.html to sitemap.xml.

TO ADD A SECOND COACH:
  In coaches.html, find "SECOND COACH" and uncomment that block,
  then replace the photo, role, name, bio and two list items.


QR CODE
-------
Points to: https://www.blueprintpadel.co.za/pricing.html
STILL VALID — the pricing page kept its filename, so anything already
printed continues to work.

qr-pricing.svg        vector — use for professional printing
qr-pricing-card.png   printable card with heading and URL
qr-pricing.png        plain, for digital use


TWO THINGS TO PASTE IN LATER
----------------------------
1. CLOUDFLARE ANALYTICS
   Every page has this near the bottom of <head>:
       <!-- ANALYTICS: paste the Cloudflare Web Analytics snippet below -->
   Sign up free at cloudflare.com, add the site, copy the snippet, and
   replace the commented line in all 7 files.

2. REVIEWS  (live widget - done)
   index.html uses a Featurable widget that pulls the rating, the review
   count and new reviews straight from the Google Business Profile. Nothing
   needs editing as reviews come in.

   Managed at featurable.com (free plan, 1 widget). The widget script loads
   at the end of index.html; the container div sits in the reviews section.

   ONE THING THAT IS STILL MANUAL: the hero near the top of index.html says
   "5.0 rated on Google". That number is typed in. If the rating ever moves
   off 5.0, edit it there. The widget below it updates on its own.

   IF THE WIDGET EVER FAILS (plan lapses, CDN down), the old static review
   cards can be restored - their CSS (.rev-grid, .rev, .rn, .rc, .rscore)
   is deliberately still in assets/style.css for that reason.


PRICING (confirmed)
-------------------
  Academy off-peak   R2 500 / month   weekdays 9am-3pm
  Academy peak       R2 800 / month   weekends
  Private lesson     R750 / hour      single rate
  Ten lessons        R6 500           R650 each, saves R1 000
  Junior             from R200 / hour   (changed from R350, confirmed by Hasan)

Peak/off-peak applies to Academy blocks only.


UNRESOLVED CONTENT
------------------
One item still marked TBC, styled amber so it can't ship unnoticed:

  visit.html   which days Coach Hasan is at each venue


EDITING
-------
assets/style.css   all styling for all 7 pages
assets/img/        all photographs (currently shot at Arturf)

Change a colour or price once in the CSS and it applies everywhere.
Prices themselves are written into the HTML — search for "R2 500" etc.


OLD FILES — SAFE TO DELETE
--------------------------
These are superseded. Remove them so nobody redeploys stale content:
  blueprint-padel.html
  blueprint-padel-v2.html
  blueprintpadel-academy.html
  blueprintpadel-academy-v2.html
  the earlier blueprint-site folder and blueprint-site.zip
