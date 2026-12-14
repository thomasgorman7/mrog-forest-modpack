Twilight Frontier modpack (Minecraft 1.21.1, NeoForge) for my private server. In Prism Launcher choose Add Instance > Import and paste the release download link.

## Auto-updating setup (packwiz) — one time per player

1. In Prism, make ONE new instance: Minecraft 1.21.1 + NeoForge 21.1.268. Launch it once, then close it.
2. Download `packwiz-installer-bootstrap.jar` from https://github.com/packwiz/packwiz-installer-bootstrap/releases/latest and put it in the instance's `.minecraft` folder (Instance > Folder > Minecraft).
3. Instance > Settings > Custom commands > tick "Custom commands" and set Pre-launch command to:
   `"$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://github.com/thomasgorman7/mrog-forest-modpack/raw/main/packwiz/pack.toml`
4. Launch. Mods download/update automatically every time you press Play. Keep using this same instance forever so your minimap (xaero) data stays.

If you already have a Twilight Frontier instance, you can do steps 2-3 on it instead of making a new one (remove its old mods first if the game complains about duplicates).

## Easiest way (recommended)
Download `Twilight-Frontier-Instance-v2.zip`, drag it into Prism Launcher (or Add Instance > Import), and press Play. The first launch downloads all mods; every later launch auto-updates them. Keep using this same instance so your minimap data is kept.
