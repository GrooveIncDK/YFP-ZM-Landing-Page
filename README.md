# YFP-ZM-Landing-Page

Zambian landing page for YourFootprint, **www.yourfootprint.zm** (set in `CNAME`). It links to the Zambian CO2e tool and to the international site, `www.yourfootprint.uk`.

## Structure

Static site with no build step.

- `index.html`: the landing page, with its layout styles and script inside the file
- `style.css`: base stylesheet, identical in all four country repos
- `assets/translations.js`: the text in every language
- `assets/`: images, icons and flags

## Languages

Ten languages: English, Danish, Swedish, Dutch, Urdu, Hindi, Swahili, Luganda, Bemba and Hausa. English is the default (`DEFAULT_LANG` in `index.html`). Text changes are made in `translations.js`. Luganda, Bemba and Hausa are marked `needsReview` and should be checked by a native speaker.

## The four country sites

`YFP-UK-Landing-Page`, `YFP-DK-Landing-Page`, `YFP-UG-Landing-Page` and `YFP-ZM-Landing-Page` share one template but are separate repos. A change to the shared design has to be made in each. Names of ministries, authorities and official roles are checked for each country, in English too, and are not copied from one site to another.

## Run locally

There is no build step. From the repo folder:

```
python -m http.server 8000
```

Then open `http://localhost:8000`.
