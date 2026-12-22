# Bakkerij Gevaert website

One-page site for Bakkerij Gevaert, Polderstraat 55, 8301 Heist-aan-Zee. Designed and built by Tuur Mattheeuws (graphic designer, works on Mac). Talk to Tuur in Dutch (Flemish).

## Writing rules
- Never use the em-dash character in any text (site copy, comments, answers to Tuur).
- Site copy is Dutch (nl-BE). Place name is always written "Heist-aan-Zee".
- Do not invent products, prices or facts about the bakery. Ask Tuur.

## Stack (deliberate choice)
- Static site: `index.html` + Tailwind CSS (CLI) + a little vanilla JS. No framework.
- Next.js was considered and rejected: one page, rarely changes, owners are not technical, static hosting means nothing to maintain or break. Only revisit if the site grows (product pages, order form, multiple languages, webshop).
- Tailwind v3.4.16. Config in `tailwind.config.js`, source CSS (fonts + small custom classes) in `input.css`, output in `css/site.css` (committed, minified).

## Commands
```bash
npm i -D tailwindcss@3.4.16                                   # once
npm run dev                                                   # Tailwind watch + server on http://localhost:3000
npm run css                                                   # minified css/site.css before publishing
npx tailwindcss -i input.css -o css/site.css --watch          # while editing
npx tailwindcss -i input.css -o css/site.css --minify         # before publishing
python3 -m http.server 3000                                   # preview on http://localhost:3000
```
Open `index.html?demo` to preview the vacation banner.
Always rebuild `css/site.css` after adding new Tailwind classes, otherwise they have no effect.

## Brand (from the huisstijlgids)
Colors (Tailwind tokens):
- `bordeaux` #7A232C (primary), `bordeaux-dark` #5E1A21 (footer)
- `roze` #DBA5A5 (primary, light pink), `roze-light` #F6E6E6 (tint)
- `donkerroze` #B15F67 (secondary, accents only, not for small text)
- `beige` #E2B881 (secondary), `beige-light` #F8EEE0 (section background)
- `ink` #3A1517 (body text), white

Fonts:
- Headings: Shantell Sans Bouncy, medium (500) italic. Class `font-hand` (sets italic, weight 500, BNCE axis 50). Self-hosted in `fonts/`.
- Secondary / body: Engria via Adobe Fonts, kit `<link rel="stylesheet" href="https://use.typekit.net/wdo3ugy.css">` in `<head>` (weights 400 and 700, regular + italic; no 500, so `font-medium` renders as 400). Class `font-serif` = `['engria', 'Alegreya', 'Georgia', 'serif']` in `tailwind.config.js`. Tracking 100 (`letter-spacing: 0.1em`) on `.font-serif` in `input.css`; `.font-hand` resets it to normal. Elements with their own `tracking-*` class (uppercase labels, footer) keep that value.
- Fallback: if the Adobe kit does not load, the browser falls back to Alegreya (400/500/700, self-hosted in `fonts/`, declared in `input.css`). Keep Alegreya in the stack and in `fonts/`. Tested by blocking use.typekit.net.

## Logos and illustrations (`img/`)
Original SVGs live on Tuur's Mac in "Huisstijil - Bakkerij Gevaert/SVG". Rules from Tuur:
- Colored logos may be recolored freely.
- The white Visser files (`Wit_Visser*.svg`) are specifically drawn inverted for dark backgrounds. Never recolor or modify them; use them as-is.

Files in use:
- `woordmerk-enkel-wit.svg`: wordmark "Gevaert" only, white (recolored from Rood_Woordmerk - Enkel). Hero.
- `woordmerk-totaal-wit.svg`: wordmark + "Sinds 1931 / Uw warme bakker", white. Footer.
- `visser-wit.svg`: original Wit_Visser.svg (the baker with peel and basket). Section 4, on bordeaux. Decorative, `alt=""`.
- `visser-haakWit.svg`: white Visser fishing (white file, do not recolor). Vacation banner.
- `visser-haak.svg`: Rood_Visser - haak recolored #7A232C. No longer used.
- `icoon.svg`: the G icon. Favicon.
The mascot is called "de Visser".

## Page structure (approved by Tuur, section by section)
1. Hero: full-bleed night photo of the shop window (`etalage.webp`) with bordeaux overlay, only the white wordmark (Woordmerk - Enkel), two buttons: "Bel om te bestellen" (tel:) and "Openingsuren" (#bezoek). No navigation bar, no info strip below the hero (both removed on purpose).
2. Over ons (proposal Dec 2026, awaiting Tuur's approval): the story in three zigzag chapters. (a) Label, title "Welkom bij Jan en Severine", lead line, hand-font year "1931" + the 1931 paragraphs left; `willy.webp` (old sepia photo of founder Willy De Grauwe with a handcart, supplied by Tuur) right at its own ratio 486/728, with a beige "Willy De Grauwe" label bottom left. (b) `jan-severine.webp` with the "Jan & Severine" label left; year "2001" + the 2001/2008 paragraph and "Elke dag opnieuw" right. (c) Centered close: "We zijn trots...", "Van onze familie, voor de uwe." in `font-hand`, stats row (1931 / 3de generatie / Jan & Severine 2001). Mobile: one column in reading order. `zakjes.webp` deliberately unused (handwritten names on the bags). Text (approved):
   - Seven paragraphs supplied by Tuur (Dec 2026), starting "Drie generaties, één passie. Sinds 1931." and ending "Van onze familie, voor de uwe." See `index.html`.
   - Facts from that text: founded 1931 by Willy De Grauwe and Maria Savels; continued by their daughter Marcelline De Grauwe and son-in-law Jozef Gevaert; Jan Gevaert took over in 2001; Severine Allegaert joined in 2008.
3. "Vers. Warm. Ambachtelijk.": beige-light section, heading left, short text + arrow buttons right, horizontal scroll-snap photo gallery. Keep as is.
4. "Iets speciaals nodig? / bel ons even" (lowercase b, no period): built to Tuur's design at 2000 x 771. Section uses `aspect-[2000/771]` on desktop and all positions in % / vw so the composition scales. Text block at left 23.4%; bold body text; small white pill button "Bestel hier" with phone icon (tel:). The Visser at left 46.8%, height 124% of the section, top 0: some space above the peel, legs cut off at the bottom by `overflow-hidden`. On mobile: centered text, Visser below, also cut off at the bottom.
5. Openingsuren table (today's row highlighted in bordeaux via JS) + address card with "Route plannen" (Google Maps link) and phone.
6. Footer: total wordmark, address line, copyright.
Design version 1 was preferred over a later version with a nav bar, primary building logo in the hero and product cards. Do not reintroduce those without asking.

## Semantiek
Rules for the HTML structure of `index.html`. Keep them when changing the page; they do not change the visual design.
- `<html lang="nl-BE">`. Body order: vacation banner, `<main>`, `<footer>`. No `<nav>` or `<header>` with a menu (deliberately none).
- Vacation banner is `<aside id="vakantie" aria-label="Vakantiemelding" role="status">`; its Visser icon has `alt=""`. The script unhides it before filling in the text, so screen readers announce it.
- Exactly one `<h1>`, in the hero: `<h1 class="flex"><span class="sr-only">Bakkerij Gevaert, uw warme bakker sinds 1931</span><img src="img/woordmerk-enkel-wit.svg" alt=""></h1>`. The name is real text (not only an alt), because outline tools report an h1 with only an image as empty. `flex` keeps the image exactly where it was.
- The hero is a `<div id="welkom">`, not a `<section>`: that way the h1 titles the whole page (otherwise outline tools show "Untitled BODY") and the sections fall under it.
- Nesting order: `<section>` (with an h2) > `<article>` (with an h3) > `<div>` for layout. Heading outline, set by Tuur:
  ```
  H1 Bakkerij Gevaert, uw warme bakker sinds 1931
    section#welkom-knoppen   H2 Welkom bij Jan en Severine
                             H3 Bel om te bestellen, H3 Openingsuren (the two hero buttons, each link inside an <h3 class="flex">)
    section#ambachtelijk     H2 Vers. Warm. Ambachtelijk.
      article#over-ons       H3 Over ons
      article#assortiment    H3 Onze bakkerij op beeld (gallery)
    section#bestellen        H2 Bestel hier
    section#bezoek           H2 Praktisch
      article                H3 Openingsuren
      article.grid           H3 Adres
  ```
- Where the outline text is not visible in the design, the heading is `sr-only` (h2 "Welkom bij Jan en Severine", "Vers. Warm. Ambachtelijk.", "Bestel hier", "Praktisch"; h3 "Onze bakkerij op beeld", "Adres"). The visible big titles that are not headings are `<p>` with the same classes: "Welkom bij Jan en Severine" (in Over ons), "Iets speciaals nodig? bel ons even", and "Vers. Warm. Ambachtelijk." (this one `aria-hidden="true"`, it duplicates the sr-only h2). Visible headings: h3 "Over ons" (the small label) and h3 "Openingsuren". "Bezoek ons" stays a `<p>`.
- The sr-only h2 of a section comes first in its DOM, before its articles, so the outline is correct even where the visible title sits lower in the layout.
- Each `<section>` and `<article>` has `aria-labelledby` pointing to its own heading (ids end in `-titel`). Anchor links such as `#bezoek` rely on the section ids.
- Gallery: scroll container `<div id="galerij" role="region" aria-label="Fotogalerij" tabindex="0">` containing `<ul class="flex w-max ...">` with each photo in `<li class="flex shrink-0">`. Arrow buttons have `aria-label` and `aria-controls="galerij"`. New photos go in a new `<li>`.
- Opening hours table: `<caption class="sr-only">`, days are `<th scope="row">`, hours in `<time datetime="06:30">`.
- Address and phone are in `<address>` (the whole address card, and the footer line), with `not-italic`.
- Decorative images (Visser in section 4, Visser in the banner) have `alt=""`; content photos keep a descriptive alt.
- Phone links are always `tel:+3250511268`. A link whose text is not the number gets an `aria-label` that says it calls (e.g. "Bestel hier: bel 050 51 12 68"). Icons inside buttons/links have `aria-hidden="true"`.
- Structured data: `<script type="application/ld+json">` in `<head>` with schema.org `Bakery` (name, address, phone, url, foundingDate, openingHoursSpecification). Hours appear there too, so they now live in three places: table, `OPEN_DAGEN`, JSON-LD. Keep all three in sync. The `url` is a placeholder (TODO): replace with the final domain.
- Changes to this structure must not change the visual design: wrappers get classes (`flex`, `grid`) only where needed to keep the layout identical. Check with screenshots before/after.
- Validate with `npx html-validate index.html` (must pass with 0 errors). The few `html-validate-disable-next` comments in the HTML are deliberate and carry their reason; do not remove them without solving the reason.

## Practical info
- Phone: 050 51 12 68 (link `tel:+3250511268`)
- VAT: BTW: BE 0677.387.820. Shown in the footer under the address line (outside `<address>`, same small uppercase style).
- Opening hours: Mon, Tue, Fri, Sat, Sun 06:30 to 19:00. Wednesday and Thursday closed. Note under the table: hours may differ on holidays.
- Hours appear three times: in the HTML table, in `OPEN_DAGEN` in the script and in the JSON-LD in `<head>`. Keep all three in sync.

## Vacation banner
The owners (Jan and Severine) are not technical and must be able to set a holiday notice without Tuur and without a CMS.
- Source: the response sheet of a Google Form, published as CSV (File > Share > Publish to web > CSV). The owners fill in the form; each answer becomes a row.
- Columns: `Timestamp | Eerste dag gesloten | Laatste dag gesloten`. The timestamp column is called "Timestamp" because the Google account is in English (format d-m-yyyy hh:mm:ss, e.g. 22-12-2026 11:49:30; `/` also accepted). There is no question for a custom message, so the default texts in `toonVakantie` are always used (Tuur writes those). `leesCsv` finds columns by name ("timestamp"/"tijdstempel" anywhere in the header, "eerste"/"van", "laatste"/"tot", optional "bericht"), not by position.
- Only the newest submission counts (highest timestamp; if no timestamp is readable, the last non-empty row; empty rows are skipped). So Jan and Severine can only have one holiday planned at a time, and they correct a mistake by filling in the form again. Older rows are never used as a fallback, not even when the newest one is rejected.
- Automatic corrections on that one row (`corrigeerPeriode`): (1) last day before first day: try the last day with the first day's year, then the year after (holiday over New Year), e.g. 28-12-2026 to 4-1-2000 becomes 4-1-2027; (2) if that fails but the two dates swapped form a valid period, swap them; (3) still longer than `MAX_VAKANTIE_DAGEN` (45, counting first and last day), or first day more than 2 years in the past or future: no banner. Non-existent dates (31-2) are read as empty.
- The sheet's locale is set to Netherlands, so dates arrive as d-m-yyyy (e.g. 5-11-2026). `leesDatum` also accepts d/m/yyyy and yyyy-mm-dd.
- `VAKANTIE_SHEET` at the top of the script in `index.html` is filled in with the published CSV link of that sheet.
- Behaviour: banner appears `BANNER_DAGEN_VOORAF` (14) days before the holiday ("Let op: van ... tot en met ... zijn we met vakantie."), during the holiday it says when they reopen (skips Wednesday/Thursday), and disappears automatically afterwards. A Bericht column, if ever added, would override the default text.
- Google Business Profile was considered: the Places API only returns special hours for the next 7 days and needs an API key + server, so it is not used for the banner. Possible later: pull regular hours from Google Business Profile if the site moves to a server setup.

## Photos
- Originals (152 photos, 2048 px, Z62_8239 to Z62_8410) are on Tuur's drive `/Volumes/Tuur/Gevaert`. Site uses WebP exports at max 1800 px, quality 74.
- In use: etalage (8361), jan-severine (8320), toonbank (8259), manden (8266), broodjes (8374), kastjes (8304), rekken (8261), plus koeken, donut, jan, severine, confituur (added by Tuur as JPG, converted to WebP the same way). `willy.webp`: historical photo of Willy De Grauwe, from Tuur (~/Downloads/Willy.jpg, only 486 x 728 px; ask for a higher-resolution scan).
- Do not use photos where customers are recognizable.

## Open items
- Responsive images (`srcset`), meta/Open Graph tags + share image, full favicon set.
- Hosting: static (Netlify, Cloudflare Pages, GitHub Pages or the hosting of their domain).
- Replace the placeholder `url` in the JSON-LD (`https://gevaert-website.vercel.app/`) with the final domain.
- The huisstijlgids PDF still has template leftovers: "Business Name: Smederij (JC 'T verzet)" and the primary color labelled "Groen/Blauw".
