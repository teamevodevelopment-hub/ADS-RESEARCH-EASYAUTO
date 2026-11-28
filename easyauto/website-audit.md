# easyAuto website audit (applyeasyauto.com)

Audited 2026-11-28 in Chrome. Pages: home, /apply, /rates, /blog, /privacy, /terms and French equivalents (/fr, /fr/demande, /fr/taux, /fr/confidentialite, /fr/conditions). Application page detail: [apply-page-review.md](apply-page-review.md). Earlier content review: [website-review.md](website-review.md).

## What's already good

- Clear positioning and honest numbers: APR, term, cost of borrowing and total on home and /rates; 35% APR cap stated; OAC disclaimers.
- Soft check, no SIN, 2 minutes repeated consistently.
- /rates is strong: rate drivers, term comparison table ("60 → 84 months lowers payment by $53 but adds $2,990 interest"), 15 named lenders with a trademark disclaimer, rate FAQ.
- Technical basics: titles and meta descriptions on every page, one H1, hreflang EN/FR, FinancialService + FAQPage structured data, sitemap.xml and robots.txt, no broken images, fast (homepage LCP ~0.9 s, application page loads ~0.3 s), no console errors.
- French version has full content parity (FR homepage text ≈ EN length).
- Privacy policy covers collection, use, sharing, consent, cookies, security and a privacy officer (Law 25).

## Problems and recommendations

### Fix now (blocks ads or creates risk)

1. **No Google tag / Tag Manager on any page.** `dataLayer` events (`apply_start`, `apply_step`) are pushed on /apply, but nothing reads them. Add GTM + Google Ads conversion (application completed) + GA4 before any ad spend.
2. **Canonical, hreflang and sitemap point to `applyeasyauto.com` but the site lives on `www.applyeasyauto.com`** (non-www redirects to www). Google gets told the "real" URL is one that redirects. Pick one host (www) and update canonical tags, hreflang, sitemap `<loc>`s and the robots.txt Sitemap line to match.
3. **No call/text consent on the contact step** and the privacy policy doesn't mention texts or CASL. Add a consent line + privacy link under the phone field, and a messages section to the policy.
4. **"Backed by names you know" shows Equifax and TransUnion logos.** "Backed by" implies endorsement; credit bureaus don't back lenders' brokers. Reword (e.g. "Lenders in our network report to Equifax and TransUnion") or remove those logos. If mycar / myloan.ca / Trucktown / Autocorp.ai are sister or partner companies, say what the relationship is.
5. **Bank logos and names on /rates** (CIBC, RBC, TD, Scotiabank, National Bank, Desjardins…): keep only lenders you have a signed relationship with; the disclaimer helps but doesn't cover listing a lender you can't actually submit to.
6. **Licensing:** competitors show "OMVIC registered". If easyAuto sells or arranges vehicle sales and delivers in Ontario, OMVIC registration (and the Quebec OPC equivalent) likely applies — confirm and show the number in the footer.

### Trust and conversion

7. **Add a phone number** in the header, footer and /apply (click-to-call on mobile). Every competitor has one.
8. **Add reviews.** No ratings anywhere; competitors show 4.7–4.9★ with hundreds to thousands of reviews. Start a Google Business Profile, ask every delivered customer for a review, then show a review widget near CTAs.
9. **Add an About / Contact page** (both 404 today): who runs easyAuto, legal name, address, hours, licence numbers, team photos. Footer has no legal name or address.
10. **Make "15+ lenders" consistent** — home says 15+, /rates says 15 and lists 15.
11. **Turn "Who we help" anchors into real pages**: /bad-credit, /new-to-canada, /consumer-proposal, /self-employed (+ FR). Each gets its own headline, FAQ and apply link — these double as Google Ads landing pages and SEO pages.
12. **Remove the header "Exit" link on /apply** and pass the ad's segment/city into the application headline (`?for=newcomer`).

### SEO and content

13. **The blog is empty but listed in the sitemap** ("Our first articles are on the way"). Either publish 4–6 articles on the promised topics (bad credit, proposals and bankruptcy, new to Canada, self-employed) or noindex the page until it has posts.
14. **City pages** for Toronto, Ottawa, Hamilton, Mississauga, Montréal, Laval, Gatineau, Québec City (Approval Genie uses city pages in ads and SEO).
15. **Structured data:** add `Organization` (name, logo, sameAs Instagram, contactPoint) and `areaServed` Ontario + Quebec to the FinancialService block.
16. **Backlinks: 0** (Semrush). Get listed on comparison sites (Loans Canada, Finder, Ratehub-type directories), newcomer associations and credit-counselling resources.
17. **Accessibility:** the lender marquee on /rates repeats each name twice in the page text (screen readers read the list twice) — hide the duplicate copy with `aria-hidden`. One homepage image has no alt text.

### Nice to have

18. Live chat or a "text us" button for people who won't fill a form.
19. A pre-qualification result screen ("You're likely to qualify with 3 lenders") at the end of /apply to reward completion.
20. Exit-intent or "save and finish later" by email for people who stop at step 2.

## Not checked

- Steps 3–4 of /apply (need real personal details; nothing submitted).
- Real-device mobile performance (window resize did not apply on the homepage check; /apply was checked at phone width earlier and was fine).
- Whether the listed lender relationships and partner logos are contractually accurate.
