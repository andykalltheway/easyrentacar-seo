# Easy Rent A Car — SEO Audit & Deliverables

**Audit date:** 19 April 2026
**Audited by:** Claude (Claude Code harness)
**Site:** https://easyrentacar.com.au

## What's in this repo

This repo contains the full SEO audit output for easyrentacar.com.au plus **paste-ready deliverables** — new page copy, schema, meta tags, content calendars, and Google Business Profile posts.

## Folder guide

| Folder | Contents | Who does what |
|---|---|---|
| `deliverables/01-meta-tags/` | Title tags + meta descriptions for 8 key pages | Claude wrote · User pastes into Rank Math |
| `deliverables/02-schema/` | LocalBusiness / AutoRental JSON-LD schema | Claude wrote · User pastes into Rank Math Schema tab |
| `deliverables/03-faq/` | FAQ page copy + FAQ schema | Claude wrote · User creates new page & pastes |
| `deliverables/04-perth-airport/` | Perth Airport car hire landing page (money page) | Claude wrote · User creates new page & pastes |
| `deliverables/05-suburb-pages/` | 4 suburb landing pages (CBD, Fremantle, Joondalup, Scarborough) | Claude wrote · User creates new pages & pastes |
| `deliverables/06-blog-outlines/` | 6 blog post outlines ready to ship | Claude wrote · User chooses which to publish next |
| `deliverables/07-pricing-page/` | Pricing page copy with rates table | Claude wrote · User edits numbers & pastes |
| `deliverables/08-google-business-profile/` | 8-week GBP post calendar (16 posts) | Claude wrote · User posts weekly |
| `deliverables/09-content-calendar/` | 3-month (12-week) SEO roadmap | Claude wrote · User follows |
| `deliverables/10-paste-instructions/` | Step-by-step order of operations + notes | Claude wrote · User reads first |

## Start here

👉 Read `deliverables/10-paste-instructions/01-order-of-operations.md` first. It walks you through every step in order.

## Critical finding — read this first

Your XML sitemap returns **HTTP 404**, even though your `robots.txt` tells Google to find it at `/sitemap_index.xml`. This is the single biggest issue on the site and is **blocking or slowing indexation**.

**Fix in 5 minutes:** WordPress → Rank Math → Sitemap Settings → toggle Enable → Save. Then visit `/sitemap_index.xml` to confirm it loads. Then submit to Google Search Console.

## What Claude did today

1. ✅ Audited the site (on-page, technical, competitors)
2. ✅ Wrote new title tags & meta descriptions for 8 pages
3. ✅ Drafted a proper LocalBusiness / AutoRental schema
4. ✅ Drafted a 12-question FAQ page + FAQ schema
5. ✅ Wrote a full Perth Airport car hire landing page
6. ✅ Wrote 4 suburb landing pages
7. ✅ Wrote 6 blog post outlines
8. ✅ Wrote a pricing page with rates table
9. ✅ Wrote 16 Google Business Profile posts (8 weeks)
10. ✅ Wrote a 3-month content calendar
11. ✅ Drafted paste instructions + keyword cannibalisation fix + H1 note + redirect audit
12. ✅ Set up this git repo so every change is version-controlled

## What Claude did NOT do (and why)

- **Did not change any page layouts, headers, or footers** (per user instruction)
- Did not push changes directly to WordPress (no WP REST API MCP connected — can be set up later)
- Did not pull Ahrefs/Semrush keyword data (MCP not yet authenticated — can be set up later)
- Did not claim Google Business Profile (requires real business verification)
- Did not set pricing strategy (business decision)

## What the user needs to do next

1. **Today (30 min):** Fix sitemap + submit to GSC + run PageSpeed test (see `10-paste-instructions/01-order-of-operations.md`)
2. **This week:** Paste new meta tags, schema, and publish Perth Airport + FAQ pages
3. **Ongoing:** Follow the 3-month content calendar

## Git

This folder is a git repo. Every deliverable is committed with a descriptive message. Use `git log` to see history, `git diff` to see any future changes. No remote set up — add one with `git remote add origin <your-github-url>` if you want to push to GitHub.

## Questions?

Start a new Claude session and say:
- `"SEO — draft blog post 1"` → I write the full pricing-guide post
- `"SEO — next 2 suburb pages"` → I write Cottesloe and Subiaco
- `"SEO — re-audit"` → I re-run the full audit to measure progress
- `"SEO — connect Ahrefs"` → I authenticate the Ahrefs MCP for real keyword data
