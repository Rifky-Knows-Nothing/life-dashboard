# Today — personal life dashboard

A phone web app (PWA). Open it and it finds where you are, then shows:

- **Weather**: now, a rain alert for the next few hours, and an hourly strip (Open-Meteo)
- **Prayer times**: the next prayer with a countdown, plus all of today's times (AlAdhan). You can change the method and the Asr school.
- **Bus, tram & metro**: the nearest stops with live departures and delays (Transitous, worldwide)
- **Trains**: the nearest station's departures with platforms (iRail in Belgium, Transitous elsewhere)
- **Shared bikes**: the nearest stations with bikes and free docks (CityBikes: Velo, Villo, Vélib', Santander and more)

No API keys and no backend. It is three static files plus icons.

## Put it on your phone
1. Host the folder on HTTPS (location needs HTTPS), e.g. GitHub Pages: Settings → Pages → deploy from `main`.
2. Open the URL on your phone.
   - iPhone: Safari → Share → Add to Home Screen.
   - Android: Chrome → ⋮ → Install app.
3. Allow location when asked.

Live data refreshes every 60 seconds while the app is open, and the app finds your location again when you come back to it.
