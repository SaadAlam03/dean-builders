# Dean Builders LLC website

Website for Dean Builders LLC, a licensed and insured general contractor serving Philadelphia and the surrounding area.

## Open the site

The whole site is one file: `index.html`. Double-click it to open it in any web browser. You need an internet connection for the fonts to load.

## Still to fill in

Placeholders show on the page with a dashed orange underline.

- [ ] **Email address.** In `index.html`, search for `CONTACT_EMAIL` and replace `willaddlater@gmail.com` with the real address. Also replace it in the two places it appears on the page (contact section and footer). Until then, the estimate form asks people to call instead.
- [ ] **PA HIC number.** Search for `PA000000` (it appears twice) and replace it.
- [ ] **Project photos.** Search for `PHOTO SPOT`. Each spot has instructions for swapping the line drawing for a real photo:
  - Crew photo (about section)
  - Kitchen before and after
  - Bathroom before and after
  - Basement framing and drywall before and after
- [ ] **Project locations.** Replace `Neighborhood, PA` under each project with the real town.
- [ ] **Insurance type.** The credentials section says "General liability". Confirm or change it.

## Photos

Put photos in a folder named `photos` next to `index.html`, then point each photo spot to it, for example:

```html
<img src="photos/kitchen-before.jpg" alt="Kitchen before the remodel">
```

For before and after pairs, take both photos from the same spot so the slider lines up.

## Colours and fonts

| Use | Value |
|---|---|
| Navy (from the logo) | `#061934` |
| Gold-orange (from the logo) | `#da9c2d` |
| Headings | Zilla Slab |
| Body text | Public Sans |
