# Weather

A one-page weather site that paints the sky for every hour of the next two weeks. It opens on Cape Town and works for any place in the world.

## What it shows

- Your chosen areas side by side, for any day this week
- The day's sky from midnight to midnight, with temperature, rain, wind, gusts and UV for each hour
- Surfing and kitesurfing conditions at Strand Beach for the next seven days
- Beach cams for Strand, Gordon's Bay, Muizenberg, Bloubergstrand, Camps Bay and Hermanus
- A 14-day forecast
- The best hours of the week for a braai, washing, a run, the beach, painting outside, pouring concrete, flying a kite or stargazing
- A map with wind, rain, temperature and cloud for the next 48 hours, plus recent rain radar
- Waves, tides, air quality, sun times and moon phase
- How closely three forecast models agree, and how today compares with the past ten years

## Running it

Everything is in `index.html`. There is nothing to install and no API key.

To publish it with GitHub Pages, go to Settings, then Pages, choose "Deploy from a branch", pick `main` and `/ (root)`, and save.

## Changing it

- Areas: add or remove them on the page (kept in that browser), or edit the `AREAS` list in `index.html` to change what every new visitor sees
- Opening town: edit the `HOME` line near the top of the script in `index.html`
- Surf and kite: edit the `BEACH` settings in `index.html` to change the beach or the swell and wind limits
- Beach cams: edit the `CAMS` list in `index.html`. Streams sometimes get a new address, and the old one then stops working
- Activity limits: edit the numbers in the "WHEN TO DO IT" part of the script

## Credits

- Forecast, sea, air and past weather: [Open-Meteo](https://open-meteo.com/)
- Weather radar: [RainViewer](https://www.rainviewer.com/)
- Map: [OpenStreetMap](https://www.openstreetmap.org/copyright), shown with [Leaflet](https://leafletjs.com/)
- Beach cams: they belong to their owners and are shown through YouTube and [Windy](https://www.windy.com/webcams), or linked to

The forecast and radar services are free for non-commercial use. Heads-ups on the page are worked out from the forecast and are not official weather warnings.
