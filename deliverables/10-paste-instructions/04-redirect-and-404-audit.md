# 404 + Redirect Audit Notes

## Known 404s

These URLs were tested during the audit and returned **HTTP 404**:

- `https://easyrentacar.com.au/sitemap.xml`
- `https://easyrentacar.com.au/sitemap_index.xml` ← critical — referenced in your robots.txt
- `https://easyrentacar.com.au/wp-sitemap.xml`
- `https://easyrentacar.com.au/page-sitemap.xml`
- `https://easyrentacar.com.au/post-sitemap.xml`

**Cause:** Rank Math's sitemap module is either disabled or cached broken. Fix via:
**Rank Math → Sitemap Settings → Enable → Save → Flush permalinks (Settings → Permalinks → Save Changes without changing anything)**.

## Suggested redirects

Once you've consolidated (see `02-keyword-cannibalisation-note.md`), add these 301 redirects via **Rank Math → Redirections** (or your preferred redirect plugin):

| From | To | Type |
|---|---|---|
| /cheap-car-rental-perth/ | /car-rental-perth/ | 301 |
| /perth-car-rental-agency/ | /about-perths-car-rental-agency/ | 301 |
| /sitemap.xml | /sitemap_index.xml | 301 |

Don't apply any of those until you've decided on consolidation — ask me first if unsure.

## Test before publishing

After adding redirects:
1. Visit each "From" URL in an incognito browser
2. Confirm it lands at the "To" URL
3. Check in Google Search Console's URL Inspection that the new URL is the canonical
