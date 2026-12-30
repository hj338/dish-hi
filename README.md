# DishTV Hindi EPG

Separate GitHub Pages project for DishTV Hindi.

Output: `dist/epg.xml.gz` and `dist/epg.xml`.

Target URL after repository Pages deployment:
`https://hj338.github.io/dish-hi/epg.xml.gz`

- Workflow checks daily and runs only when 48 hours have passed since the last successful build.
- Requests up to 7 days from the configured source.
- Failed fetches/XML validation stop deployment, preserving the last published version.
- Enable GitHub Pages with **Build and deployment → Source: GitHub Actions**.
- Run **Actions → Build DishTV Hindi EPG → Run workflow** once.

Source caveats:
- DishTV schedule data in this V13 collector currently comes from `epg.mysmartstick.com`; DishTV sign-in/channel catalogue are from DishTV endpoints.
- Samsung TV Plus currently uses the published feed `i.mjh.nz`, not a verified Samsung first-party schedule API.
- Airtel Hindi is deliberately guarded and will not publish mislabeled English data. The V13 Airtel collector does not expose a verified Hindi schedule field yet.
