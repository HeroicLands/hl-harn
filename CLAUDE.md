# hl-harn

The Hârn setting module: the one place a Hârn game finds its NPCs, adventures
and HârnMaster Kethira pieces. The organization's `CLAUDE.md` rules apply here.

- Content package `harn`, Foundry module id `hl-harn`.
- The module is a leaf. No other package depends on it, and SoHL, HM3,
  hl-commons and thalorna work with it absent.
- It depends on `hl-commons` and on the `sohl` and `hm3` systems, each with
  `itemCatalog: true` in `package-build.config.yaml`.
- Three parts share the tree. `assets/content/Characters/Extras` and
  `Characters/FFF` are the Ensemble NPCs. The adventure folders under
  `assets/content/Characters/` and the JSON in `assets/packs/` are the Lythia
  adventures. Gear, Skills, Mystical_Abilities, Mysteries, Affiliations,
  `Characters/Pregens`, `Characters/Bandits` and Creatures are Kethira.
- Each part has its own licence and credits under `licenses/<source>/`. Keep
  every notice there unchanged.
- Kethira material stays spare: never fill a `description` from the published
  book, and never write prose that lets someone play without it.
- An adventure's PDF is the authority on its titles and Hârnic spellings.
- Actors stay out of the Adventure documents. The adventures' HârnMaster 3 cast
  ships prebuilt in `adventure-actors-hm3`.
- Run scripts through `package-build`; format with `npm run format`.
