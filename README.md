# Apna Food Point website (v1)

A one-page website for Apna Food Point, Ferozwala Road, Gujranwala.
Plain HTML + CSS. No build step, no frameworks. Total size about 30 KB before photos.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page. All text, prices, hours and links are here. |
| `styles.css` | Colours and layout. Colours are at the top under `:root`. |
| `images/` | Photo slots + placeholder favicon. See `images/README.md` for what to shoot. |

## Preview on your computer

Double-click `index.html`. It opens in your browser. That's it.
(The Google map needs internet to show.)

To check the phone view: in Chrome press `F12`, then `Ctrl+Shift+M`, pick a phone size.

## How to edit (no coding)

Open `index.html` in Notepad (or VS Code). Press `Ctrl+F` and search for these tags. Each one has a comment telling you what to change.

| Search for | What to change |
|---|---|
| `EDIT-PRICE` | 4 prices. Change `Rs ___` to e.g. `Rs 450`. |
| `EDIT-HOURS` | Opening hours table. Replace `__:__` with real times. |
| `EDIT-LANDMARK` | "Landmark: to be added" in the Location section. |
| `EDIT-DELIVERY` | "Delivery areas: to be confirmed". |
| `EDIT-FACEBOOK` | Facebook page link in the footer. |
| `EDIT-REVIEW` | "Leave us a Google review" link in the footer. |
| `EDIT-DOMAIN` | `https://YOUR-DOMAIN.example` (canonical, og:url, og:image, twitter:image, and `url` / `@id` / `hasMenu` in the schema block). |
| `EDIT-PHOTO` | Swap each photo placeholder for a real `<img>` (line ready in the comment). |

After filling something in, remove `class="ph"` (or just the word `ph`) from that element. That removes the dashed orange "placeholder" box.

**Keep name, address and phone exactly the same** as on Google and Facebook:
`Apna Food Point` / `Ferozwala Road, Gujranwala` / `0346-4228442`.

### When real hours are known: add them to Google's data too

In the `<script type="application/ld+json">` block in `<head>`, add this after `"acceptsReservations": false` (put a comma after `false`). Example only, use your real times, 24-hour format:

```json
"openingHoursSpecification": [{
  "@type": "OpeningHoursSpecification",
  "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"],
  "opens": "12:00",
  "closes": "23:59"
}]
```

Also add `"sameAs": ["https://www.facebook.com/YOUR-PAGE"]` once the Facebook link is known, and `"image": "https://YOUR-DOMAIN.example/images/shopfront.jpg"` once photos exist.

**Never add star ratings or reviews to the schema by hand.** Google treats self-written review markup as spam.

## Still placeholder (owner must supply)

- [ ] Prices for Shawarma, Zinger Burger, Shami Burger, Fries
- [ ] Opening hours (7 days)
- [ ] Nearby landmark
- [ ] Delivery areas
- [ ] Logo (favicon is a placeholder "A")
- [ ] Food photos + share image (`images/README.md`)
- [ ] Facebook page URL
- [ ] Google review link (Business Profile > Ask for reviews)
- [ ] Website domain (after hosting is chosen)
- [ ] Optional: confirm what goes in each item (e.g. chicken shawarma?) so the descriptions can be more specific

## Free hosting options

| Option | Notes |
|---|---|
| **Firebase Hosting (recommended)** | Free tier, fast in Pakistan via Google CDN, free HTTPS, `yourname.web.app` address or connect your own domain. |
| Netlify | Drag-and-drop the `website` folder at app.netlify.com/drop. Free HTTPS. |
| GitHub Pages | Free, needs a GitHub account and a public repo. |

Nothing has been deployed yet. Deploy only after the placeholders above are filled.

## After it goes live

1. Put the website link in Google Business Profile (Website field) and on the Facebook page.
2. Replace every `YOUR-DOMAIN.example` with the real address.
3. Test the schema at https://search.google.com/test/rich-results
4. Add the site to Google Search Console (free) and submit the homepage.
5. Optional: add `robots.txt` and `sitemap.xml` (one URL) once the domain is known.
