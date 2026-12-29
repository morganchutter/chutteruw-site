# chutteruw.com marketing site — Project Guide

Auto-loaded when working in this folder. Keep it current.

## What this is

The public marketing site for **Chutter Underwriting Services**, a Canadian MGA.
Rebuilt from scratch in 2026 to replace the old Wix site. Plain static
HTML + CSS, no build step, no framework. Audience is licensed Canadian retail
brokers, not consumers.

Design follows the chutter.ai / Mako dark theme: navy `#0a1f3a` background,
green `#2EA47B` brand, white top bar with the colour logo, shark watermark at
10% opacity behind the body.

## Where it lives

- **Own git repo**, separate from the workbench it sits inside:
  `morganchutter/chutteruw-site`, branch `main`. The repo is **PUBLIC** on
  purpose (see Netlify gotcha below).
- **Netlify** auto-deploys every push to `main`. Site name `chutteruw.netlify.app`.
- Live at **https://www.chutteruw.com** (apex 301s to www).
- Deploy takes roughly 30 seconds. There is no build command; `publish = "."`.

### Local preview

`.claude/launch.json` in the parent folder has a `chutter-site` entry that runs
`node chutter-site/serve.cjs` on port 5174. Use `preview_start {name: "chutter-site"}`.
`serve.cjs` is a hand-rolled static server: it strips query strings and serves
`404.html` with a 404 status, matching Netlify.

## DNS and email — do not break this

DNS is still hosted **at Wix** (nameservers `ns14/ns15.wixdns.net`) even though
the site moved off Wix. Only two records point at Netlify:

- `A @` -> `75.2.60.5`
- `CNAME www` -> `chutteruw.netlify.app`

**Email is Microsoft 365 behind Proofpoint** (`MX mx1/mx2-us1.ppe-hosted.com`).
Never touch the MX records or the SPF / DKIM / DMARC TXT records. Changing them
takes company email down. Adding an unrelated new TXT record (for example a
Google Search Console verification token) is safe and does not disturb SPF.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Home. Hero + online-quoting grid, About, Mako band, Products, Why Chutter, Team, Claims, Contact, Careers |
| `mako.html` | Mako landing page ("AI Powered Quote Engine", quotemako.com) |
| `products.html` | Products hub: the home page's Products cards word for word (`#lines`), online quoting (`#programs`), line guides (`#guides`). USLI listed last |
| `login.html` | Broker Login: sign-in links for Mako, the buydown portal, Rented Condo, Office Package and USLI (last) |
| `life-sciences-insurance.html` | Life sciences liability line page (copy from the approved 2026-10 specialty blast) |
| `technology-eo-cyber-insurance.html` | Technology E&O + Cyber line page (facts from the application form only) |
| `architects-engineers-insurance.html` | A&E professional liability line page (facts from the application form only) |
| `design-build-insurance.html` | Design-Build professional liability line page (facts from the application form only) |
| `applications.html` | Broker application PDFs: casualty, property, E&O, EIL (`#eil`), plus renewals |
| `hot-roofing-insurance.html` | SEO landing page for hot roofing CGL |
| `water-damage-deductible.html` | Water damage deductible buydown |
| `excess-loss-brochure.html` | Excess loss deductible brochure |
| `rented-condo.html` | Rented residential condo program |
| `office-package.html` | Professional office package |
| `usli-web-quoting.html` | USLI online quoting portal |
| `404.html` | Branded not-found page, `noindex` |

Section anchors on the home page: `#about #mako #products #why #team #claims
#contact #careers #online-quoting`. Redirects and cross-page links depend on
these, so do not rename them casually.

## Contact form

`netlify/functions/submit-form.js` (nodemailer over `smtp.office365.com:587`).
Posts from the contact form go to `/.netlify/functions/submit-form`, which
routes by the Department field:

| Department | Inbox |
|---|---|
| Commercial Casualty / Excess & Umbrella | liability@chutteruw.com |
| Commercial Property | commercialproperty@chutteruw.com |
| Professional Indemnity | specialty@chutteruw.com |
| Claims | claims@chutteruw.com |
| Accounting | accounting@chutteruw.com |
| Mako | liability@chutteruw.com |
| General Inquiry | liability@chutteruw.com |

Credentials live **only** in Netlify environment variables, never in the repo:
`M365_USER` and `M365_PASSWORD` (an M365 **app password**, not the account
password). **Environment variable changes need a redeploy to take effect** —
an empty commit is enough. A missing redeploy shows up as
"Missing credentials for LOGIN" in the function log.

## Caching — read this before debugging "the change didn't happen"

`netlify.toml` originally cached CSS and images for a year with `immutable`.
Filenames here are **not** content-hashed and files get replaced in place, so
`immutable` pinned stale copies in browsers and made pushed changes invisible.
This wasted a lot of time across one session before being spotted.

Two fixes are in place, keep both:

1. CSS, HTML and PDFs are served `public, max-age=0, must-revalidate`. Netlify's
   ETags make an unchanged file a cheap 304. PNGs get one day, without `immutable`.
2. Every page links the stylesheet as **`styles.css?v=4`** (v=3 2026-09-25, v=4 2026-12-02). `immutable` cannot be
   revoked from browsers that already cached it, so the query string is the only
   way to reach visitors who loaded the site earlier. **If CSS ever appears stale
   again, bump that number across all pages in one pass.**

When a styling change looks wrong in the browser, check what the live CSS
actually contains (`curl -s https://www.chutteruw.com/styles.css | grep ...`)
before editing anything. The file on the server has usually been correct.

## Conventions

- Grid children need `min-width: 0` or `minmax(0, 1fr)`, otherwise long content
  forces columns wider than the viewport and the page scrolls sideways on mobile.
  There is a shared rule covering the known grids near the responsive section.
- Theme tokens live in `:root` in `styles.css`. Use them, do not hardcode colours.
- Check mobile at 375px after layout changes. The site must not scroll horizontally.
- Netlify's Pretty URLs post-processing rewrites internal links in the served
  HTML (`href="foo.html#x"` becomes `href='/foo#x'`, single quotes). When
  verifying a deploy with curl, grep for the link text or the path stem, not
  the exact markup in the repo.
- The old Wix-hosted `/_files/ugd/*.pdf` links were all removed 2026-09-22 (the
  redirect sent them to the applications page). The condo pages now carry the
  information inline; do not link PDFs that are not in this repo.
- Screenshots of the preview pane fail often. Verifying through JS or DOM checks
  (`getBoundingClientRect`, `getComputedStyle`, `fetch` status) is faster and
  more reliable than fighting the screenshot tool.

## SEO state

Done and live:

- **301 redirects** in `netlify.toml` for every old Wix URL Google still has
  indexed (`/property`, `/cgl`, `/careers`, `/prods`, `/claims`, `/web-quote`,
  `/about-us`, `/contact-us`, `/e-o`, `/excess-loss-eligibility` and the rest),
  the pre-Wix `.aspx` pages, the old Wix-hosted `/_files/*` PDFs, and
  extensionless duplicates pointing at their `.html` page. Old URLs were
  recovered from the Wayback Machine CDX API.
- Structured data: `InsuranceAgency` + `OfferCatalog` on the home page,
  `SoftwareApplication` + `FAQPage` on Mako, `Service` + `FAQPage` on hot
  roofing, `Service` on the product pages, `BreadcrumbList` on every subpage.
  `areaServed` lists every province except Quebec, matching the site copy.
- Canonical, Open Graph, Twitter and geo meta on every page. Meta descriptions
  are all under 160 characters. `sitemap.xml`, `robots.txt`, `lang="en-CA"`,
  logo `width`/`height` to prevent layout shift, internal links to `/` rather
  than a duplicate `/index.html`.

Done 2026-09-22 (driven through Morgan's Chrome, Google account
morgan.chutter@gmail.com):

- **Google Search Console**: domain property `sc-domain:chutteruw.com`,
  verified via a TXT record at Wix
  (`google-site-verification=o5qSpRCfq5t1sy_hsKSlksgY8M5Tk93-zFywOlcAKOI`, root,
  TTL 1h). **Do not delete that TXT record** or the property loses
  verification. `https://www.chutteruw.com/sitemap.xml` submitted (9 pages
  discovered). The property also still lists the 2016 Wix-era
  `http://www.chutteruw.com/sitemap.xml` submission; harmless, left in place.
  Check Indexing > Pages there for URLs still 404ing.
- **Google Business Profile**: already correct and verified at
  321 Water Street, 420, Vancouver, BC V6B 1B8. Nothing was changed. Any
  "North Vancouver" listing seen elsewhere is a third-party directory, not
  Google's.
- Search Console URL inspection: the direct `.../inspect?resource_id=...&id=...`
  URL 404s. Use the "Inspect any URL" box at the top of the property, then
  "Request indexing". Indexing of the home page was requested 2026-09-22.

**Google sitelinks** (2026-12-01, per Morgan, from a screenshot of the result for
the site: Applications & Forms, Login, Mako, Rented Condo Program, Professional
Office Package; he asked for Mako described as an AI Powered Quote Engine, Products
in place of Login, Mako first). Google picks sitelinks, their order and their text
itself; nothing sets them. What was changed to steer it:
- Mako: `mako.html` title "Mako | AI Powered Quote Engine for CGL | Chutter
  Underwriting", description / OG / Twitter / JSON-LD (`alternateName`) / hero tag
  to match (Mako's own page title is "Mako — AI Powered Quote Engine"). The
  out-of-appetite FAQ answer Google had used as the snippet ("Mako routes the
  submission to a Chutter underwriter...") is wrapped in `data-nosnippet`.
- Products: there was no Products page (only `/#products`), so Google had nothing
  to link. `products.html` now exists; nav + footer "Products" on every page,
  the product pages' breadcrumbs, and the `/products`, `/prods`, `/Products.aspx`
  redirects point at it. The home page keeps its own Products section and the
  hero "Our Products" button still scrolls to it.
- Mako first: the nav on every page starts with Mako and links `mako.html` (it
  used to scroll to the home band); sitemap lists it second.
- Login: that sitelink is the buydown portal, `waterdeductiblebuydown.chutteruw.com/p/login`
  (Express app on AWS, not this repo, no robots.txt). Our eight links to it now
  carry `rel="noopener nofollow"`. It can only be taken out of Google outright
  with Search Console > Removals (about six months) or a noindex on the portal
  itself; not done, Morgan's call.
- Re-crawl requested 2026-12-01 in Search Console (Morgan: "request the re-crawl"):
  home, mako.html and products.html each "added to a priority crawl queue"
  (products.html read "URL is not on Google" before the request).
- Search Console readings 2026-12-01, last 3 months: 1.32K clicks, 7.84K
  impressions, average position 6.2; 37 pages indexed. Top queries: chutter 369
  clicks, chutter underwriting 256, **chutter broker login 107**, chutter
  insurance 89, mako insurance 14. Top pages: home 924 clicks, **the buydown
  portal login 153** (second), mako.html 133, applications.html 64,
  water-damage-deductible.html 48. So the Login sitelink is in real use; told
  Morgan before any removal. The 11 "Not found (404)" rows are the old Wix URLs
  (/contact-us, /e-o, /property, /cgl, /careers, /about-us, /prods ...); all now
  301 (checked by curl), Validate Fix not clicked.
- Seen, not changed: Netlify Pretty URLs serves every internal link without
  `.html` (`/mako`, `/products`), and the forced redirects then 301 each one back
  to the `.html` address, so every internal link goes through a redirect.

**SEO batch 2026-12-02** (Morgan: "do them all - don't push usli though", after the
five suggestions of 12-01):
- `login.html` Broker Login page (Search Console: "chutter broker login" is the #3
  query). Mako -> quotemako.com/login, buydown -> the portal `/p/login` (nofollow),
  Rented Condo + Office Package -> chutterprograms.com, plus the three sign-up links.
  "Login" is the last nav item on every page and "Broker Login" is in the footers.
- **USLI stays on the site, listed last** (Morgan 2026-12-02: "i still want USLI on
  the site, just not the first thing you see on google"). "Don't push usli" had
  first been read as take it off the new pages; corrected the same day: the USLI
  Web Quoting card is back on products.html `#programs` and added to login.html
  `#portals` (-> chutteruw.usli.ca), last in each, as it is last in the home
  quick-boxes, the home footer Tools list and the sitemap. Keep it out of the nav,
  page titles, meta descriptions and structured data of other pages, and never
  list it ahead of Mako or the Chutter programs. Do not noindex it.
- Pretty URLs OFF in `netlify.toml` (`[build.processing.html] pretty_urls = false`):
  internal links are now served as written (`mako.html`), with no 301 hop. The
  forced extensionless redirects stay for old links. Ignore the older note above
  about Netlify rewriting `href="foo.html"` to `/foo`; that no longer happens.
- Line pages: `life-sciences-insurance.html` uses the approved life sciences blast
  copy (chutter-ai `scripts/assets/specialty-life-sciences-2026-10.html`: up to $5M,
  all trial phases, the who-we-write / cover / extensions lists, Cicily as the
  underwriter contact) minus its "we'll tell you quickly" line. No approved copy
  exists for technology, so `technology-eo-cyber-insurance.html` states only what
  the application itself says (three coverages, the revenue categories it lists,
  its sections); no limits, no appetite claims. Both link their application PDFs
  and go to specialty@. Linked from products.html `#guides`, the E&O card's
  detail on home + products, and the E&O section of applications.html.
- EIL card ("Environmental Impairment Liability") added to the Products cards on
  BOTH index.html and products.html (keep the two sets identical): CPL on a
  practice policy basis, SPL with tank and piping supplements, to liability@.
- Nav has eight links now: `styles.css` hides the row for the hamburger menu up to
  1000px (was 768px) and tightens it from 1001 to 1200px.
- Search Console: "Validate fix" started on the Not found (404) rows.
- Crawl requested 2026-12-02 (Morgan: "request the crawl for the new pages"):
  login.html, life-sciences-insurance.html and technology-eo-cyber-insurance.html
  each read "URL is not on Google" and were "added to a priority crawl queue".

**Search Console audit 2026-12-02** (Morgan: "anything else you can do to improve
search results?"; read only, nothing changed). Last 3 months: non-brand searches
gave 23 clicks on about 1,100 impressions (226 of the 241 reported queries);
everything else is people searching Chutter. Non-brand demand: life sciences
(44 queries, 423 impressions, 0 clicks, positions 13 to 30) and technology E&O
application (26 queries, 242 impressions, 4 clicks, positions 13 to 18). Google
was showing the application PDFs for these (Life Sciences PDF 668 impressions at
14.7, Technology PDF 647 at 10.3; A&E PDF 100 at 11.1; Design-Build PDF 90 at
8.2), which is what the two line pages are for. By country: Canada 3,631
impressions, United States 2,126 (some life sciences searches are American).
Page impressions on hot roofing / rented condo are mostly sitelinks under brand
searches, not their own rankings. Links report: 98 external links, 94 to the home
page (canadianunderwriter.ca 13, insurancebusinessmag.com 13, truenorthce.ca 7,
capstoneins.ca 6, linkedin.com 6). On-page audit clean: every page has one H1, a
title, a description under 160, alt text. PDF title metadata: the Mortgage Broker
E&O PDF is titled "CPPX -CMPL APPLICATION.docx" and Vacant Dwelling has no title
(both showed as-is in Google). Suggested to Morgan: fix those two PDF titles,
facts-only line pages for A&E and Design-Build, a FAQ on the life sciences page,
more inbound links.

**Done 2026-12-02** (Morgan: "do 1 and 2. for 3 didnt we do a lifesciences ad email
blast with this info"):
- PDF titles: neither file has a builder (the Mortgage Brokers form is D&E's
  "CPPX - CMPL" application exported from Google Docs; Vacant Dwelling is a Word
  export, author "Lino"), so the metadata was set in place with pypdf: titles
  "Mortgage Brokers E&O Application" and "Vacant Dwelling Application", author
  Chutter Underwriting Services, stale XMP block dropped. Pages, form fields (152
  and 80) and page text checked identical. Neither has an S: drive copy.
- `architects-engineers-insurance.html` and `design-build-insurance.html`, built
  like the technology page from what each application form says: the 19
  disciplines the A&E form lists, the six contract types and four contractor types
  the Design-Build form lists, each form's sections and page count (8 and 13), and
  the A&E form's own rule that design-build needs the separate application. No
  limits, no project-sector lists (those read as appetite), no appetite claims.
  Both go to specialty@. Linked from products.html `#guides`, the E&O card note on
  home + products, applications.html, the sitemap and forced redirects. Generator:
  scratchpad `build_line_pages2.py` (one-off; edit the pages directly from now on).
- Life sciences FAQ (`#faq`, six questions + `FAQPage` structured data): every
  answer restates the approved 2026-10 blast (cover, who we write, clinical trials
  at every phase, up to $5M with higher on request, extensions, how to submit).
  No Cicily review needed because nothing new is claimed; anything beyond the
  blast does need her.
- The line pages' CTA band no longer repeats `id="submit"`.
- Crawl requested the same day for both new pages (each "URL is not on Google",
  then "added to a priority crawl queue"). Commit 843664d, verified live.
- Still open from the audit: more inbound links (Morgan's side).

**Google reviews reading 2026-12-03** (Morgan: "how does spgcanada.ca not have a google
star rating?"; read only, nothing changed). Stars beside a business in Google come
from its Business Profile reviews, not from the website. Chutter's profile shows 3.9
from 8 reviews: two written complaints from policyholders (a rental-property top-up
policy 4 years ago, a cancellation charge a year ago) and six ratings with no text.
SPG Canada's two profiles (700 W Georgia, Langley) each read "No reviews": they are
new listings from the August 2025 rebrand, and the old Cansure listing still shows
3.3 from 18. Reviews cannot be switched off. Also seen: Google's AI Overview for
"Chutter Underwriting Services" gives the address as #401 - 850 Harbourside Drive,
North Vancouver; that address is nowhere on this site (grep clean), source not traced.
Morgan the same day: he would prefer no reviews and no option to review (Chutter deals
only with licensed brokers, not the public). Google has no such setting (its help
forum answers say reviews cannot be disabled on a profile); SPG's listings can be
reviewed, they are just empty. Removing the profile only gives up management: the
listing and its reviews can stay. Told Morgan the options: report the two written
reviews (low odds, both are from policyholders), reply to them, ask brokers for
reviews. Nothing done on the profile.
Old address traced 2026-12-03 (Morgan: "can you fix the address?"). This site is
clean (HTML + all 34 PDFs scanned for Harbourside / North Vancouver / V7P) and the
Google Business Profile, Canadian Underwriter InsMarketer page and Insurance
Business "companies" page all show 321 Water Street. The old #401 - 850 Harbourside
Drive, North Vancouver address is on: Insurance Business profile
insurancebusinessmag.com/ca/best-insurance/c/310358/ (a 2021 profile; the source
Google's AI summary cites), two old renewal forms on cdn-res.keymedia.com (CGL and
Excess / Umbrella Renewal Information), the IBC Brokers on MGAs 2023 feature,
Yellow Pages listing 104421339, MapQuest ("Chutter Insurance Holdings"), Cylex,
cdncompanies.com, canadacompanies.net, cybo.com. None can be edited from here
without emailing the publisher or claiming the listing in Chutter's name; draft
email to Insurance Business given to Morgan, waiting on his go-ahead and a contact.
Google blocked the built-in browser with a CAPTCHA after about ten searches; use
Bing there, or Morgan's Chrome for Google.

Other TXT records at the root that must stay (2026-09-25):
`anthropic-domain-verification-6xkwgs=E1Me7ZoLOZl4irtvFJEeUpf29` verifies
chutteruw.com for the Chutter Claude Team organization (status Verified,
2026-09-25, took about an hour to flip after the record went in) (claude.ai admin
settings > Organization and access > Domains; the verification page itself is
hosted at setup.workos.com and reached via the "Verify a domain" button).
Note the lowercase L in `OZl4`; reading it off a screenshot gets it wrong.

Wix DNS panel gotcha: the domains page renders in a same-origin iframe and
"Manage DNS records" is a button that navigates the iframe to
`/my-domains/dns`; the direct `manage.wix.com/account/domains/<domain>/dns`
style URLs 404. Save via the row's Save button; the record is live at
`ns14/ns15.wixdns.net` within seconds.

Careers "Get in Touch" button (home `#careers`) mails liability@chutteruw.com since
2026-12-29 (per Morgan; it was info@). The same day he had the other two info@
mentions changed too: the email in the home page's structured data and the contact
form's "Send failed" fallback text. The site no longer shows info@ anywhere; use
liability@ as the general address.

## Privacy policy — link removed 2026-09-22, handle carefully

Page footers used to link a Privacy Policy PDF that lived on Wix. The URL 404s
(the `/_files/*` redirect sends it to the applications page), so the link was
removed from every footer on 2026-09-22 per Morgan. The site currently has no
privacy page.

**Do not restore the original PDF.** It is not a privacy policy. It is an
internal data-security procedure that names the alarm company and after-hours
contact tree, the IT vendor and SOC provider, backup data-centre locations and
a 7-character password rule. It was publicly exposed on the Wix site; the 404 is
the safer state. A copy can be pulled from the Wayback Machine if ever needed
for internal reference.

If a public privacy page is wanted later, the PIPEDA policy written for Mako is
a reasonable starting point; it is legal text so it needs Morgan's review.

## Application PDFs

Broker forms live under `applications/` and are also kept on the S: drive at
`S:\KKMB\Subject Faxes\Applications\Apps\{CGL XS UMB,D&O,E&O,EIL,OM Renewals,Property,USLI,Zeus}`.

**EIL section** (2026-11-10, per Morgan): `applications.html#eil` lists Site
Pollution Liability (8 pages, includes the tank and piping supplements) and
Contractor's Pollution Liability, practice policy (5 pages), in
`applications/eil/`. Completed EIL applications go to **liability@chutteruw.com**
(Morgan: "EIL subs can go to liability@"). Builders: `build_spl_form.py`,
`build_cpl_form.py` and the shared `pollution_form_common.py` in Downloads.
The page's section anchors are `#casualty #property #eo #eil #submit`.

**Wrap-Up Liability** (2026-11-30, per Morgan): `applications/casualty/Chutter_WrapUpLiability_Application_Fillable.pdf`,
6 pages, card sits after Products Liability. S: drive copy is in the `Apps` root. Builder is
`_Form Builder Scripts/build_wrapup.py` (standalone, needs `chutter_logo.png` beside it).

Several are generated by ReportLab builders in `C:\Users\morgan\Downloads\`
(`chutter_form_lib.py`, `build_*.py`, `renewal_templates.py`), backed up to
`S:\...\Apps\_Form Builder Scripts\`. **When a form needs changing, change the
builder and regenerate**, then deploy the new PDF to both the site and the S:
drive. Editing only the deployed PDF means the next regeneration silently
reverts it.

## Netlify gotchas

- Netlify's free plan blocks deploys from **unrecognized git contributors** on
  private repos. That blocked deploys until the repo was made public
  (`gh repo edit --visibility public`) followed by an empty commit. Keep it public
  unless Morgan upgrades the plan.
- Drag-and-drop deploy snapshot URLs (hash-prefixed) are frozen forever. An old
  snapshot showing old copy is not the live site; check www.chutteruw.com.

## Copy rules

- Chutter is an MGA for brokers. Do not describe it as an insurer or write
  consumer-facing copy.
- No promises about response times or business-day turnaround.
- Appetite claims must be accurate. Hot roofing is a genuine specialty. Welders
  and millwrights are fine to name. Do not list referral classes as if they
  auto-quote, and do not mention referral classes at all.
- Never invent a staff name, title or figure. The staff directory is at
  `S:\Public\Chutter Land\STAFF DIRECTORY.xlsx`. Ivan Yanchev's team card was
  removed 2026-09-25 per Morgan; do not re-add him. Jay Dhawan's card was removed 2026-12-01 per
  Morgan (he came off the apps 2026-11-26); do not re-add him.
- Mako messaging mirrors the quotemako.com hero (2026-09-25, per Morgan):
  headline "Quote a CGL in seconds.", email-first lede ("Mako reads it,
  underwrites the risk", never "classifies", per Morgan 2026-10-07), buttons **Get
  Appointed** (quotemako.com/register) + **Broker Login** (quotemako.com/login),
  the 20% commission line, and the compact "Forward the application" mailto
  callout. No "Launch Mako" buttons anywhere, and no feature-card row in
  the home band (removed 2026-09-25). When Mako's own hero changes,
  change the home band, the hero quick-box and mako.html together.
- Mako's label is **AI Powered Quote Engine** (per Morgan 2026-12-01; no hyphen in
  the label, as on Mako's own page title): page title, hero tag, the home
  quick-box, structured data. The lede sentences still mirror the Mako hero
  ("our AI-powered submission-to-quote engine").
- Mako facts come from the chutter-ai codebase, not assumption. Email-to-quote is
  `submit@quotemako.com`, must be sent from the broker's registered address,
  accepts PDF / Word / `.msg` / images, reads the email body, and replies with a
  quote link or a referral confirmation in about a minute. No login needed.

## Session notes

- 2026-10-29: Remote Control switched on for the site chat (session
  local_45e87c8c-d69a-4ea2-a54c-89527912155a) so Morgan can follow it from the
  Claude mobile app; it resets if the session restarts.
- 2026-11-06: compaction hooks live in `~/.claude/settings.json` (PreCompact
  extract to `~/.claude/compaction-saves/`, SessionStart `compact` instruction
  to re-read every app's CLAUDE.md in full, 500-line chunks, then fill gaps
  here + in memory and commit). First real post-compaction run on this chat
  was 2026-11-06 and the instruction appeared as designed.

## Source control

Commit and push after substantive changes; Morgan has granted git permission.
Git identity `Morgan Chutter <morgan@chutteruw.com>`, commit trailer
`Co-Authored-By: Claude ...`.
