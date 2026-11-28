# easyAuto application page review (ad landing page)

- **Page:** https://www.applyeasyauto.com/apply (FR: /fr/demande)
- **Reviewed:** 2026-11-28, desktop and phone width. Steps 1–2 viewed; steps 3 (Home) and 4 (Income) not viewed because they need real personal details. Nothing was submitted.

## What the page does

- 4 steps: Vehicle → Contact → Home → Income.
- Step 1: vehicle type (Car / SUV / Truck / Van or minivan / Not sure yet), monthly payment slider ($150 – $1,200+, default $400), self-rated credit (Excellent 760+ / Good 660–759 / Fair 560–659 / Poor under 560 / Not sure).
- Step 2: first name, last name, email, mobile phone ("We'll call or text to go over your options").
- Saves answers as you go ("so a specialist can still help if you're interrupted"); a reload resumed at step 2.
- Soft check message appears 4 times: top banner ("Soft credit check only. Applying won't affect your credit score. A soft check is visible only to you, never to other lenders."), a badge above each step title, a side card explaining when a full check happens, and under the Continue button.
- Side card "Why apply with easyAuto": No SIN required · 15+ lenders, one application · Free, with no obligation · encrypted connection.
- Loads in about 0.3 s, no console errors, works at phone width (side cards move below the form). French version linked.

## Strengths

- The soft-check promise is clear, repeated and explained honestly (full check only if the applicant chooses a lender, and they're told first).
- Easy first step: no personal data until step 2; "Not sure" options everywhere.
- Fast, clean, mobile-friendly; progress saving.

## Problems found

1. **Google Ads conversion tracking is not loading.** The page pushes `apply_start` and `apply_step` events into `dataLayer`, but no Google Tag Manager or Google tag script loads (every script comes from applyeasyauto.com). Unless tags are injected another way, Google Ads cannot record leads, so smart bidding (Maximize Conversions / Target CPA) has nothing to optimize on.
2. **No consent wording for calls and texts.** Step 2 says "We'll call or text" but has no consent checkbox or consent text, and no privacy-policy link on the form. Canada's anti-spam law (CASL) and Quebec's privacy law (Law 25) generally need clear consent and disclosure, especially since answers are saved before the form is finished.
3. **No phone number.** Only an email address is shown. Competitors all offer Call buttons; credit-challenged applicants often want to talk first.
4. **No social proof on the page.** No reviews, star rating, deliveries or partner logos — competitors show 4.8–4.9★ with hundreds to thousands of reviews.
5. **One page for every ad.** Newcomer, consumer-proposal and self-employed ads would all land on the same generic step 1. Personalizing the headline from a URL parameter (e.g. `?for=newcomer`) would keep the ad's promise visible.
6. **Exit link in the header** sends paid visitors back to the homepage.

## Soft check: is it unique?

No. On 2026-11-28:
- **carloanscanada.com** homepage: "Find out what you qualify for using a soft credit check — the kind that does not affect your credit score."
- **automobileendirect.com/en/financing:** "Evaluate your credit for free without affecting your score…"
- **Clutch** (clutch.ca FAQ) says its pre-approval tool is a soft check; **Canada Drives** pre-approvals are described as soft checks by Loans Canada.
- No soft-check wording found on carloans.ca, automallloans.ca or 401auto.ca homepages.

What is still distinctive: none of the five ad competitors puts the soft check in its **ads**, and none explains it as clearly or as often on the application page. easyAuto can own the message in search ads, but must not claim to be the only one in Canada (that would be false and a misleading-advertising risk under the Competition Act).
