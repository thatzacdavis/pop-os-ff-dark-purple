# Pop!_OS Dark Purple for Firefox

A Firefox theme inspired by [Pop!_OS](https://system76.com/pop/).

## Try it in Firefox

1. Open `about:debugging#/runtime/this-firefox` in desktop Firefox.
2. Click **Load Temporary Add-on…** and choose `pop-os-dark-purple.xpi` (or `manifest.json` to try the source directly).
3. If it does not activate automatically, open `about:addons` → **Themes** and enable **Pop!_OS Dark Purple**.

The locally built XPI is unsigned. Temporary installation lasts until Firefox restarts. A permanent installation on standard Firefox is not yet available.

Based on [Pop!_OS Black (+ Teal)](https://addons.mozilla.org/en-US/firefox/addon/pop-black/) which is based on [Pop!_OS GTK Theme](https://github.com/pop-os/gtk-theme).

## Rebuild

From this directory, run `zip -j pop-os-dark-purple.xpi manifest.json`.
