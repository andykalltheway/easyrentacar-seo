# Paste Instructions — Order of Operations

Do the steps in this order. Don't skip around — some later steps depend on earlier ones.

---

## Day 1 (30 minutes) — Fix the foundation

### 1. Fix the broken sitemap (5 min) — **HIGHEST IMPACT FIX**
1. Log in to WordPress admin
2. Left menu → **Rank Math SEO → Sitemap Settings**
3. Make sure "**Enable Sitemap**" is ON
4. Save
5. Open `https://easyrentacar.com.au/sitemap_index.xml` in a new tab — you should see an XML sitemap, not a 404

### 2. Submit the sitemap to Google Search Console (10 min)
1. Go to https://search.google.com/search-console
2. Add the property `easyrentacar.com.au` (verify via DNS or GA — GA is easiest since you already have GA4)
3. Left menu → **Sitemaps** → paste `https://easyrentacar.com.au/sitemap_index.xml` → Submit
4. Repeat at https://www.bing.com/webmasters

### 3. Run PageSpeed Insights test (5 min)
1. Go to https://pagespeed.web.dev
2. Paste `https://easyrentacar.com.au`
3. Wait for the report to load
4. Screenshot the Mobile + Desktop scores, or copy the URL and send it to me — I'll translate to concrete fixes

### 4. Correct opening hours in About page (5 min)
- Your About page says Mon–Fri 8:30–16:30, weekends by appointment
- Your current schema says 7-day 09:00–17:00
- Fix the About page text OR fix the schema — but they must match

---

## Day 2 (45 minutes) — Apply new meta tags (A1)

Open `/deliverables/01-meta-tags/README.md` and paste the new titles + descriptions into Rank Math for each of the 7 pages listed.

For each page:
1. Edit the page in WordPress
2. Scroll to Rank Math SEO box
3. Click "Edit Snippet"
4. Paste the new Title
5. Paste the new Description
6. Click Update

---

## Day 3 (30 minutes) — Paste LocalBusiness schema (A2)

Follow `/deliverables/02-schema/README.md` exactly. **Before pasting**, verify the telephone, address, hours, price, and remove the `aggregateRating` block if you don't yet have 20+ verified Google reviews. Fake review data = Google penalty.

---

## Day 4 (60 minutes) — Publish Perth Airport landing page (A4)

Follow `/deliverables/04-perth-airport/README.md`.

---

## Day 5 (45 minutes) — Publish FAQ page + schema (A3)

Follow `/deliverables/03-faq/README.md`.

---

## Day 6–7 (90 minutes total) — Publish pricing page + first 2 suburb pages

- `/deliverables/07-pricing-page/` — paste the pricing page (adjust prices first!)
- `/deliverables/05-suburb-pages/01-perth-cbd.md`
- `/deliverables/05-suburb-pages/02-fremantle.md`

---

## Week 2 onward — Follow the 3-month content calendar

`/deliverables/09-content-calendar/3-month-content-calendar.md` has the full 12-week schedule. Stick to 2–3 tasks per week and you'll ship everything in order.

---

## When you need me again

Say any of these in a new Claude session:

- **"Draft blog post 1"** (or 2, 3, etc.) — I write the full post
- **"Write Cottesloe suburb page"** — more suburb content
- **"Re-run the SEO audit"** — compare progress
- **"Help me write a Google review response"**
- **"Connect Ahrefs"** — I'll authenticate the MCP and pull real keyword data
