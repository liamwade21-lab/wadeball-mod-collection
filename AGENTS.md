# Wadeball's Mod Collection

Read PROGRESS.md first. This is a static site. There is no build step.

* Update listings in `data/mods.js`. The home page and `mod.html?id=<id>` share that data.
* Check syntax with `node --check data/mods.js` and `node --check js/site.js`.
* Preview from this folder with `python -m http.server 8642 --bind 127.0.0.1`.
  Check both the home card and the detail page. Reload without cache after an edit.
* For Sandbox Engine, publish the Windows ZIP on the Sandbox-Engine GitHub Releases page first.
  Verify the download and its checksum. Update the version, local date, link, filename,
  size in MiB shown as MB, and newest changelog entry. Keep the ZIP out of this repository.
* Keep feature counts in multiples of three. Keep unofficial project notices and credits.
  The bundled browser games are generated elsewhere. Preserve their files and line endings.
* Push to `main` only when asked. It publishes the site on GitHub Pages.
  Verify the public listing and download at
  https://liamwade21-lab.github.io/wadeball-mod-collection/ after deployment.
