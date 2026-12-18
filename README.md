# CEdMA Enterprise website

The public website for CEdMA Enterprise, at https://cedma-enterprise.org.

The site is static HTML and CSS, with one small script. There is no build step, framework, or database, so any web server that can serve files will run it. To preview it locally, open `index.html` in a browser or run a simple server from this folder (for example `python3 -m http.server`).

Members-only content (surveys, pulse results, newsletters, and SIG meeting pages) lives on the members site at https://members.cedma-enterprise.org, which is hosted separately on YourMembership. This site only links to it.

## Folder layout

| Path | Contents |
|---|---|
| `*.html` | One file per page (see the page list below) |
| `404.html` | Not found page. Uses root-absolute paths so it works at any URL depth |
| `css/styles.css` | All site styles. Brand colors, fonts, and spacing are variables at the top |
| `css/fonts.css` | `@font-face` rules for the self-hosted brand fonts |
| `js/main.js` | Mobile menu, calendar filter, register buttons that hide after an event, the members ticker loop, the footer year, and the development site banner. It also holds agenda tab code, which no page uses at the moment |
| `js/consent.js` | Cookie consent banner. Loads Google Tag Manager only after a visitor accepts analytics |
| `assets/fonts/` | Brand fonts as woff2 (Latin and Latin Extended subsets) |
| `assets/logomark/` | Logomark in rgb, rgb-dark, black, and white, as SVG with PNG fallbacks |
| `assets/logo/` | Full logo (logomark and wordmark) in rgb, rgb-dark, black, and white, as SVG and PNG. Not used by the site; kept here so other sites and documents can link to it |
| `assets/board/` | Board headshots |
| `assets/awards/` | Award winner photos |
| `assets/events/` | Conference and venue photos |
| `assets/speakers/` | Conference speaker photos, kept for future agendas (not used on any page at the moment) |
| `assets/partners/` | Partner logos, as supplied by each partner |
| `assets/members/` | Member logos for the home page ticker |
| `assets/share.png` | Social preview image used for LinkedIn and other link previews |
| `assets/events/conference-16x9.png`, `conference-4x3.png`, `conference-1x1.png` | Conference images in the three aspect ratios Google asks for, listed in the Event structured data on events.html (logo on the brand background, no text, so they can be reused for each conference) |
| `assets/favicon*`, `apple-touch-icon.png` | Browser and device icons |
| `robots.txt`, `sitemap.xml` | Search engine files |
| `.well-known/security.txt` | Tells security researchers to report problems to support@cedma-enterprise.org. Its `Expires` date must be renewed before 12 December 2027 |

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `research.html` | Research (surveys, pulse, and newsletters) |
| `events.html` | Conferences: the next two conferences, the venue, and past conferences |
| `calendar.html` | Calendar of SIG meetings, workshops, and conferences |
| `sigs.html` | Special Interest Groups and Leadership Challenge Groups |
| `cttm.html` | CTTM certification |
| `workforce-development.html` | Workforce Development Program (not yet linked from the menu or footer) |
| `speaker-guide.html` | Presentation guide for member speakers, linked from the SIGs and Conferences pages |
| `about.html` | About us |
| `board.html` | The board |
| `awards.html` | Awards |
| `partners.html` | Partners |
| `membership.html` | Membership |
| `policies.html` | Policies, including contact details and the registered office |
| `code-of-conduct.html` | Member Code of Conduct |
| `terms.html` | Terms and Conditions |
| `privacy.html` | Privacy Policy |
| `faq.html` | Frequently asked questions, with FAQ structured data |

## Deploying

Copy the whole folder to the web root. The server should:

- serve `404.html` for missing pages (in nginx, `error_page 404 /404.html;`)
- serve `.woff2` files as `font/woff2`
- send `X-Robots-Tag: noindex` on any test or staging copy, because `robots.txt` allows indexing
- serve `/.well-known/security.txt` as `text/plain` (some nginx configs block every path that starts with a dot, so allow `/.well-known/`)

Redirects from the old site's URLs are handled in the nginx config, not here.

## Common updates

**Adding or changing a calendar entry.** Edit the lists in `calendar.html`. Each row has a `data-kind` of `sig`, `workshop`, or `conference`, which the filter buttons use. Give each Register button `data-register` and a `data-ends` time in UTC (for example `data-ends="2027-02-10T17:00:00Z"`, the end of the session), and it hides itself once that time has passed. Move past events from the upcoming list to the past list.

**Changing conference dates or venue.** Update `events.html`, the calendar, and the home page. `events.html` also has structured data (the `application/ld+json` script in the head) listing each conference's dates and venue, which needs to match.

**Adding a newsletter or survey.** Add the link in `research.html`. Newsletter PDFs are hosted on the members site, so link to the file there.

**Changing partners.** Add the logo to `assets/partners/` and edit `partners.html`. Annual partners come first, then one section for the partners of the most recent conference. Give each logo `width` and `height` attributes so the page doesn't shift while it loads.

**Changing the members ticker.** The home page lists each member once, in the `member-ticker__track` list in `index.html`. To add a member, put the logo in `assets/members/` (SVG, or PNG with a transparent background at least 400px wide, named after the company, such as `acme.svg`) and add a line in alphabetical order:

```html
<li class="member-ticker__item"><img src="assets/members/acme.svg" alt="Acme" width="130" height="26" loading="lazy" decoding="async" style="--o: 0.7"></li>
```

Trim any empty space around the logo first. Set `width` and `height` so every logo covers a similar area: about 3,400 square pixels, no taller than 52px and no wider than 170px (a 5:1 wordmark is about 130 by 26, a square icon about 52 by 52). Each logo also has `--b` or `--o` in its `style` so they all show at a similar gray: `--b` below 1 darkens a light logo, and `--o` below 1 lightens a dark one. Start a new logo without either and adjust until it matches its neighbors. To remove a member, delete its line and its file. `js/main.js` shuffles the list on each page load, copies it to make the loop seamless and sets the speed from the number of logos, so nothing else needs changing.

**Changing board members.** Add a square headshot to `assets/board/` (named `firstname-lastname.jpg`) and edit `board.html`.

**Adding a page.** Copy an existing page so it keeps the header, footer, font links, and meta tags. Then update its `<title>`, meta description, canonical URL, and `og:url`, and add it to `sitemap.xml`.

**After any change,** update the `lastmod` date in `sitemap.xml` for the pages you changed.

**After changing CSS or JavaScript,** update the `?v=` number on that file's link in every page. Use the Unix timestamp of the change (run `date +%s`), so each update gets a new number even on the same day. Each file has its own number: `css/styles.css`, `css/fonts.css`, `js/main.js`, and `js/consent.js`. A new number makes browsers fetch the new file instead of using an old copy from their cache.

## Analytics and cookies

Google Analytics runs through Google Tag Manager, and only after a visitor accepts it in the cookie banner. `js/consent.js` is loaded in the head of every page. It sets Google Consent Mode to denied by default, shows the banner on a first visit, and loads Tag Manager only when the visitor accepts. The choice is kept in `localStorage` (key `cedma-analytics-consent`), and the Cookie settings link in the footer reopens the banner. Declining after accepting removes the `_ga` cookies and reloads the page.

- Don't paste Google's standard Tag Manager snippet into pages. It loads Google before the visitor has chosen.
- In Google Analytics, set data retention to 14 months, to match the Privacy Policy.
- If you add tags in Tag Manager that set other cookies, list them in section 11 of `privacy.html`, and ask for consent before they run.

## SEO

- Every page has its own title, meta description (120 to 155 characters), canonical URL, and Open Graph tags. Keep these up to date when page content changes.
- The home page has Organization structured data, including the LinkedIn page. The conferences page has Event structured data.
- Fonts are self-hosted, and the two main weights are preloaded. The only third-party service is Google Analytics, through Google Tag Manager (container `GTM-NRC2X9RG`). If you add another, update `privacy.html`.
- Submit `sitemap.xml` in Google Search Console after launch.

## Brand

The site follows the CEdMA Enterprise Brand Guidelines (v2.5).

- **Colors.** Deep Slate for the header, footer, and dark panels. Warm White for the page background. Aged Amber for every call to action. Sage, Signal Blue, and Warm Grey as secondary colors. No pure black or pure white.
- **Type.** Cormorant Garamond for headings and the logotype, Albert Sans for body text and the interface, and DM Mono for dates, statistics, tags, and labels.
- **Logo.** The header and footer use the rgb-dark logomark on Deep Slate.
- **Writing.** Sentence case for headings, with proper names capitalized. US spelling with British grammar and punctuation, and the Oxford comma. Punctuation goes inside quotation marks only when it is part of the quote. No em or en dashes, and no emoji. Plain words.

### Accessibility adjustments

- Aged Amber buttons use Deep Slate text, because Warm White on amber is too low in contrast.
- Small amber text on Warm White uses a darker amber (`#8C6420`), and muted text uses `#5A6472`, because Aged Amber and Warm Grey are too light for text on Warm White.
- Inline links use Signal Blue. Call-to-action links use Deep Slate with an Aged Amber underline.

## Content rules

- No prices anywhere on the site.
- Contact is by email only. Members and everyone else use community@cedma-enterprise.org, partners use partner@cedma-enterprise.org, and technical problems with the website (broken links, accessibility, security reports) go to support@cedma-enterprise.org. The only postal address is the registered office on the Policies page.
- There are no forms. Membership applications and partner enquiries go by email.
- The Terms and Conditions and the Member Code of Conduct are legal text. Change them only when the approved wording changes.

## Structured data

Pages carry schema.org JSON-LD in the `<head>`. Every block points back to one organization record, `https://cedma-enterprise.org/#organization`, defined on the home page.

- **Home:** the organization and the website.
- **Calendar:** one `Event` per SIG session that has a confirmed title and registration link. Its `offers` block needs a `validFrom` date, the day registration opened (Google flags it if missing). When a session is added, changed, or moves to Past events, add, update, or remove its block. Placeholder sessions get no block.
- **Conferences:** an `Event` for the next conference. Its `offers` block also needs a `validFrom` date. Update it when the next conference changes.
- **The board:** every director, non-executive director, and officer as a `Person`, with their role. Update it whenever the board changes.
- **CTTM:** the credential and the program that leads to it.

Check changes with Google's Rich Results Test and the Schema.org validator.
