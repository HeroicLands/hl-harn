# Hârn

hl-harn is a Foundry VTT module for the [HârnWorld](https://columbiagames.com/harnworld/) setting. It gathers the HeroicLands Hârn material in one place. The module holds three parts:

- **Ensemble NPCs.** Over a thousand ready-made NPCs of many occupations, for HârnMaster 3 and for Song of Heroic Lands.
- **Adventures.** Fourteen ready-to-play adventures, adapted from fan-written works published on [Lythia.com](https://www.lythia.com/).
- **Kethira.** The mechanical pieces for playing HârnMaster Kethira under Song of Heroic Lands: skills, mystical abilities, sunsigns, gods, gear, characters and creatures.

This is unofficial Hârn fan material.

## Installing

In Foundry, open **Add-on Modules > Install Module** and paste this manifest URL:

```text
https://github.com/HeroicLands/hl-harn/releases/latest/download/module.json
```

The module needs [HeroicLands Common Items](https://github.com/HeroicLands/hl-commons), which supplies the shared gear the characters carry.

## Names

| What                | Name                  |
| ------------------- | --------------------- |
| Repository          | `HeroicLands/hl-harn` |
| `package.json` name | `hl-harn`             |
| Content package     | `harn`                |
| Foundry module id   | `hl-harn`             |

The content package name uses letters and digits only, because addresses join their parts with hyphens.

## Packs

| Pack                   | Type         | System               | Holds                                                              |
| ---------------------- | ------------ | -------------------- | ------------------------------------------------------------------ |
| `adventures`           | Adventure    | Any                  | The adventures' scenes, journals, tables                           |
| `actors-hm3`           | Actor        | HârnMaster 3         | The Ensemble NPCs                                                  |
| `adventure-actors-hm3` | Actor        | HârnMaster 3         | The adventures' cast                                               |
| `actors-sohl`          | Actor        | Song of Heroic Lands | The Ensemble NPCs, the adventures' cast and the Kethira characters |
| `items-sohl`           | Item         | Song of Heroic Lands | Ensemble affiliations                                              |
| `characteristics`      | Item         | Song of Heroic Lands | Kethira skills                                                     |
| `mysteries`            | Item         | Song of Heroic Lands | Kethira mystical abilities, sunsigns and affiliations              |
| `gear`                 | Item         | Song of Heroic Lands | Kethira gear                                                       |
| `journals`             | JournalEntry | Any                  | Each character's description                                       |

The Adventure documents carry no system data, so they import into a world running any game system. Only the actors and items are system-specific.

## The Ensemble NPCs

The Ensemble is a large set of pre-generated characters. A referee pulls a character into a game when the game needs one. Characters under `Characters/Extras` are original content, copyright Tom Rodriguez (c) 2020-2026. Characters under `Characters/FFF` come from the "Friends, Foes, and Followers" series on Lythia.com.

Characters marked **FFFv1** are from "Friends, Foes, and Followers, Vol. 1" (<https://www.lythia.com/game_aides/friends-foes-followers-volume-1/>), by Kerry Mould, with illustrations by Richard Luschek and Juha Makkonen. The copyright statement of that volume applies to every work sourced from it:

> A Hârn Writers’ Guild Book, 2020\
> Self-published by Hârn Writers’ Guild.\
> Available for download free at <http://www.lythia.com/>
>
> This work, created by Kerry R. Mould et al, is a derivative work of copyrighted material published by Columbia Games Inc. and is released for free distribution and personal use by Kerry R. Mould without the permission or endorsement of N. Robin Crossby or Columbia Games Inc. No modification of said work may be made without the explicit written permission of the author, Kerry R. Mould. Hârn, HârnWorld and HârnMaster are trademarks of Columbia Games Inc. Use of these or other trademarks are not intended as a challenge of the status of said trademarks. All distribution must keep this copyright and trademark notice intact.
>
> Copyright © 2020, N. Robin Crossby & Columbia Games Inc.\
> All rights reserved.

Kerry Mould gave written permission on 29 July 2021 to convert "Friends, Foes, and Followers V1" to Foundry VTT, and confirmed the result the following day. That is the "explicit written permission of the author" the notice above requires. It covers this derivative Foundry VTT embodiment of the data — rendered as faithfully as the game systems allow — and not modification or redistribution of the original document, which remains as published. A condition of that permission is that all contributors, and all of the art sponsors, are credited.

The "FFF Gargun" are from "Friends, Foes, and Followers - Part 13" (<https://www.lythia.com/game_aides/fff-gargu/>) on Lythia.com, by Shawn Bond with artwork by Richard Luschek, and edited by Brent Bailey and Kerry Mould.

The FFF characters are "[Fanon](https://www.lythia.com/about/publishing-fan-written-material/)", a derivative work of copyrighted material by Columbia Games Inc. and N. Robin Crossby. The [Credits](licenses/harn-ensemble/Credits.md) page and [licenses/harn-ensemble/ATTRIBUTION.md](licenses/harn-ensemble/ATTRIBUTION.md) list every included FFF character and its source.

### Friends, Foes, and Followers v1 Art Sponsors

A number of the art materials in the documents these characters come from were made possible through the support of sponsors.

#### Character Art Sponsors

- Kerry Mould (43)
- Patrick Nilsson (41)
- John S. Daniel II (20)
- Dave St. Pierre (6)
- Andy Gibson (5)
- Phillip Calkins (4)
- Paul Kunnap (4)
- Ed Barach (3)
- Rob Barnes (3)
- Edward Dewe (3)
- Peter Bruhn Andersen (3)
- Scott Shorter (2)
- Paul Barr (1)
- Aaron Hay (1)
- Leigh Heron (1)
- David Hoey (1)
- Allan Prewett (1)
- Columbia Games Inc. (1)

#### Cover Art Sponsors

- Helmut Fritz

## The adventures

The adventures gather seventeen fan-written works for HârnWorld: locations, adventures and a campaign. Most are set in the Kingdom of Kaldor, on the island of Hârn. Each one imports on its own. The adventures are fanon under [Lythia's terms](https://www.lythia.com/about/publishing-fan-written-material/), adapted for Foundry VTT by Tom Rodriguez.

Hârn Adventures © 2020-2026 by Tom Rodriguez, Keléstia Productions Ltd, Columbia Games Inc, and N. Robin Crossby is licensed under CC BY-NC-SA 4.0. To view a copy of this license, visit <https://creativecommons.org/licenses/by-nc-sa/4.0/>

This is an unofficial HârnFanon work created by Tom Rodriguez. It is a derivative work from material created by N. Robin Crossby and is released for free distribution and personal use by Tom Rodriguez without the permission or endorsement of N. Robin Crossby or his estate, Keléstia Productions Ltd, or Columbia Games Inc.

Each work is credited below, with its writer, its contributors and a link to its source.

| Source Material                                                                               | Type      | Writer                  | Contributors                                                                               | Notes                                                                                                                                                                                                                                                                                                                                                    |
| --------------------------------------------------------------------------------------------- | --------- | ----------------------- | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [The Bastard Bailiff](https://www.lythia.com/adventures/bastard-bailiff/)                     | Adventure | Kerry Mould             |                                                                                            |                                                                                                                                                                                                                                                                                                                                                          |
| [The Bloody Raven](https://www.lythia.com/adventures/bloody-raven/)                           | Adventure | Kerry Mould             | Andy Gibson, Thomas Shook                                                                  |                                                                                                                                                                                                                                                                                                                                                          |
| [A Shower of Silver](https://www.lythia.com/adventures/a-shower-of-silver/)                   | Adventure | Neil Thompson           | Matthias Janssen, Andy Gibson, Daniel Bell, Allan Prewett, Richard Luschek, Juha Makkonen  | Thanks to Grant Dalgleish for permission to use the official 'Sir Shernath Mirdarne' illustration from the 'Kaldor Kingdom Module'; playtest referees and playtesters are credited in the original article                                                                                                                                               |
| [The Earl's Progress](https://www.lythia.com/adventures/earls-progress/)                      | Campaign  | Kerry Mould             | Richard Luschek                                                                            |                                                                                                                                                                                                                                                                                                                                                          |
| [Charmic Manor](https://www.lythia.com/harnworld/settlements/charmic/)                        | Location  | Kerry Mould             | Patrick Nilsson, Richard Luschek                                                           |                                                                                                                                                                                                                                                                                                                                                          |
| [Chewintin](https://www.lythia.com/harnworld/settlements/chewintin/)                          | Location  | Kerry Mould             | Patrick Nilsson, Richard Luschek                                                           |                                                                                                                                                                                                                                                                                                                                                          |
| [Drilen Manor](https://www.lythia.com/fethael-hundred/manors.html)                            | Location  | Joe Adams               | George Kelln, Matthias Janssen, Robert Barfield, Allan Prewett                             | From Fethael Hundred Manors                                                                                                                                                                                                                                                                                                                              |
| [Emerule Manor](https://www.lythia.com/fethael-hundred/manors.html)                           | Location  | Joe Adams               | George Kelln, Matthias Janssen, Robert Barfield, Allan Prewett                             | From Fethael Hundred Manors                                                                                                                                                                                                                                                                                                                              |
| [Erone Abbey](https://www.lythia.com/harnworld/settlements/erone-abbey/)                      | Location  | Kerry Mould             | Joe Adams, Dave St. Pierre, John Sgammato, Richard Luschek                                 |                                                                                                                                                                                                                                                                                                                                                          |
| [Getha Keep](https://www.lythia.com/harnworld/settlements/getha-keep/)                        | Location  | Joe Adams               | George Kelln, Robert Barfield, Matthias Janssen                                            | Thanks to Dan Bell & John Sgammato                                                                                                                                                                                                                                                                                                                       |
| [Hundholt](https://www.lythia.com/harnworld/settlements/hundholt/)                            | Location  | Joe Adams               | George Kelln, Matthias Janssen                                                             | Thanks to Robert Barfield                                                                                                                                                                                                                                                                                                                                |
| [Jedes](https://www.lythia.com/harnworld/settlements/jedes/)                                  | Location  | Neil Thompson           | Matthias Janssen, Daniel Bell, Tim Falkenberg, Richard Luschek, Juha Makkonen, Daniele Och | Thanks to Grant Dalgleish for permission to use the official 'Shernath Mirdarne' illustration from the 'Kaldor Kingdom Module', and to N. Robin Crossby                                                                                                                                                                                                  |
| [Khuzdul Outpost](https://www.lythia.com/harnworld/settlements/khuzan-outpost/)               | Location  | Kerry Mould             | Thomas Shook                                                                               |                                                                                                                                                                                                                                                                                                                                                          |
| [Lethyl](https://www.lythia.com/harnworld/settlements/lethyl/)                                | Location  | Joe Adams               | George Kelln, Robert Barfield                                                              | Thanks to Kerry Mould & Allan Prewett                                                                                                                                                                                                                                                                                                                    |
| [Ominstru Manor](https://www.lythia.com/fethael-hundred/manors.html)                          | Location  | Joe Adams               | George Kelln, Matthias Janssen, Robert Barfield, Allan Prewett                             | From Fethael Hundred Manors                                                                                                                                                                                                                                                                                                                              |
| [The Standing Bear Inn](https://www.lythia.com/harnworld/guilds-trade/the-standing-bear-inn/) | Location  | Rob Barnes, Kerry Mould | Richard Luschek, Brent Bailey                                                              | A fan-written expansion of Olokand ([COL #5618](https://secure.columbiagames.com/product/5618-PDF)); characters from ['Friends, Foes, and Followers, Part 16'](https://www.lythia.com/game_aides/friends-foes-followers-part-16-the-standing-bear-inn/), illustrations sponsored by Rob Barnes & Patrick Nilsson; Foundry conversion with Stephen Cooper |
| [Three Brothers Barrow](https://www.lythia.com/adventures/three-brothers-barrow/)             | Location  | Rob Barnes              | Richard Luschek                                                                            |                                                                                                                                                                                                                                                                                                                                                          |

The original maps from these works have been used as inspiration, and new maps have been designed specifically to meet the requirements of the VTT environment. They were made using Dungeondraft; some assets used to create them are from [Forgotten Adventures](https://www.forgotten-adventures.net/).

## Kethira

The Kethira part carries the basic skills, spells, sunsigns, gods and gear of the HârnWorld setting for HârnMaster Kethira. It carries none of the text that explains them. To play with it, buy the [HârnMaster Kethira](https://www.kelestia.com/harnmaster) hardback or PDF from Keléstia.

This part is made possible by the people at Keléstia Productions and by N. Robin Crossby, the creator of HârnWorld. Walt McAtee was the principal author of HârnMaster Kethira, which was adapted from earlier versions of HârnMaster by N. Robin Crossby. No part of it may be used commercially without the express permission of Keléstia Productions. The gear and the Alchemy and Fate mystical abilities are adapted from Song of Heroic Lands content by Tom Rodriguez.

<!-- The notice below is reproduced verbatim from licenses/sohl-kethira-basic/LICENSE,
     which is what Keléstia's Fan Material Guidelines require of it. Its URLs are
     part of that text, so MD034 is disabled here rather than the wording changed. -->
<!-- markdownlint-disable MD034 -->

This is unofficial Hârn fan material. Hârn®, HârnWorld®, and HârnMaster® are registered trademarks of Arien Crossby, licensed by Keléstia Productions Ltd (https://www.kelestia.com/). All related concepts and material are the property of Arien Crossby and Keléstia Productions Ltd (https://www.kelestia.com/). Used with permission.

For details, see the Kelestia.com Fanon Guidelines (https://www.kelestia.com/faq#n86).

<!-- markdownlint-enable MD034 -->

## Licence

Each part keeps its own licence text and credits under [`licenses/`](licenses/README.md). [LICENSE](LICENSE) sets out what applies to each part.

**Open question for the owner: one licence statement for the merged module.**

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) explains how to file an issue and make a change, and lists the `npm run` commands that build, lint, serve and deploy the module.
