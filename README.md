# The Quintessential Quintuplets: Gotopazu Story 2nd — Unofficial English Translation

**Version 1.0 · Nintendo Switch (Japanese release) · Title ID `01003EB01E898000`**

An English fan translation of *Gotoubun no Hanayome: Gotopazu Story 2nd* (五等分の花嫁 ごとぱずストーリー 2nd).

A sequel to Gotopazu Story, this game brings the second year of the original Gotopazu mobile game's stories to consoles, including 23 event stories and over 450 card illustrations.

This project is independent of MAGES., G Holdings, enish, Kodansha, Negi Haruba, and the other rights holders. You will need your own legally obtained copy of the game.

---

## Screenshots

| Japanese | English |
| --- | --- |
| ![1](images/1-title-jp.png) | ![1](images/1-title-en.png) |
| ![2](images/2-title-jp.png) | ![2](images/2-title-en.png) |
| ![3](images/3-ingame-jp.png) | ![3](images/3-ingame-en.png) |
| ![4](images/4-gacha-jp.png) | ![4](images/4-gacha-en.png) |
| ![5](images/5-card-jp.png) | ![5](images/5-card-en.png) |
| ![6](images/6-ch-jp.png) | ![6](images/6-ch-en.png) |

## How it was translated

The translation uses the custom Unity extraction, translation, and reinsertion tools developed for the first Gotopazu Story, with adjustments for the sequel's game data and executable.

All 43,075 extracted scenario rows were machine-translated. Additional work covered the localization tables, serialized UI strings, speaker names, 2,535 text cells in TSV data tables, and executable text. The combined ExeFS patch was refined through in-game testing, including fixes for notifications, story and chapter titles, and card reveals.

## What is translated

- Story dialogue, including the second year's event stories and character stories, along with speaker names.
- Menus, settings, confirmation messages, and save/load screens.
- Home screen text, character reactions, and other text in game data tables.
- Gacha menus, card reveal dialogue, card titles, and album-related text.
- Story and chapter titles, including Season 2 chapters, notifications, and profile text.
- Extended support for English player names.

## Optional debug menus

The built-in debug menus have been translated and are available through a separate optional patch. These menus contain development functions such as unlocking stories and granting cards.

The English translation works without the debug patch. Back up your save data before experimenting with debug functions.

### Opening the debug menus

With the optional debug patch enabled:

1. From **Help** to open the general debug menu.
2. In the general debug menu, select **Gameplay Debug Menu** to open the second, gameplay debug menu.
3. Press **B** on the controller to leave the gameplay debug menu.

## Known issues

- As this is a machine-assisted translation, some lines may contain awkward wording or inconsistent phrasing.

Please include a screenshot and the location in the game when reporting a missed translation or display issue.

## Compatibility

- Nintendo Switch Japanese release, game version 1.0.0.
- Both RomFS modifications and the consolidated ExeFS IPS patch are required for full translation coverage. The executable patch is specific to the supported game build.
- The final combined English ExeFS patch was confirmed working in-game.

## Installation

Download the English translation patch from the repository's release page and extract it. Back up your save data first.

### yuzu (and forks using the same mod layout)

1. Right-click the game and select **Open Mod Data Location**, or navigate to `<emulator data folder>/load/01003EB01E898000/`.
2. Place the translation mod in that folder. The following example assumes the mod is named `QQ-GotopazuStory2nd-EN`:

   ```text
   01003EB01E898000/
   └── QQ-GotopazuStory2nd-EN/
       ├── romfs/
       └── exefs/
   ```

3. Open the game's **Properties** and enable the English translation in the Add-Ons list.
4. Launch the game.

### Ryujinx

Open the game's mod directory from the game list, copy the translation mod folder into it, and make sure the mod is enabled before launching. Keep the `romfs` and `exefs` directories inside the mod folder.

### Nintendo Switch with custom firmware (Atmosphere)

Copy the contents of `romfs` to `/atmosphere/contents/01003EB01E898000/romfs/` on your SD card.

Place the build-ID-named IPS patch from `exefs` in `/atmosphere/exefs_patches/QQ-GotopazuStory2nd-EN/`. Keep the IPS filename unchanged.

This is the expected Atmosphere layout; installation on physical hardware has not been independently verified for this README.

### Uninstalling

Disable or remove the translation mod from your emulator. On Atmosphere, remove only the RomFS files and IPS patch belonging to this translation.

## Credits

- Translation, editing, and testing: [Qwin-translations](https://github.com/qwin-translations)
- Custom machine translation, Unity localization, and asset editing scripts
- Unity asset extraction and editing tools

## Other translations

- [The Quintessential Quintuplets: Five Promises Made with Her — English translation releases](https://github.com/qwin-translations/QQ-FivePromises-English/releases)
- [The Quintessential Quintuplets: Gotopazu Story — English Translation releases](https://github.com/qwin-translations/QQ-GotopazuStory-English-Translation)

## Legal

This free fan project is intended for players who already own the game. It must not be sold or distributed alongside a complete copy of the game. The original game, characters, artwork, and other intellectual property remain the property of their respective rights holders.

If a rights holder requests removal of the project, it will be taken down.

## Changelog

- **v1.0** — Initial public release of the English translation, covering the full extracted scenario, UI and data table localization, the consolidated V6.1 ExeFS translation with card reveal and title fixes, and optional translated debug menus.
