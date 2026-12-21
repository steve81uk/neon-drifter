# Neon Drifter: Aurora

A one-file synthwave drifting game for phones and desktops, raced under **tonight's real aurora**.

![Drifting under a quiet green aurora](screenshot.png)

## Play

Open `index.html` from any web server (for example `python -m http.server`). Hold the left or right half of the
screen, or use the arrow keys or A and D. M mutes. Tap or press any key to start and to reboot.

## Live space weather

On load it reads the latest NOAA SWPC values from the
[Yggdrasil observatory](https://github.com/steve81uk/yggdrasil-observatory)'s hourly snapshot:

| Real value | In the game |
|---|---|
| Kp index | Aurora colour and brightness: green when quiet, magenta when active, red in a storm. Also opens the synth filter |
| Solar wind speed | Starting speed (400 km/s is normal, clamped to 0.8 to 1.6 times) |
| Bz | A southward field below -5 nT spawns traffic faster |

With no network it uses a calm sky and says so on screen.

## Sound

The soundtrack is generated live with the Web Audio API: an A minor synthwave arpeggio whose tempo follows your
speed and whose filter opens as you drift. No audio files.

## Tech

Three.js 0.160 from jsDelivr through an import map (one copy of Three.js shared by the bloom addons), Unreal bloom,
a shader for the aurora curtains. The best score is kept in localStorage.
