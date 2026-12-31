---
shortcode: brigyneofhalwar
name: {full: Brigyne of Halwar}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [trader]
  gender: female
  species: humanflk
  age: 48
  born: 671.71
  height: '5'' 8"'
  weight: 138 lbs
  frame: light
  appearance:
    eye_color: gray
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [peoni, halea, ilvir]}
  packFolder: fffguilded
  occupation: Innkeeper
  items:
    - {key: wrobe, model: commons-note-armorgear-wrobe}
    - {key: beltwaist, model: commons-note-miscgear-beltwaist}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - key: dgr
      model: commons-note-weapongear-dgr
      hm3: {system: {assocSkill: "Dagger (Dagger)", weaponQuality: 12}}
    - {key: beltpouchl3, model: commons-note-containergear-beltpouchl3}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 944}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 56, skillBase: {value: 12}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 52, skillBase: {value: 10}}}
    - {shortcode: dancing, type: skill, system: {masteryLevel: 69, skillBase: {value: 13}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 53, skillBase: {value: 13}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 43, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 53, skillBase: {value: 11}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 61, skillBase: {value: 13}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 68, skillBase: {value: 11}}}
    - {shortcode: lovecraft, type: skill, system: {masteryLevel: 92, skillBase: {value: 15}}}
    - shortcode: musician
      type: skill
      name: Flute (Musician)
      system: {masteryLevel: 63, skillBase: {value: 11}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 52, skillBase: {value: 15}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 74, skillBase: {value: 14}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 79, skillBase: {value: 14}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 74, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Jarinese"
      system: {shortcode: languagejarinese, masteryLevel: 74, skillBase: {value: 14}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 82, skillBase: {value: 12}}
    - shortcode: peoni
      type: skill
      system: {masteryLevel: 13, skillBase: {value: 13}, ritual: {piety: 6}}
    - shortcode: halea
      type: skill
      system: {masteryLevel: 15, skillBase: {value: 15}, ritual: {piety: 10}}
    - shortcode: ilvir
      type: skill
      system: {masteryLevel: 18, skillBase: {value: 12}, ritual: {piety: 23}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 56, skillBase: {value: 13}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 64, skillBase: {value: 12}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 85, skillBase: {value: 15}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 54, skillBase: {value: 11}}}
    - shortcode: dagger
      type: skill
      name: Dagger (Dagger)
      system: {shortcode: daggerdagger, masteryLevel: 68, skillBase: {value: 11}}
    - {shortcode: brewing, type: skill, system: {masteryLevel: 79, skillBase: {value: 13}}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 71, skillBase: {value: 13}}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 37, skillBase: {value: 12}}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 37, skillBase: {value: 14}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 27, skillBase: {value: 13}}}
    - {shortcode: textilecraft, type: skill, system: {masteryLevel: 51, skillBase: {value: 11}}}
    - {name: Pearl necklace, type: miscgear, system: {quantity: 1, value: 310}}
  system:
    species: human
    sunsign: feniri
    move: {base: 15}
    abilities:
      strength: {base: 10}
      stamina: {base: 7}
      dexterity: {base: 10}
      agility: {base: 15}
      intelligence: {base: 14}
      aura: {base: 6}
      will: {base: 12}
      eyesight: {base: 13}
      hearing: {base: 12}
      smell: {base: 14}
      voice: {base: 15}
      comeliness: {base: 16}
      morality: {base: 11}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 15}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 61}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 71}}
    - {model: commons-sohl-skill-dnce, system: {masteryLevelBase: 69}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 74}}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 37}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 53}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 61}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 85}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 79}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 43}}
    - {model: commons-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 53}}
    - {model: commons-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: commons-sohl-mysticalability-sprt}
    - model: commons-sohl-skill-musc
      name: Flute (Musician)
      system: {shortcode: muscflutemusician, masteryLevelBase: 63}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 74}
    - model: commons-sohl-skill-lang
      name: "Language: Jarinese"
      system: {shortcode: langjarinese, masteryLevelBase: 74}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 82}
    - {model: commons-sohl-skill-brew, system: {masteryLevelBase: 79}}
    - {model: commons-sohl-skill-herb, system: {masteryLevelBase: 37}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 27}}
    - {model: commons-sohl-skill-txtl, system: {masteryLevelBase: 51}}
    - {model: commons-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Peoni, type: affiliation, system: {shortcode: peoni, subType: divine}}
    - name: Peoni
      type: skill
      system:
        subType: mystical
        shortcode: peoni
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 13
    - {name: Halea, type: affiliation, system: {shortcode: halea, subType: divine}}
    - name: Halea
      type: skill
      system:
        subType: mystical
        shortcode: halea
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 15
    - {name: Ilvir, type: affiliation, system: {shortcode: ilvir, subType: divine}}
    - name: Ilvir
      type: skill
      system:
        subType: mystical
        shortcode: ilvir
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 18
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
**Sex**: Female
**Apparent Age**: Middle aged
**Culture**: Imperial
**Social Class**: Freeman (guilded)
**Height**: 5 ft 8 in
**Frame**: Light
**Weight**: 138 lb
**Appearance**: Beautiful
**Hair Colour**: Brown
**Eye Colour**: Gray
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Innkeeper
**Apparent Wealth**: Well Off
**Weapons**: Dagger
**Armor**: None
**Companions**: Inn staff
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 312-7 Innkeeper
**Birthday**: 11 Kelen 671 (Feniri)
**Appearance**: Age 48, height 5’ 8”, light frame, weight 138 lb, beautiful appearance, medium complexion, brown hair, gray eyes
**Medical/Psyche**: None
**Size**: 6
**Languages**: Hârnic 14/74, Jarinese 14/74
**Scripts**: Lakise 12/82
**Religion**: Ritual: Peoni 13/13, Halea 15/15, Ilvir 12/18; Piety: 6, 10, 23
**Armor**: Fine quality wool robe, leather belt and shoes, excellent quality dagger
**Other Equipment**: Belt pouch
**Valuables**: 139d silver in a coin purse, pearl necklace (310d), plus 805d in a cask buried in the cellar of the Smiling Nolah
**Notes**:

## Biography

Brigyne is a strikingly beautiful unmarried woman who runs the Smiling Nolah Inn
in Ochrynn. She was the fifth child, fourth daughter, of a poor Peonian family.
Her mother was the chief cook in the Sudela clan villa in Norw; her father was a
freedman groom. She and her siblings worked as domestics. Their lives were hard;
Brigyne knew her father could not afford four dowries.

When puberty struck, Brigyne’s beauty became obvious. In 685 TR, her father sold
her to the House of Seven Joys in Shiran where she became a bonded courtesan.
The significant price funded her older sister’s dowries. Fellow courtesans
Lerieme and Merele befriended her and she adopted Haleanism as was expected of
courtesans. When owner of the house, Sheryle, died in 698 TR, Merele struck out
on her own and established the Crimson Palace. Brigyne asked to go with her.
Merele agreed, purchasing her contract. Brigyne became her first bonded
courtesan.

While working at the famed Crimson Palace, she came under the influence of
Tabryn of Bargael, then the High Priest of the Order of Seafarer Ibenis. She
became an enthusiastic convert to Ilviranism in 701 and bought out her contract
with the house in 704. She undertook a pilgrimage to Araka-Kalai in 706,
becoming a “pilgrim of the fifth stone.” Deciding to stay in Ochrynn, she used
her savings, and the infatuation of the Shiran Innkeepers’ Guild syndic, to
obtain a guild franchise, opening the inn the following year. She has been known
to practice her old occupation if she finds a guest interesting or attractive.

Brigyne maintains numerous contacts in Shiran and has proven adept at making
arrangements for supplies that would otherwise be difficult to get in remote
Ochrynn. She serves as the abbot’s intermediary for most of the commercial
transactions the order engages in, an arrangement both parties find beneficial.

## Adventure Hooks

Ilvir, Your Lord and Saviour. The PCs meet Brigyne in Tharda. She has travelled
there to conduct business on behalf of the abbot. Brigyne takes a shine to one
of the PCs inviting them back to her room to ‘discuss Ilvir.’ To the PC’s
surprise, she really tries to convert them to follow the Prince of the
Fatherless Multitude.

Hostess. PCs arriving in Ochrynn will find they have the choice of the inn or
hostel. The Smiling Nolah Inn serves fine ale and good food. The owner is a
beautiful middle-aged woman.

Fanatical Believer. The PCs kill some Ivashu. A few months later, they suffer
several attacks by thugs and mercenaries. The trail of silver leads back to a
beautiful woman, their patron. A true believer in Ilvir, she wants retribution
for the murder of his sacred creations.

## Credits

This character is taken from "Friends, Foes, and Followers, Parts 20-21" on
Lythia.com (Writers: Rob Barnes, Kerry Mould; Artist: Richard Luschek; Layout:
Kerry Mould; Art Sponsor: R. Airiq Williams), and is "fanon", a derivative work
of copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 61 is the mean of the HM3 weapon skills Dagger 54, Dagger (Dagger) 68.
- Ritual Peoni 13 as a mystical skill, beside the Peoni affiliation. Piety 6 has
  no SoHL counterpart.
- Ritual Halea 15 as a mystical skill, beside the Halea affiliation. Piety 10
  has no SoHL counterpart.
- Ritual Ilvir 18 as a mystical skill, beside the Ilvir affiliation. Piety 23
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 74 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 52,
  Lovecraft 92, Oratory 52, Unarmed 64.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Pearl necklace.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
