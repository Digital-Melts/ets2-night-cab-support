# Known issues and testing scope

All four products are currently unreleased candidates. In-game and physical testing remain pending.

## Profiles

- Target: Windows / Stream Deck MK.2, 15 keys (20GBA9901). Other models and operating systems have no supplied, verified variant.
- Starter has 12 distinct controls across Home and an inert setup reminder page. Complete has 44 distinct controls across eight pages, including an inert setup reminder page.
- 34 offline tests / 182 subtests passed across the two companion profiles. Fresh import, page configuration and embedded artwork were checked in Stream Deck 8.0.0.24582. These checks did not run ETS2 or observe physical key operation.
- Keep ETS2 in focus. Game updates, keyboard layout, equipment and existing custom bindings can change behavior.
- Complete's cruise increase, cruise decrease, cruise resume and four window controls require manual in-game bindings. Consult the exact included key-assignment guide. A profile cannot change ETS2's game settings for you.
- Hold/release behavior, equipment-dependent controls and real-game navigation/use remain unverified. Do not infer successful gameplay from simulation results.
- Setup reminder keys are inert. They are not counted as working game controls.

## Artwork and native icon packs

- Starter: 24 designs, three states each, 72 library entries. Complete: 96 designs, three states each, 288 entries.
- All native entries are static 144px PNGs. There is no animation or live vehicle-state tracking.
- Both native editions installed successfully in Stream Deck 8.0.0.24582. Representative `wipers` and `parking brake` searches returned the expected artwork. All installed files matched the tested packages.
- Neutral/off/on artwork does not establish whether a real game control is binary, active or inactive. Use neutral command icons when the game state is unknown.
- Profile products embed their required icons and include separate optional manual PNG/SVG artwork. Their manual artwork ZIPs do not install into Icon Library; a separate native icon purchase is optional.

Report problems using the support forms. Do not upload complete profiles, paid icons or product archives.
