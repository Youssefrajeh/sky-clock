# Sky clock

A full-screen standby clock for an iPad: time, calendar, prayer times, dhikr, and nature and astronomy photos that follow the time of day and the weather outside.

**Open it:** https://youssefrajeh.github.io/sky-clock/

## Put it on an iPad

1. Open the link in Safari.
2. Tap **Share > Add to Home Screen**, then open it from the new icon.
3. Set **Settings > Display & Brightness > Auto-Lock** to **Never**.
4. Tap the screen once each time you open it, so Safari allows the sound.

## How it works

- One page, `index.html`, with no build step or framework. It runs on iPadOS 13.4 and newer.
- Prayer times are calculated in the page from the sun's position.
- Weather comes from [Open-Meteo](https://open-meteo.com) for the chosen city, every 15 minutes, with no key.
- Photo sources are in `credits.txt`.
