# Wind

The wind where you are, drawn as lines of air drifting over a map of the land: speed, gusts and direction, with cloud shadows passing and birds riding it. Pick any place in the world or follow your location, and drag along the bottom to see the wind through tomorrow.

**Use it:** https://mgilvryallen.github.io/wind/

- Lines of air follow the wind across about 40 km of land, north up, bending where the forecast bends around hills, valleys and coasts
- Gusts sweep across as brighter, faster lines, more often the gustier it is
- Hills drawn as contours and shading, water in blue, all coloured by the sun: paper by day, warm at dusk, dark at night
- Cloud shadows drift over at the speed of the wind higher up; rain and snow blow along with it
- The big number is the wind now, with which way it comes from and what that does on the ground (the Beaufort scale)
- A line on what's coming: picking up, easing, or turning to come from somewhere else
- An amber notice when gusts reach about 46 mph, red at 58 mph or 40 mph sustained (the US weather service's levels), also when they're forecast in the next 12 hours
- Drag along the strip at the bottom to see the wind from 12 hours ago to a day and a half ahead
- Tap the map for details: gusts, wind higher up, the strongest and calmest hours ahead and a chart
- Now and then a bird crosses, riding the wind: hawks circling and drifting, geese in a V crabbing into it, crows, gulls by the water, flocks and swallows in summer, chosen for where you are and the time of year
- mph, km/h, knots or m/s
- Works offline with the last wind it loaded

## Put it on your phone

- **iPhone:** open the link in Safari, tap Share, then Add to Home Screen.
- **Android:** open the link in Chrome, tap the menu, then Install app.

## Where the numbers come from

- **Wind, gusts, clouds, rain and snow:** [Open-Meteo](https://open-meteo.com), which uses the best weather model for each place (NOAA's HRRR in the US, DWD's ICON in Europe and so on). Wind is at 10 m above the ground, on a grid of points 15 km apart.
- **The land:** Copernicus elevation data, through Open-Meteo.
- **Place names:** Open-Meteo's place search, and OpenStreetMap through [Photon](https://photon.komoot.io) for "Where I am".

No keys, no accounts, nothing stored but your places and the last wind in your browser.

## Make your own copy

1. Click **Use this template** (or fork it).
2. To start somewhere else, change `DEFAULT_PLACE` near the top of the script in `index.html`.
3. Turn on **Settings → Pages**, from the `main` branch.

Made by [M'Gilvry Allen](https://mgilvryallen.com).
