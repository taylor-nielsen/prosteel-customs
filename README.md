# ProSteel Customs: new website (hand-off)

`index.html` plus `images/logo.jpg`. No build step. Upload both to any web host, keeping the `images` folder (or replace the WordPress home page). It also works on GitHub Pages: in the repo, Settings > Pages > deploy from the `main` branch.

## Before going live
1. **Quote form:** create a free form endpoint (for example Formspree) and paste its URL into `FORM_ENDPOINT` near the top of `index.html`. Until then, the form falls back to opening an email to prosteelcustoms@gmail.com.
2. **Highway Trailer Parts link:** set `HTP_URL` near the top. It points to highwaytrailerparts.com, which currently shows a "Launching Soon" page; confirm this is the right address.
3. **Brands and categories:** the list comes from the current Parts page (Fastway, RAM Trailer Products, Taskmaster Components, Interstate Batteries; braking, suspension, lighting, couplers, wheel assemblies). Add any other brands HTP carries.
4. **Reviews:** the cards are short summaries of the real Google reviews on the current site. Replace them with each customer's exact wording.
5. **Photos:** the gallery loads the existing portfolio photos from prosteelcustoms.com. If the site moves to a new host, copy those images over and update the `base` path in the script.
6. **Hero photo:** the top banner loads their shop photo from prosteelcustoms.com. Swap in a better team or shop photo if they have one.

## What's built in
- Click-to-call in the header and a sticky call bar on phones
- Quote form with trailer type, service, make/model and VIN
- Reviews, "since 2016", hours and address as trust signals
- Google business data (schema.org) for local search
