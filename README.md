# Flight Search

**A flight search page in plain HTML, CSS and JavaScript:** type two cities, pick your dates and compare offers. No framework and no build step.

![JavaScript](https://img.shields.io/badge/JavaScript-no%20framework-F7DF1E?logo=javascript&logoColor=black)
![Status: needs a new data source](https://img.shields.io/badge/status-needs%20a%20new%20data%20source-f0ad4e)

> [!IMPORTANT]
> **Live search no longer works.** The page used Amadeus's self-service API, which was switched off in July 2026. The interface still opens, but a search returns an error until another provider is connected.

## Features

- City suggestions while you type
- One-way and round trips, with dates that can't run backwards
- Sort by price, or show direct flights only
- A details window with every leg, stop and airline
- Works on phones and desktops

## Open it

```bash
git clone https://github.com/Baraa-Rj/Flights-Detector
```

Open `index.html` in a browser.

## Connecting another provider

All network code is in two functions in [`app.js`](app.js): `getAccessToken()` and `fetchFlightOffers()`. Replace those and the rest of the page keeps working, as long as the results have the same shape.

Keep the provider's key on a small server of your own. Anything placed in `app.js` can be read by every visitor.

| File | Contents |
|---|---|
| `index.html` | Page structure |
| `styles.css` | Layout and responsive rules |
| `app.js` | Validation, search, sorting, filtering and rendering |
