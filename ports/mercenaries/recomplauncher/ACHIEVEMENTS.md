# Recomp Achievements list

`achievements-list.json` is this game's list for RecompLauncher (format in
[RecompAchievements docs/SPEC.md](https://github.com/elripalda/RecompAchievements/blob/main/docs/SPEC.md)).
The copy that players get lives in the RecompLauncher developer hub
(PC recomps, Achievements); this file is the reviewed source to paste there.

To try a change locally before publishing it, copy the file to
`%APPDATA%\com.recomplauncher.app\achievements\dev-lists\mercenaries-recompiled-3.json`
(a dev list wins over the website's) and restart the game from RecompLauncher:
the list reaches the game when it connects.

## Guest addresses

Xbox guest addresses as the runtime's channel reads them (identical for the
USA and EU-FR executables). Each was read from a running EU-FR game and
checked against the value shown in game.

| What | Address | Evidence |
| --- | --- | --- |
| Selected mercenary | `[0x3C04A0]` (u32 hash) | `sub_00183C80` maps it to `template_hero_*`: `0xC3C67997` swede (Mattias), `0xB5D9D774` american (Chris), `0x707E723D` brit (Jennifer), `0xD46EB4C7` indianajones, `0xE8E4793E` hansolo |
| Player controller | `[0x322DB8]` | Entry 0 of the table `sub_0008C7E0` searches for hash `0x660E4490` (`0x322DC0`); vtable `0x2E65E0`; 0 outside a game |
| Player human | `[controller + 0x998]` | `sub_0008C050`, see `test_player_actor_retail.py` |
| Money | `[human + 0xAC4]` (float) | Matched the in-game balance and followed it live |
| Deck of 52 | card `i` (suit*13 + rank-2; Clubs, Diamonds, Hearts, Spades) at `0x350FA8 + i*0x28`: suit `+0`, rank `+4`, status `+0xC` (1 free, 2 killed, 3 captured) | `sub_000C9700` refreshes it from the `<suit><rank>status` properties (`"captured"`/`"killed"`, see `test_datapod_ngplus_native.py`); found in a live snapshot right after capturing the 3 of Diamonds alive |

The deck table is the PDA's copy: it reads all zeros until the PDA is opened,
which refreshes it. Deck achievements therefore unlock when the player opens
the PDA, not at the exact capture; their descriptions say so.

## Achievements

| # | Title (French / English; descriptions in English) | Points | Rule |
| --- | --- | --- | --- |
| 1 | Premier million / First Million | 5 | money >= 1,000,000 (measured) |
| 2 | Dix millions / Ten Million | 10 | money >= 10,000,000 (measured) |
| 3 | Vingt-cinq millions / Twenty-Five Million | 25 | money >= 25,000,000 (measured) |
| 4-6 | As de trèfle / carreau / cœur (Ace of Clubs / Diamonds / Hearts) | 10 each, progression | that ace's status >= 2 |
| 7 | As de pique / Ace of Spades | 50, win | that ace's status >= 2 |
| 8-11 | Trèfles / Carreaux / Cœurs / Piques au complet (Clubs / Diamonds / Hearts / Spades Complete) | 10, 10, 10, 25 | the suit's 13 statuses >= 2 |
| 12 | Le jeu de 52 / The Full Deck | 50 | all 52 statuses >= 2 |

The list format has no per-language fields, so titles carry both languages.

Verified in RecompLauncher on the EU-FR disc: 1, 4 and 8 unlocked (Ranked)
on a save with the Clubs completed and more than one million dollars.

## Rich presence

- In game: `Chris · 2,161,830 $` (mercenary and money).
- Outside a game: `Dans les menus`.

A chained value must end with an explicit `M:` measure
(`I:0xX322DB8_I:0xX998_M:fFac4`); without it rcheevos rejects the script with
"Invalid operator".
