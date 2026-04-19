# H1 Heading Hierarchy Note

**You asked me not to change page layouts, so this is a note, not an edit.**

Several of your pages use multiple `<h1>` tags or style non-H1 headings to look like H1s. Google prefers **one H1 per page** describing the page's topic.

## Pages to fix in Elementor (your call — small layout tweak)

### Homepage
Currently has elements styled H1-size but only one actual `<h1>` in the HTML. That's fine. **No change needed.**

### `/car-rental-perth/`
Reported 7 heading elements looking like H1. Keep **"Perth Car Hire WA — Easy, Affordable & Flexible"** as the only H1. Convert the rest to H2:
- "Why Choose Easy Rent A Car in Perth?" → H2
- "Make a Booking" → H2 or H3
- "Frequently Asked Questions on Car Rentals in Perth" → H2
- "Our Car Hire Fleet in Perth WA" → H2
- "Car Hire Across Perth WA — All Areas Serviced" → H2
- "Car Hire Perth WA — Frequently Asked Questions" → H2 (or delete — duplicate of the FAQ one)

## How to fix in Elementor without changing layout
1. Open the page in Elementor
2. Click on the heading widget
3. In the left panel → "HTML Tag" dropdown → change from H1 to H2
4. Update / Publish

Visuals stay identical — only the semantic tag changes.

## Why this matters
- Google uses H1 as a strong ranking signal for topic
- Having multiple H1s confuses the signal
- Screen readers also use H1 to help visually-impaired users navigate — single H1 is an accessibility win

---

**I'm not touching this because you asked me not to change layouts. Flag this to whoever builds your Elementor pages.**
