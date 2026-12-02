# NY HVAC Services — redesign proposal

[![NY HVAC social preview: the red-over-blue diamond splits into heat and cool, the company van pulls up and flashes its headlights, the 24/7 live answer badge lands, and the mobile tab bar rises in](og/og-preview.gif)](og/og-video.mp4)

<sub>Social preview video, 1200×630 at 60 fps. Click for the full-quality mp4.</sub>

**Live:** https://ny-hvac-services.vercel.app/

A single-file concept homepage for **nyhvacservicesinc.com**, the website of NY HVAC Services Inc., a family-owned heating, cooling and plumbing company with offices in Williamsburg (109 S 5th St, (718) 551-2029), Astoria (25-21 49th St, (718) 751-6728) and Columbus Circle (3 Columbus Cir, Suite 1500, (929) 575-5155). It replaces the current WordPress theme from 2017–2018, which runs Slider Revolution 5.4.7.1.

## Concept

**Either extreme, any hour.** The NY HVAC logo is a diamond split in two colors, and every service icon on the live site uses the same red-over-blue diamond. This redesign treats that diamond as heat over cool. The hero is one big diamond: the red half has a flame and rising heat shimmer, the blue half has a snowflake and falling cool air, and a white band reads "Heating ◆ Cooling ◆ Plumbing." On load the halves slide together, the band seals them, the company van (drawn in the real livery, with the red swoosh, side logo and 718.551.2029) drives in and flashes its headlights, and a cab-yellow **24/7 live answer** badge springs onto the diamond. The headline is the company's own slider line: **"Fast. Friendly. *Honest.*"**

The rest of the page keeps the diamond language: diamond bullets and dividers, diamond tab tiles, a diamond slider thumb and diamond FAQ markers.

- **"What's going on at your place?"** Six situation tabs (No heat · AC is out · A leak · A clog · No hot water · My building). Each one lists the services from the live site's own pages, linked to them, with a "good to know" card built from the site's own copy (heat pumps run all year, filter care, leak warning signs, clog prevention, the 10–15 year water-heater rule). The hero chips open the matching tab.
- **The meter doesn't run (set piece, near the end).** The site's best argument, "we charge by the job, not by the hour," gets an NYC metaphor: a taxi meter. Drag "How long the job takes" from half an hour to six hours. On the hourly card, a red LED meter counts time and billable hours and a cab-yellow bar climbs ("that's 8× the first half hour"); on the NY HVAC card, a ticket stamped "Quoted before work" stays locked. No prices are shown, because the site doesn't publish any. It plays from 0:30 to 4:00 once when it scrolls into view.

**Page order:** diamond hero → proof band → situation tabs → what you can expect (six promises + the company's 2017 YouTube video and family-owned story) → reviews by borough → the meter + coupons / financing / membership → three offices → FAQ → schedule form → footer.

**Carried over from the live brand:** the logo (diamond, blue/red bar, heavy condensed black lettering with a white keyline), brand red `#DD2F34` and blue `#1E7DB8` sampled from the live computed styles (with darker `#B5222A` / `#14628F` versions for text), the site's yellow accent (now taxi yellow `#FFD21F`), the split-diamond icon system, the van livery, and the site's phrases ("Fast, Friendly, Honest," "cold wintry Brooklyn night," "more like a sauna," "we won't rest until," "Schedule service now").

**Type:** Archivo (one variable family: 62% width at 850–900 weight for display, which matches the logo's condensed black lettering, and normal width at 400–650 for body and UI), Zilla Slab SemiBold Italic for the accent words, Red Hat Mono for the meter, tickets and labels.

## Audit summary (live site, December 2026)

1. **The Reviews page is broken.** `/reviews/`, the page every "Read Our Reviews" and "More Reviews" link points to, shows only "Your subscription is not active — Please visit the admin site to re-activate your subscription." The same message sits in the middle of the main **Heating & AC** page (`/cooling-heating-service/`). A lapsed review-widget plugin is telling every visitor the site isn't maintained. → Remove or renew the widget; this build shows the nine reviews already on the site, by borough.
2. **The homepage's first screen is a blank slider.** The hero is a Slider Revolution carousel whose text ("Fast, Friendly, Honest," "100% satisfaction guaranteed," "24/7 live answer") is baked into PNG images. For the first few seconds it's a gray photo with a lone "Learn More" button, and search engines and screen readers never see the headline. → A real H1 and copy, with the illustration as a `<figure>` with a text alternative.
3. **Four different "years in business."** The About page says "over 30 years" and, a paragraph later, "nearly thirty years"; the Manhattan page says "over 25 years"; the Queens page says "over two decades." No founding year appears anywhere. → Pick the true founding year and compute the years from it. This build says "family owned and operated" and leaves the number out until it's confirmed.
4. **Three phone numbers, and the wrong one on the button.** Brooklyn pages show 718-551-2029, Queens pages 718-751-6728 and Manhattan pages 929-575-5155, but the floating "Call Now" button dials the Brooklyn number on every page, including Manhattan's. The Manhattan menu has no Plumbing section, and "Brooklyn" in the Locations menu is just the homepage. → One site with all three offices, each number tap-to-call where it belongs.
5. **Swapped labels on the homepage promo cards.** The image labeled "Maintenance Program" links to Financing, the "Financing Available" image links to Contact, and the text under it reads "Membership Program." → Fixed in this build: Coupons, Financing and Membership each have their own card and destination.
6. **Coupons are 30 images with no text.** Every coupon is a 2018 JPEG printed through `javascript:void(printSpecial(...))`. The terms and expiration dates (if any) can't be read by search or screen readers, two coupons share the same print ID (`printReady20`), and nothing shows whether any of them are still valid. → Text coupons with terms and dates; confirm which are current.
7. **A raw shortcode is live on the Contact page.** `[ebs_seo_cp_full]` prints as text under the intro. → Remove it.
8. **Search and sharing basics are missing.** No `og:image` on the homepage, Contact or Reviews; `twitter:card` is `summary`; the only structured data is `WebSite`/`WebPage`, with no local business, address, phone or hours; the homepage description reads "an heating"; and the brand name varies ("NY HVAC Services," "New York HVAC Services," "NY HVAC Inc."). → One name, full meta, an OG video and image, and one JSON-LD graph (`HVACBusiness` with all three offices, `FAQPage`, `VideoObject`).
9. **Dead and duplicate social links.** Every footer links Google+ (shut down in 2019), and the three borough sections link three different Facebook pages. → Removed Google+; confirm which Facebook page is current.
10. **Stock photography.** The homepage relies on a smiling stock family and a stock model with a logo pasted on his shirt; the van is a mockup. → No people photos in this build. A shoot of the real crew, vans and a job in progress would be the best next investment.
11. **Accessibility.** The six homepage photo tiles and four service icons are image links with no accessible name (alt text "example-image" or empty); headline copy lives in images; the testimonial carousels auto-rotate with no pause; the mobile menu markup is printed three times. → axe-core: **0 violations** (WCAG 2.2 AA + best practice) at 1440, 390 and 360px in this build.
12. **No email address anywhere.** Contact is phone or forms only (one form asks for a captcha). → Add a public email to the footer and `sameAs`/`email` in the structured data.

## What's in the redesign

- Utility strip (labeled `aside`) with 24/7 live answer and all three tap-to-call numbers; sticky header with the logo, anchors and "Schedule service"; working mobile menu (`aria-expanded`, focus moves to the first link, Escape returns focus).
- Diamond hero (`<figure>` with a text alternative); the heat and cool ambient motion runs for about nine seconds and then stops.
- Proof band, situation tabs (`role=tablist`, arrow/Home/End keys, `aria-selected`, `hidden` panels; vertical on desktop, a swipe row on phones with `aria-orientation` switched). The panel area reserves the tallest panel's height, so switching tabs never moves the page.
- Six promises, the company's own 50-second video as a click-to-load YouTube facade (nocookie embed), and the family-owned story.
- Reviews carousel: nine quotes from the live site with borough labels, Pause/Play (`aria-pressed`), prev/next (which pause for good), pause on hover and focus, `aria-live` off while playing and polite when paused, inactive slides `aria-hidden`, and all slides stacked in one grid cell.
- The meter: range input with `aria-valuetext` ("2½ hours") and an `aria-live` readout; the decorative cards are `aria-hidden`.
- Three office cards (a swipe row on phones), FAQ (7 `<details>`, mirrored exactly in `FAQPage` JSON-LD), and a schedule form (first/last name, phone, email, need and borough as radio chips in `fieldset`/`legend`, message) with a demo submit handler.
- **Mobile tab bar** (≤980px): diamond mark · Help · Pricing · Call · **Schedule now** pill ("Schedule" under 430px). Call opens a sheet with all three offices (`aria-expanded`, outside tap or Escape closes). Scroll-spy marks Help and Pricing (`aria-current="location"`). It rises after the van arrives, stays visible through the footer, and the footer is padded so it's never covered.

## Spacing, type, accessibility & performance

- Spacing tokens 8/12/16/24/32/48/64px, section padding `clamp(64px,9vw,112px)`; `--lh-body:1.65`, `--lh-tight:1.06`, `--track-label:.12em`; `text-wrap: balance` on headings, `pretty` on paragraphs.
- Minimums: 16px body on phones, 13px eyebrows, 12px mono labels. Body weight 400; the italic accent is Zilla Slab 600. No Playfair or hairline serifs.
- Color: brand red and blue are fills; text uses `#B5222A` and `#14628F`; white on the red button is 6.6:1; focus rings switch to taxi yellow on dark sections.
- Load sequence: header slides down → headline lines rise from padded masks → lede, CTAs, chips → diamond halves spring together → band seals → van drives in → badge and ticket land → headlights flash → tab bar rises last. Gated on `load` + `document.fonts.ready` + 250ms with a 4s fallback; reduced motion shows the final state; without JS everything is visible.
- One `backdrop-filter` (header), one rAF-throttled scroll handler using `getBoundingClientRect()` (header, reveals, scroll-spy, meter trigger), pre-tinted SVG grain, no blend modes.
- Verified at 1440, 390 and 360px: no horizontal overflow, no console errors, axe 0 violations, tab bar visible at hero/mid-page/footer and hidden on desktop, one selected tab-bar item in Help and Pricing and none at the hero.

## Notes before launch

- **Logo:** rebuilt from the live `new-logo.jpg` (532×104, too small to trace cleanly): the diamond and bar in the logo's own blue and red, and the lettering set in Archivo Black Condensed outlines with a white keyline, in one `<symbol id="brand-logo">` (plus a `brand-mark` diamond monogram for the tab bar and icons). Replace both with the company's master vector and regenerate the icons.
- **The van is an illustration** of the livery on the site's `new-truck-home-1.png` (itself a mockup). Photos of the real fleet would be better.
- **The video** is the company's own YouTube upload (`Q4sJkSmeoew`, 2017); the thumbnail is hotlinked from `i.ytimg.com`.
- **No invented claims.** Every service, promise, review and FAQ answer comes from the live site. The meter shows time and billable hours only, with no prices.
- **Confirm before launch:** the founding year (see audit item 3); whether all three offices and numbers are current; which Facebook page to keep; current coupons and their terms; membership program details; financing partner; license numbers to show in the footer; a public email address.
- **Form:** demo submit handler. Wire it to the office inbox (Formspree or a serverless function) before launch.

## Files

- `index.html` — the page (inline CSS/JS; Google Fonts is the only external dependency)
- `logo.svg`, `favicon.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`
- `og/og-video.mp4`, `og/og-image.jpg`, `og/og-preview.gif`, `og/og-video.html` (source composition; `render(t)` draws any frame)

## Social preview & metadata

- Live URL: https://ny-hvac-services.vercel.app/ — `og:url`, the canonical and every absolute URL point here until launch, so Facebook and LinkedIn scrape this page (and its video) rather than the old site.
- **At launch:** find-and-replace `https://ny-hvac-services.vercel.app` with `https://www.nyhvacservicesinc.com` in `index.html`, then re-run the URL through the Facebook Sharing Debugger.
- `og:video` is the 8-second 1200×630 mp4 (60 fps); `og:image` is its final frame.
