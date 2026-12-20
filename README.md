# HuntCast

Hunt-area forecast for iPhone: temperature, wind direction (compass + degrees) and speed, sunrise, sunset, and legal shooting light for saved hunting spots.

Open the GitHub Pages link in Safari, tap Share, then **Add to Home Screen**.

- Weather: [Open-Meteo](https://open-meteo.com) (free, no key)
- ZIP lookup: [Zippopotam.us](https://zippopotam.us)
- Areas are saved on each phone. Tap Reorder to change the order of the cards; the order is saved too.
- Each area has its own favored settings: wind directions, max wind speed and temperature range. Use Duplicate to make a separate entry for each blind or stand. The area list shows a badge for each favored day in the 7-day forecast, with the matching hours for the first three days (later days are outlined because they are less certain), and the 48-hour table marks them. Only hours with legal light left count.
- Legal light comes from the official 2026-27 Michigan DNR deer table and Montana FWP Zone 4 table when an area has a zone set (September to January). Other areas and dates are marked as estimates. Update `TABLES` in index.html each season. Always confirm with current state regulations.
- The version number is at the bottom of the page, and Refresh loads a newer version if there is one. Add 1 to `VERSION` in index.html every time the app is published, or phones will not see the update.
