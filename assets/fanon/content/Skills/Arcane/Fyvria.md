---
shortcode: fyvria
name: {full: Fývria}
type: skill
subType: mystical
description: "Fývria is a mystical skill."
tags: []
data:
  icon: icon-cathelineauholyoak
  templatePriority: 0
  packFolder: esoteric
  pack: characteristics
hm3:
  flags: {hm3: {shortcode: fyvria}}
  system:
    type: Magic
    skillBase:
      formula: "@aur, @aur, @sml, Ulandus:3, Aralius:2, Feneri:1, Angberelius:-1, Nadai:-2, Hirin:-3, Tarael:-2, Tai:-1, Masara, Lado:2"
sohl:
  system:
    skillBaseFormula: sb(attr.aur, attr.rea)
    masteryLevelBase: 0
    improveFlag: false
    combatCategory: none
    initSkillMult: 0
    impairedByRoles: [vital]
---

Please refer to rulebook for details.
