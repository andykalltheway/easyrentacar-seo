# A5 — Suburb Landing Pages

Four new pages targeting high-intent local searches. Each is ~400–600 words — enough to rank for suburb-specific queries without bloat.

## Files
1. `01-perth-cbd.md` → `/car-hire-perth-cbd/`
2. `02-fremantle.md` → `/car-hire-fremantle/`
3. `03-joondalup.md` → `/car-hire-joondalup/`
4. `04-scarborough.md` → `/car-hire-scarborough/`

## How to publish each
1. WordPress → Pages → Add New
2. Use the URL slug shown in each file
3. Set Rank Math Title + Description from the top of each file
4. Paste the markdown below the H1 into the editor
5. Apply the `LocalBusiness-AutoRental.json` schema (from `02-schema/`) on each page, **but swap the `areaServed` array** to just that suburb — shrinks the schema to be page-specific
6. Link to the new page from the matching "Areas" sub-menu item if that page already exists

## Why each suburb

- **Perth CBD** — highest search volume among suburb variations, business-traveller intent
- **Fremantle** — cruise ship + tourist inflow; port city traffic
- **Joondalup** — largest northern suburb, closest commuter density to Balcatta
- **Scarborough** — beach traffic, coastal tourism, Karrinyup shopping magnet

## Pre-publish checks
- [ ] Verify drive times are accurate (re-check in Google Maps)
- [ ] Confirm $35/day starting price is current
- [ ] Remove specific car models (Accent, Mazda 2 etc.) if not in your fleet
- [ ] Delete the "delivery to suburb" claim on any page where you don't offer delivery

## Future suburbs to add (next batch)
- Cottesloe, Subiaco, Leederville, Morley, Victoria Park, Claremont, Cannington, Midland, Rockingham, Mandurah.
