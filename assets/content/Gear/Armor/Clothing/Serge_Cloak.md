---
shortcode: sgclk
name: {full: Serge Cloak}
type: armorgear
description: "Durable twilled serge cloak; protective outer garment for all weather."
tags: []
data:
  kind: clothing
  icon: sohl-none-icon-lucasmscloak
  templatePriority: 0
  packFolder: clothing
  craft: {skill: txtl, secondary: []}
  armorType: Cloak
  detailMaterial: Serge
  category: cloth
  pack: gear
sohl:
  system:
    weightBase: 0.9
    valueBase: 25
    durabilityBase: 7
    material: Cloth
    locations:
      flexible:
        - lshldloc
        - rshldloc
        - thrxloc
        - abdmnloc
        - plvisloc
        - lthghloc
        - rthghloc
        - lkneeloc
        - rkneeloc
        - lcalfloc
        - rcalfloc
      rigid: []
      facing:
        - {location: thrxloc, side: back}
        - {location: abdmnloc, side: back}
        - {location: plvisloc, side: back}
        - {location: lthghloc, side: back}
        - {location: rthghloc, side: back}
        - {location: lkneeloc, side: back}
        - {location: rkneeloc, side: back}
        - {location: lcalfloc, side: back}
        - {location: rcalfloc, side: back}
    protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
    encumbrance: 0
    perceptionPenaltyBase: 0
---

Durable twilled serge cloak; protective outer garment for all weather.

Please see _HârnMaster and the World of Kethira_ documentation for more information.
