# OUTPOST: PIXEL QUEST  (RIXOP Games)
A complete 2D pixel-art platformer in plain HTML/CSS/JS + Canvas. No dependencies, no image/audio files: all art and music are generated procedurally at runtime.

## Run
Serve this folder and open index.html (e.g. `python3 -m http.server 8123`, then http://localhost:8123). Works offline after first load (PWA service worker). Best in landscape; installable on Android via "Add to Home screen".

## Controls
- Keyboard: A/D or arrows move, Space/W/Up/Z jump (press again in air for double jump), J/X/F/Enter attack, P/Esc pause. Gamepad supported.
- Touch: on-screen left/right, jump and attack buttons.

## Content
9 maps / 120 levels: Green Forest 5, Snow Kingdom 10, Desert Land 15, Lava Kingdom 15, Sky Islands 15, Dark Castle 15, plus new Crystal Caves, Haunted Swamp and Sunset Ruins (15 each). Every 5th level is a boss fight (later ones are tougher). 4 difficulties, 4 heroes, 6 skins, 6 swords, power-ups, store (coins only), 16 achievements, settings (volumes, quality, language en/es/fr/hi, controls, reset, fullscreen), local save.

## Creator links
Instagram: @ritikk_kushwahaaa, @_.rixscoss._ . YouTube: @rixop-47 (links on the home screen).

## Structure
js/core (save, achievements) · data (worlds, items, i18n) · font · art/art2 (sprites, tiles, backgrounds) · audio · input · level (generator) · entities (enemies, bosses) · game (engine) · menu · ui · main
