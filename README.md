# Header cards

[Kiosk Satellite](https://kiosksatellite.com) native dashboard cards for the header:

- **Power bar**: a bar with a tiered colour gradient (green up to 2333 W, yellow to 4666 W, red above), the name on the left and the value in W on the right. Settings: power sensor, full scale, red from and a binary sensor that also turns it red. Reads `sensor.main_power` by default.
- **Now playing**: the album art of a media player (46 px square, rounded) or a music note when there is no picture. Reads `media_player.shairport_sync` by default.

No code: the package is the manifest, the license and the card templates. Built for the SDK 1 `dashboard.card` capability; needs Kiosk Satellite 2026.12.3 or newer.
