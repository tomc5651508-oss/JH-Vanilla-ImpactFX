Pingu's Impact FX 2.6.59 - vanilla
For stock IL-2 Great Battles, game build 20261204 (9 Dec 2026). Jungle Hawks has Impact FX built in: do not use this pack with Jungle Hawks.

Install
- JH-Installer puts this folder in MODS. Enable it in JSGME.
- With 'Pingus Better BoX AI 2 - vanilla' too: enable both packs, then enable 'Pingu's vanilla AI + FX - loader list' last. Its gbml.ini lists both plugins.

Contents
- bin/game/gbml/impactfx.dll: Impact FX 2.6.59 (the DLL reports 2.6.57 in its log).
- bin/game/gbml/impactfx.ini: settings. Test switches laminar_test and scorch_test are 0.
- bin/game/winmm.dll, GBML.dll, gbml.ini: GB Mod Loader 1.6.0 by Dusty.
- data/graphics/effects (pifx, air, arm, surf) and data/graphics/textures (particles, decals): the effect files.
- data/luascripts/hookargs.txt: the stock hook list plus the Impact FX effect entries 58340-58353.

Changes in 2.6.59
- Radial, cowl and inline engine fire, exhaust heat haze and the engine failure smoke trail aft along the aircraft.
- Engine, fuel and burning-aircraft smoke lasts about 2.5 times as long, with the same calculated particle count.
- Close engine flames are drawn to 400 m (was 105 m) and fade out between 250 m and 400 m.

Changes in 2.6.58
- Denser radial engine fire and cowl flame ring (Astra effects); heat haze behind radial engines kept.

Changes in 2.6.56
- Fire smoke at speed: one continuous trail instead of a chain of separate puffs.
- Sparks: fewer and smaller, at the flame/smoke edge around the engine fire.
- Close-flame distance check uses the real camera position.

Changes since 2.5.1
- Engine fire: flame ring at the cowling of radial engines, inline and underside engine flames, exhaust heat haze.
- Fuel and oil leaks: merged wakes that follow the airflow over the aircraft.
- Fuel fire: dense smoke with a flame sheet at the wing leading edge.
- Effect positions (engine, exhaust, wing tank, scorch surfaces) come from the stock aircraft models.
- Fire chance: fire_chance_pct=50 (0.5 x the 2.5.1 chance). Film particle speed: laminar_speed_pct=100.

Test status
- Offline plugin host on game build 20261204: the plugin installs (init 0).
- Not flown.
