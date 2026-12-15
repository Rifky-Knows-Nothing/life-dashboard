# Today — personal life dashboard

A phone web app (PWA). Open it and it finds where you are, then shows:

- **Leave now**: for up to 5 saved places (home, work, mosque…), when to leave, which bus/tram/train, and when you arrive. It suggests walking when that's faster (Transitous journey planner)
- **Weather**: now, plus an hourly strip (Open-Meteo)
- **Rain radar**: 5-minute rain forecast for the next 2 hours in Belgium and the Netherlands (Buienradar), with Open-Meteo elsewhere
- **Prayer times**: the next prayer with a countdown and the Hijri date (AlAdhan). Ramadan mode with suhoor and iftar countdowns, a Jumu'ah reminder on Fridays, and Eid greetings
- **Bus, tram & metro**: the nearest stops with live departures and service alerts (Transitous, worldwide)
- **Trains**: the nearest station's departures with platforms (iRail in Belgium, Transitous elsewhere), plus current NMBS disruptions and planned works near you
- **Shared bikes**: the nearest stations with bikes and free docks (CityBikes: Velo, Villo, Vélib' and more)
- **Air & pollen**: European air quality index, PM2.5, and today's pollen peak by type (CAMS via Open-Meteo)

No API keys and no backend. It is three static files plus icons.

## Put it on your phone
1. Host the folder on HTTPS (location needs HTTPS), e.g. GitHub Pages: Settings → Pages → deploy from `main`.
2. Open the URL on your phone.
   - iPhone: Safari → Share → Add to Home Screen.
   - Android: Chrome → ⋮ → Install app.
3. Allow location when asked.

Live data refreshes every 60 seconds while the app is open, and the app finds your location again when you come back to it.
