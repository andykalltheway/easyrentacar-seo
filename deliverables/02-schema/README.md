# A2 — LocalBusiness / AutoRental Schema

**How to apply in Rank Math:**

1. Log in to WordPress → edit the **Homepage** (Pages → Home → Edit).
2. Scroll down to the **Rank Math SEO** box → click the **Schema** tab.
3. Click **Schema Generator** → **Add Schema** → **Custom Schema**.
4. Paste the contents of `LocalBusiness-AutoRental.json` into the raw JSON field.
5. Save.

**Before you paste — please verify and adjust:**

- [ ] `telephone`: confirmed `+61861858222` (from your site footer)
- [ ] `email`: confirmed `booking@easyrentacar.com.au`
- [ ] `address`: confirmed `5/17 Halley Road, Balcatta WA 6021`
- [ ] `openingHours`: set to Mon–Fri 08:30–16:30, Sat/Sun by appointment. **Update if wrong.**
- [ ] `geo.latitude / longitude`: approximate for Balcatta — replace with exact coords from your Google Business Profile for accuracy.
- [ ] `aggregateRating`: placeholder 4.8/50 reviews. **Replace with your real Google Business Profile rating once live**, or remove the `aggregateRating` block entirely until you have verified reviews. **Fake review data = Google penalty.**
- [ ] `sameAs`: update the Facebook/Instagram URLs to your real profiles, or delete lines that don't exist.
- [ ] `makesOffer.price`: `$35.00/day` — update if your starting price changes.

**Testing:** after publishing, paste the homepage URL into [Google's Rich Results Test](https://search.google.com/test/rich-results) to confirm the schema validates with no errors.

---

## Why this matters

Your current schema only identifies you as an `AutoRental` with name + logo. This expanded version adds:
- Precise business address + map link → powers Google Business panel
- Opening hours that match reality (your current schema is wrong)
- Pricing signal → helps Google show "from $35" in SERPs
- aggregateRating → ⭐ star snippet in search
- areaServed → helps you rank for suburb queries
- makesOffer → gives Google a structured view of your services
