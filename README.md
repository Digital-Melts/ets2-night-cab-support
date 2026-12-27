# Night Cab ETS2 support

Support for all four **Digital Melts** Night Cab products for Euro Truck Simulator 2:

| Product | Contents | Status |
| --- | --- | --- |
| Night Cab ETS2 Profile Starter | 12 controls / 2 pages, matching 24-design manual artwork set | Free; unreleased candidate |
| Night Cab ETS2 Profile — Complete | 44 controls / 8 pages, matching 96-design manual artwork set | Unreleased candidate |
| Night Cab ETS2 Icons Starter | 24 designs / 72 neutral, off and on entries | Free; unreleased candidate |
| Night Cab ETS2 Icons — Complete | 96 designs / 288 neutral, off and on entries | Unreleased candidate |

[Get help or report a problem](https://github.com/Digital-Melts/ets2-night-cab-support/issues/new/choose) · [Browse issues](https://github.com/Digital-Melts/ets2-night-cab-support/issues) · [Setup guide](docs/setup.md) · [Known issues and testing scope](KNOWN-ISSUES.md)

## Pick the right installation method

**Profiles:** extract the product ZIP, then open its `.streamDeckProfile` in Stream Deck or use the app's profile Import command. Import as a separate profile to preserve your existing layout. These profiles were built for **Windows / Stream Deck MK.2 (15 keys), model 20GBA9901**. They include the icons required by their configured keys. Read the supplied setup and key-assignment guides; some controls require manual assignment inside ETS2.

**Native icon packs:** open the `.streamDeckIconPack`, confirm Install, then open Stream Deck Icon Library from an action's icon menu. Search for `wipers` or `parking brake`, choose an icon and assign it to your own action. Entries are static 144px PNGs. The icon-only products do not include configured actions.

**Optional manual artwork ZIPs included with profiles:** extract the artwork and use **Set from file** on your own keys. These ZIPs contain PNGs and editable SVGs; they do not install into Icon Library. No separate icon purchase is required for the supplied profile artwork.

## Testing status

The companion profiles passed 34 offline simulation tests and 182 subtests, plus fresh-import and embedded-artwork checks in Stream Deck 8.0.0.24582. The native icon editions passed installation, representative Icon Library searches and exact installed-file checks in that app version.

**In-game and physical testing remain pending for all four current candidates.** Simulation is not an ETS2 emulator and does not prove game or hardware behavior. These are unreleased candidates, not announced Marketplace releases.

Neutral/off/on artwork is selectable imagery, not a live vehicle-state indicator. No live state integration is included.

## Getting help

Choose a support form and identify the product, edition, version, operating system, device and Stream Deck app version. For profile questions, include the page, control name and any changed game bindings. For artwork questions, include the icon name and neutral/off/on variant.

GitHub Issues are public. Do not upload receipts, account details, credentials, serial numbers, full profiles, paid icons or product packages. Crop screenshots to the relevant error or control. GitHub sign-in is required to open an issue; existing documentation and issues can be read publicly.

For purchases, accounts, payments or refunds, use [Elgato support](https://help.elgato.com/). See [SUPPORT.md](SUPPORT.md) for support scope.

This repository contains support documentation only. It does not distribute product files or grant a license to them. Packaging revision 0.1.1 includes the owner-approved usage terms and shared support information. The profiles retain their authentic 0.1.0 inner exports; the icon packs are version 0.1.1. All four remain unreleased candidates, with in-game and physical testing pending.

Night Cab is an independent Digital Melts product, not affiliated with or endorsed by SCS Software or Elgato. AI assisted artwork, configuration, code, copy and preview production. Names identify intended use; the game, hardware and third-party software are not included.
