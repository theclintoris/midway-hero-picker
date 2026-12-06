# Midway Hero Picker

[Open the app](https://theclintoris.github.io/midway-hero-picker/) · [Download the one-file app](https://github.com/theclintoris/midway-hero-picker/releases/latest/download/midway-hero-picker.html)

Pick a hero in Dota 2’s Midway of Madness to see their Antiques, regular item pool, Souvenirs, and Augments. The app highlights recipe paths, shared limited-time shop offers, and the upcoming Wave 2 roster. Use **Copy link** on the website to share the selected hero and tab.

## Run Builder

Enter your six equipped slots and the current shop offers. Add the socket count, attached Augments, their rarities, and the actual gold price if the offer is discounted. The builder ranks offers separately for single-target and total pack DPS, shows which slot to use, and stores each hero’s setup in your browser.

The DPS scores are estimates based on the enemy defenses, hero level, enabled abilities, and supported item effects. Tune the damage inputs or add a custom source for unmodeled spells and Souvenirs. The reference tabs have a **Details / Icons** switch. Select any icon to read its explanation.

## Open locally

Double-click the downloaded `.html` file or open `index.html` from this repository in a modern browser. The catalog and filters work offline. Artwork and linked tooltips load over the internet. There is no installation, login, or build step.

## Data and artwork

The app is a 7.42a snapshot. Hero pools and item offer lists come from [Valve’s Dota 2 game files](https://github.com/SteamTracking/GameTracking-Dota2/tree/master/game/dota/pak01_dir/scripts), mirrored by SteamTracking. [MidwayMadness.org](https://midwaymadness.org/) supplies the supplemental recipe and tooltip reference data. Hero and item art is served from Valve’s CDN. Shop rolls and encounter conditions affect in-run availability.
