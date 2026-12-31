---
shortcode: sargeirfyrdael
name: {full: Sargeir Fyrdael}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [warrior]
  gender: male
  species: humanflk
  age: 36
  born: 683.58
  weight: 160 lbs
  frame: heavy
  appearance:
    eye_color: gray
    hair_color: red
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [sarajin]}
  packFolder: fffmilitary
  affiliations: {fffwulfricsraiders: {rank: 1}}
  occupation: Huscarl (MF)
  items:
    - {key: plhhelm, model: commons-note-armorgear-plhhelm}
    - {key: qtnc, model: commons-note-armorgear-qtnc}
    - {key: mbyr, model: commons-note-armorgear-mbyr}
    - {key: rhgntl, model: commons-note-armorgear-rhgntl}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - key: brdswd
      model: commons-note-weapongear-brdswd
      hm3: {system: {assocSkill: "Broadsword (Sword)"}}
    - key: rndsh
      model: commons-note-weapongear-rndsh
      hm3: {system: {piercing: -1, assocSkill: "Roundshield (Shield)"}}
    - key: shorkana
      model: weapongear-shorkana
      data: {quantity: 2}
      hm3: {system: {assocSkill: "Shorkana (Axe)"}}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 22}}
    - {key: pursebuckram, model: commons-note-containergear-pursebuckram, name: "Coin purse"}
hm3:
  type: character
  items:
    - {shortcode: skull, type: armorlocation}
    - {shortcode: face, type: armorlocation}
    - {shortcode: neck, type: armorlocation}
    - {shortcode: lshoulder, type: armorlocation}
    - {shortcode: rshoulder, type: armorlocation}
    - {shortcode: luparm, type: armorlocation}
    - {shortcode: ruparm, type: armorlocation}
    - {shortcode: lelb, type: armorlocation}
    - {shortcode: relb, type: armorlocation}
    - {shortcode: lhand, type: armorlocation}
    - {shortcode: rhand, type: armorlocation}
    - {shortcode: thorax, type: armorlocation}
    - {shortcode: abdm, type: armorlocation}
    - {shortcode: groin, type: armorlocation}
    - {shortcode: lhip, type: armorlocation}
    - {shortcode: rhip, type: armorlocation}
    - {shortcode: lthigh, type: armorlocation}
    - {shortcode: rthigh, type: armorlocation}
    - {shortcode: lknee, type: armorlocation}
    - {shortcode: rknee, type: armorlocation}
    - {shortcode: lcalf, type: armorlocation}
    - {shortcode: rcalf, type: armorlocation}
    - {shortcode: lfoot, type: armorlocation}
    - {shortcode: rfoot, type: armorlocation}
    - {shortcode: climbing, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 78, skillBase: {value: 13}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 84, skillBase: {value: 14}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 64, skillBase: {value: 16}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 90, skillBase: {value: 15}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 98, skillBase: {value: 14}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 44, skillBase: {value: 11}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 78, skillBase: {value: 13}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 66, skillBase: {value: 11}}}
    - shortcode: language
      type: skill
      name: "Language: Orbaalese"
      system: {masteryLevel: 72, skillBase: {value: 12}}
    - shortcode: language
      type: skill
      name: "Language: Ivinian"
      system: {shortcode: languageivinian, masteryLevel: 72, skillBase: {value: 12}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {shortcode: languageharnic, masteryLevel: 52, skillBase: {value: 12}}
    - shortcode: sarajin
      type: skill
      system: {masteryLevel: 14, skillBase: {value: 14}, ritual: {piety: 15}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 88, skillBase: {value: 11}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 91, skillBase: {value: 13}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 50, skillBase: {value: 10}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 62, skillBase: {value: 14}}}
    - shortcode: axe
      type: skill
      name: Shorkana (Axe)
      system: {shortcode: shorkanaaxe, masteryLevel: 84, skillBase: {value: 14}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 61, skillBase: {value: 14}}}
    - shortcode: shield
      type: skill
      name: Roundshield (Shield)
      system: {shortcode: roundshieldshield, masteryLevel: 82, skillBase: {value: 14}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 69, skillBase: {value: 14}}}
    - shortcode: sword
      type: skill
      name: Broadsword (Sword)
      system: {shortcode: broadswordsword, masteryLevel: 98, skillBase: {value: 14}}
    - shortcode: sword
      type: skill
      name: Falchion (Sword)
      system: {shortcode: falchionsword, masteryLevel: 98, skillBase: {value: 14}}
    - {shortcode: fishing, type: skill, system: {masteryLevel: 84, skillBase: {value: 14}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: piloting, type: skill, system: {masteryLevel: 28, skillBase: {value: 14}}}
    - {shortcode: runecraft, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: seamanship, type: skill, system: {masteryLevel: 95, skillBase: {value: 13}}}
    - {shortcode: shipwright, type: skill, system: {masteryLevel: 28, skillBase: {value: 14}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {name: Bag of runestones, type: miscgear, system: {quantity: 1}}
    - {name: Of which is jade, type: miscgear, system: {quantity: 1}}
    - {name: Amber necklace that is an heirloom, type: miscgear, system: {quantity: 1, value: 288}}
    - name: Seax
      type: weapongear
      system: {assocSkill: Dagger, weight: 1, weaponQuality: 11, blunt: 1, edged: 2, piercing: 5}
    - {shortcode: ShrkThr, type: missilegear}
  system:
    species: human
    sunsign: aralius
    move: {base: 10}
    abilities:
      strength: {base: 15}
      stamina: {base: 12}
      dexterity: {base: 13}
      agility: {base: 10}
      intelligence: {base: 13}
      aura: {base: 14}
      will: {base: 12}
      eyesight: {base: 17}
      hearing: {base: 13}
      smell: {base: 10}
      voice: {base: 10}
      comeliness: {base: 8}
      morality: {base: 12}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 10}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 90}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 78}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 88}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 98}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 74}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 50}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 84}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 64}}
    - {model: commons-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: commons-sohl-mysticalability-sprt}
    - model: commons-sohl-skill-lang
      name: "Language: Orbaalese"
      system: {shortcode: langorbaalese, masteryLevelBase: 72}
    - model: commons-sohl-skill-lang
      name: "Language: Ivinian"
      system: {shortcode: langivinian, masteryLevelBase: 72}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 52}
    - {model: commons-sohl-skill-fish, system: {masteryLevelBase: 84}}
    - {model: commons-sohl-skill-pilt, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-mysticalability-runecft, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-smsh, system: {masteryLevelBase: 95}}
    - {model: commons-sohl-skill-shpw, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Sarajin, type: affiliation, system: {shortcode: sarajin, subType: divine}}
    - name: Sarajin
      type: skill
      system:
        subType: mystical
        shortcode: sarajin
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 14
  system:
    body:
      structure:
        zones:
          - {name: Head, shortcode: headzone, probWeight: 1}
          - {name: Arms, shortcode: armszone, probWeight: 4}
          - {name: Torso, shortcode: torsozone, probWeight: 4}
          - {name: Legs, shortcode: legszone, probWeight: 6}
        parts:
          - name: Head
            shortcode: headpart
            bodyZoneCode: headzone
            roles: [vital]
            canHoldItem: false
            probWeight: 1
          - name: Right Arm
            shortcode: rarmpart
            bodyZoneCode: armszone
            roles: [manipulator]
            canHoldItem: true
            probWeight: 2
          - name: Left Arm
            shortcode: larmpart
            bodyZoneCode: armszone
            roles: [manipulator]
            canHoldItem: true
            probWeight: 2
          - name: Torso
            shortcode: torsopart
            bodyZoneCode: torsozone
            roles: [core]
            canHoldItem: false
            probWeight: 4
          - name: Right Leg
            shortcode: rlegpart
            bodyZoneCode: legszone
            roles: [locomotor]
            canHoldItem: false
            probWeight: 3
          - name: Left Leg
            shortcode: llegpart
            bodyZoneCode: legszone
            roles: [locomotor]
            canHoldItem: false
            probWeight: 3
        locations:
          - name: Skull
            shortcode: skullloc
            bodyPartCode: headpart
            bleedingSusceptibility: low
            amputability: none
            shockValue: 5
            probWeight: 500
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Eye
            shortcode: leyeloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 5
            probWeight: 15
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Eye
            shortcode: reyeloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 5
            probWeight: 15
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Nose
            shortcode: noseloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 5
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Cheek
            shortcode: lcheekloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 60
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Cheek
            shortcode: rcheekloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 60
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Ear
            shortcode: learloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 15
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Ear
            shortcode: rearloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 15
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Mouth
            shortcode: mouthloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Jaw
            shortcode: jawloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 60
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Neck
            shortcode: neckloc
            bodyPartCode: headpart
            bleedingSusceptibility: high
            amputability: low
            shockValue: 5
            probWeight: 200
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Shoulder
            shortcode: rshldloc
            bodyPartCode: rarmpart
            isFumble: true
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 3
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Upper Arm
            shortcode: rupaloc
            bodyPartCode: rarmpart
            isFumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Elbow
            shortcode: relbloc
            bodyPartCode: rarmpart
            isFumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Forearm
            shortcode: rfraloc
            bodyPartCode: rarmpart
            isFumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Hand
            shortcode: rhandloc
            bodyPartCode: rarmpart
            isFumble: true
            bleedingSusceptibility: none
            amputability: high
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Shoulder
            shortcode: lshldloc
            bodyPartCode: larmpart
            isFumble: true
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 3
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Upper Arm
            shortcode: lupaloc
            bodyPartCode: larmpart
            isFumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Elbow
            shortcode: lelbloc
            bodyPartCode: larmpart
            isFumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Forearm
            shortcode: lfraloc
            bodyPartCode: larmpart
            isFumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Hand
            shortcode: lhandloc
            bodyPartCode: larmpart
            isFumble: true
            bleedingSusceptibility: none
            amputability: high
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Thorax
            shortcode: thrxloc
            bodyPartCode: torsopart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 40
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Abdomen
            shortcode: abdmnloc
            bodyPartCode: torsopart
            bleedingSusceptibility: high
            amputability: none
            shockValue: 4
            probWeight: 40
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Pelvis
            shortcode: plvisloc
            bodyPartCode: torsopart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Thigh
            shortcode: rthghloc
            bodyPartCode: rlegpart
            isStumble: true
            bleedingSusceptibility: medium
            amputability: low
            shockValue: 3
            probWeight: 40
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Knee
            shortcode: rkneeloc
            bodyPartCode: rlegpart
            isStumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Calf
            shortcode: rcalfloc
            bodyPartCode: rlegpart
            isStumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Foot
            shortcode: rfootloc
            bodyPartCode: rlegpart
            isStumble: true
            bleedingSusceptibility: none
            amputability: medium
            shockValue: 2
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Thigh
            shortcode: lthghloc
            bodyPartCode: llegpart
            isStumble: true
            bleedingSusceptibility: medium
            amputability: low
            shockValue: 3
            probWeight: 40
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Knee
            shortcode: lkneeloc
            bodyPartCode: llegpart
            isStumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Calf
            shortcode: lcalfloc
            bodyPartCode: llegpart
            isStumble: true
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Foot
            shortcode: lfootloc
            bodyPartCode: llegpart
            isStumble: true
            bleedingSusceptibility: none
            amputability: medium
            shockValue: 2
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
      weight: {base: null, calc: (9 * str) + 50}
      reachBase: 0
      bodyScaleBase: 1
      personalFatigue: enc + 5
    currentMoveMedium: terrestrial
    movementProfiles:
      - medium: terrestrial
        feetPerRound: 50
        leaguesPerWatch: 5
        encumbrance: floor(wt/4)
        strMod: -5 * floor((str - 10) / 2)
        disabled: false
---

# Appearance {#appearance}

**Species**: Human
**Sex**: Male
**Apparent Age**: Middle-aged
**Culture**: Viking
**Social Class**: Freeman (unguilded)
**Height**: 5 ft 6 in
**Frame**: Heavy
**Weight**: 160 lb
**Appearance**: Plain
**Hair Colour**: Red
**Eye Colour**: Grey
**Voice**: Average
**Obvious Medical Traits**: Poxmarks
**Apparent Occupation**: Viking Warrior
**Apparent Wealth**: Some
**Weapons**: Sword, seax
**Armor**: Mail byrnie
**Companions**: Wulfric's Raiders
**Other obvious features**: Recently healed wounds

# Dossier {#dossier}

**Title**: FFF 125-5 Huscarl
**Birthday**: 28 Peonu 683 (Aralius)
**Appearance**: Age 36, height 66”, frame heavy, weight 160 lb., plain appearance, medium complexion, red hair, grey eyes
**Medical/Psyche**: Poxmarked
**Size**: 6
**Languages**: Orbaalese 12/72, Ivinian 12/72, Hârnic 12/52
**Religion**: Ritual: Sarajin 14/14; Piety: 15
**Armor**: Plate half helm, quilt tunic, mail byrnie, and leather gauntlets and calf boots; broadsword, seax, roundshield, 2 x shorkana
**Other Equipment**: bag of runestones, one of which is jade.
**Valuables**: 22d in silver in a money pouch, an amber necklace (worth 288d) that is an heirloom (he says)
**Notes**: Sargeir took a severe mace blow to his right thigh. Although it has healed, it still aches, especially on cold mornings. He has a noticeable limp for the first hour after he gets up until it works itself out.

## Biography

Huscarl – Medium Foot

As a young man, Sargeir Fyrdael was an experienced wrecker in Antir, Orbaal. His
uncle, Valhakar Arlaas Fyrdael, elevated him to huscarl in recognition for his
bravery on several raids. He was appointed first mate of a ship and left to
deliver a cargo of trade goods to Golotha.

Rather than return, he was seduced by the city’s intoxicating blend of danger,
opportunity, and forbidden pleasures. He quickly found a place in the fraternity
of smugglers, slavers, and mercenaries that thrive in the city. He earned a
reputation extorting protection payments from the whaling camps in the Boka Bay
and was recruited to join Thorfinn’s Marines.

Even though he has never been to Ivinia, the shared ancestry helped him fit in
with the rest of the crew of the Njehu's Teeth. Thorfinn often sent his first
mate Wulfric Hradson, to lead missions. Sargeir was honoured when Wulfric chose
him as his Second Mate. When Wulfric split with Thorfinn, there was never any
question that Sargeir would go with him on the Lightning.

Despite his loyalty, Sargeir is starting to have doubts about Wulfric and his
own future. The disastrous raid on Ormaune shook the crew; he's more worried
about the effect on Wulfric. He worries the captain has lost his confidence, and
with it, his ability to lead the crew.

Always a superstitious man, Sargeir has tried to use his runestones to see what
the future holds in store for him. He knows Wulfric wants his son Rollo to lead
the company; he considers the young man to be a soft, dilettante. He wonders if
he should seize Wulfric’s place once the captain is no longer fit to serve in
that role.

## Adventure Hooks

Won’t You Come Home? Sargeir’s cousin Rulfwar has made the long trip to find
him. His uncle is dying; several clan members think Sargeir should be Valhakar
when he dies. Will he go? Would he bring the Lightning and its crew with him to
aid his rise to power?

Fortune Favours The Bold. Wulfric’s nervousness and hesitance has become
noticeable to the crew. Their confidence is shaken, and they need a strong,
decisive leader. Will Sargeir step forward and take command?

Reading The Runes. Sargeir has used his grandmother’s runestones to help him
plot the course of his life for years. The last time he cast them was in the
dark of a new moon. The rune of the broken crown, a sign of unclaimed power and
contested fortunes, lay in the centre. On one side was a dark sun, foretelling
mystery, and on the other was a tower, which stands for change, but was it the
type to bring disaster or liberation? Who can help him unravel the riddle of the
runes?

## Credits

This character is taken from "Friends, Foes, and Followers, Part 22" on
Lythia.com (Writer: Joe Adams; Artist: Richard Luschek; Layout: Kerry Mould; Art
Sponsor: Anders Bersten), and is "fanon", a derivative work of copyrighted
material by Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgement: This illustration appears courtesy of Anders Bersten.
It is based on Henrik Gudmundsson, who bears no similarity, except in
appearance, to this NPC.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 74 is the mean of the HM3 weapon skills Axe 62, Shorkana (Axe) 84,
  Dagger 70, Shield 61, Roundshield (Shield) 82, Spear 45, Sword 69, Broadsword
  (Sword) 98, Falchion (Sword) 98.
- Ritual Sarajin 14 as a mystical skill, beside the Sarajin affiliation. Piety
  15 has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 78 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 78, Oratory
  44, Unarmed 91, Foraging 70, Weatherlore 52.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Leather Gauntlets,
  Shorkana, Bag of runestones, Of which is jade, Amber necklace that is an
  heirloom, Seax, Shorkana (thrown).
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
