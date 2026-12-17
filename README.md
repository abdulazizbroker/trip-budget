# Trip Budget

A single-page trip budget tracker. Any country, any currency, custom budget sections, daily rollover of unspent money, and a mint-green look.

## Put it on the internet (GitHub Pages, free)

1. Create a new public repository on GitHub, for example `trip-budget`.
2. Upload `index.html` to the repository (Add file → Upload files → Commit).
3. Go to Settings → Pages. Under "Build and deployment", choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. After a minute the site is live at `https://<your-username>.github.io/trip-budget/`.

Any static host works the same way (Netlify Drop, Cloudflare Pages, Vercel): drop in `index.html`.

## How data is stored

- The site saves trips in the browser of whoever is using it (localStorage). Each visitor gets their own private trips and nothing is shared between people.
- Trips do not sync across devices or browsers. Use the same browser on the same device for the trip, or keep a backup by copying the data before clearing the browser.
- Hosting it outside Claude means the shared, signed-in storage used in the Claude version does not apply.

## Using it

- Add a trip with a name, country, currency code (for example CNY, JPY, USD, EUR), dates, and a rate to Canadian dollars if you want C$ shown.
- Budget sections default to Food, Shopping, Transport, Excursions & fun, Accommodation, Health & pharmacy, and Buffer. Add your own in the trip's settings.
- Unspent money rolls into the next day for each section.
