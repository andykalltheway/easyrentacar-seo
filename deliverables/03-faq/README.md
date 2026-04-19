# A3 — FAQ Page + Schema

Two pieces here:

1. **`faq-page-copy.md`** — copy for a new FAQ page. Create the page in WordPress at `/car-hire-faq/` (Pages → Add New) and paste the markdown content. Use the H1, intro, and Q/A structure exactly.
2. **`FAQPage-schema.json`** — JSON-LD structured data. In Rank Math → Schema tab on the FAQ page → Add Schema → Custom Schema → paste the full JSON.

**Verify before publishing:**
- [ ] Confirm the 21 year / 12-month licence requirement matches your actual policy
- [ ] Confirm bond amount "$300" is current (adjust if different)
- [ ] Confirm the late-return fee policy
- [ ] Confirm the 24-hour free cancellation window

If any of those differ, just edit the Q&A text and the same Q&A text in the JSON to match — keep them identical.

**Validation:** after publishing, test at [Google Rich Results Test](https://search.google.com/test/rich-results).
