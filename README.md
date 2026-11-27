# Random Picker Arena

A 3D gladiator-battle random picker (gacha). Add your fighters' names, tune their stats, and let them fight it out in the arena. The last one standing is your pick.

## Features

- Low-poly 3D night arena (Three.js) with a rotatable, zoomable camera
- Customize each fighter: name, icon, cloth color, gender, armor (with its own color), and weapon
- HP, Power, and Speed stats with trade-offs (high HP = rarer ultimates, high Power = lower HP, and more)
- Varied weapons: sword + shield, spear, bow, axe, hammer, wizard staff, dagger, trident, scythe
- Ultimate skills with a small cut-in effect at the side of the screen
- Match length from 1 to 10 minutes, with the arena shrinking near the end
- Music and sound effects generated in the browser (no audio files)
- Indonesian and English interface
- Reset button to restore everything to default

## Usage

Open `index.html` in a browser. An internet connection is required because Three.js and Google Fonts are loaded from a CDN.

Or host it with GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / `/ (root)`**.

## Tech

Plain HTML, CSS, and JavaScript, Three.js r128, and the Web Audio API.

## Credit

Built by Badmovth
