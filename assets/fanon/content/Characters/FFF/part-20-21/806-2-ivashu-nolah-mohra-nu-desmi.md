---
shortcode: mohranudesmi
name: {full: Mohra-Nu-Desmi}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [warrior]
  gender: none
  species: nolah
  age: 146
  born: 573.314
  height: '7'' 0"'
  weight: 230 lbs
  frame: medium
  appearance: {eye_color: grey, complexion: [], extra_features: []}
  harnworld: {realm: "", ritual: [ilvir]}
  packFolder: fffnonhumans
  occupation: Nolah
  items:
    - key: clb
      model: commons-note-weapongear-clb
      hm3: {system: {assocSkill: "Club (Club)", blunt: 8, piercing: -1}}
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
    - {shortcode: acrobatics, type: skill, system: {masteryLevel: 57, skillBase: {value: 18}}}
    - {shortcode: climbing, type: skill, system: {masteryLevel: 84, skillBase: {value: 15}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 89, skillBase: {value: 15}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 74, skillBase: {value: 18}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 80, skillBase: {value: 16}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 87, skillBase: {value: 21}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 61, skillBase: {value: 13}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 68, skillBase: {value: 16}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 46, skillBase: {value: 14}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 25, skillBase: {value: 8}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 51, skillBase: {value: 11}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 45, skillBase: {value: 9}}}
    - shortcode: language
      type: skill
      name: "Language: Ivashi"
      system: {masteryLevel: 61, skillBase: {value: 11}}
    - shortcode: language
      type: skill
      name: "Language: Old Jarinese"
      system: {shortcode: languageoldjarinese, masteryLevel: 61, skillBase: {value: 11}}
    - shortcode: language
      type: skill
      name: "Language: Old Harnic"
      system: {shortcode: languageoldharnic, masteryLevel: 61, skillBase: {value: 11}}
    - shortcode: ilvir
      type: skill
      system: {masteryLevel: 11, skillBase: {value: 11}, ritual: {piety: 14}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 66, skillBase: {value: 15}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 76, skillBase: {value: 17}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 104, skillBase: {value: 20}}}
    - {shortcode: club, type: skill, system: {masteryLevel: 56, skillBase: {value: 13}}}
    - shortcode: club
      type: skill
      name: Club (Club)
      system: {shortcode: clubclub, masteryLevel: 72, skillBase: {value: 13}}
    - {shortcode: fishing, type: skill, system: {masteryLevel: 68, skillBase: {value: 15}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 67, skillBase: {value: 15}}}
    - {shortcode: hunting, type: skill, system: {masteryLevel: 58, skillBase: {value: 18}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 54, skillBase: {value: 13}}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 76, skillBase: {value: 15}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 73, skillBase: {value: 16}}}
    - shortcode: charm
      type: psionic
      name: Charm (F1)
      system: {masteryLevel: 75, skillBase: {value: 14}}
    - shortcode: sensitivity
      type: psionic
      name: Sensitivity (F1)
      system: {masteryLevel: 63, skillBase: {value: 14}}
    - {name: Enchanted Jarin silver bowl, type: miscgear, system: {quantity: 1}}
    - name: Natural armor
      type: armorgear
      system:
        material: Natural
        locations:
          - Skull
          - Face
          - Neck
          - Shoulder
          - Upper Arm
          - Elbow
          - Forearm
          - Hand
          - Thorax
          - Abdomen
          - Hip
          - Groin
          - Thigh
          - Knee
          - Calf
          - Foot
        protection: {blunt: 9, edged: 7, piercing: 5, fire: 6}
    - {shortcode: HndArm, type: weapongear, system: {blunt: 4}}
    - {shortcode: FtLgKn, type: weapongear, system: {blunt: 4}}
    - {shortcode: Head, type: weapongear, system: {blunt: 4}}
  system:
    species: nolah
    sunsign: masara
    move: {base: 20}
    abilities:
      strength: {base: 13}
      stamina: {base: 21}
      dexterity: {base: 12}
      agility: {base: 20}
      intelligence: {base: 15}
      aura: {base: 14}
      will: {base: 13}
      eyesight: {base: 13}
      hearing: {base: 16}
      smell: {base: 18}
      voice: {base: 5}
      comeliness: {base: 5}
      morality: {base: 8}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 5}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 5}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 84}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 51}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 46}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 74}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 64}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 104}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 80}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 54}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {masteryLevelBase: 87}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 61}}
    - {model: commons-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: commons-sohl-mysticalability-sprt}
    - model: commons-sohl-skill-spirit
      name: Charm
      system: {shortcode: psicharm, masteryLevelBase: 75}
    - model: commons-sohl-skill-spirit
      name: Sensitivity
      system: {shortcode: psisensitivity, masteryLevelBase: 63}
    - {model: commons-sohl-skill-acro, system: {masteryLevelBase: 57}}
    - model: commons-sohl-skill-lang
      name: "Language: Ivashi"
      system: {shortcode: langivashi, masteryLevelBase: 61}
    - model: commons-sohl-skill-lang
      name: "Language: Old Jarinese"
      system: {shortcode: langoldjarinese, masteryLevelBase: 61}
    - model: commons-sohl-skill-lang
      name: "Language: Old Harnic"
      system: {shortcode: langoldharnic, masteryLevelBase: 61}
    - {model: commons-sohl-skill-fish, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-trak, system: {masteryLevelBase: 76}}
    - {name: Ilvir, type: affiliation, system: {shortcode: ilvir, subType: divine}}
    - name: Ilvir
      type: skill
      system:
        subType: mystical
        shortcode: ilvir
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 11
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

**Species**: Nolah
**Sex**: Neuter
**Apparent Age**: Unknown
**Culture**: Ivashu
**Social Class**: N/A
**Height**: 7 ft 0 in
**Frame**: Medium
**Weight**: 230 lb
**Appearance**: Frightening
**Hair Colour**: None
**Eye Colour**: Grey
**Voice**: Unpleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: N/A
**Apparent Wealth**: None
**Weapons**: Club
**Armor**: None
**Companions**: None
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 806-2 Ivashu Nolah
**Birthday**: 14 Navek 573 (Masara)
**Appearance**: Age 146, height 7’ 0”, medium frame, weight 230 lb, ugly appearance, grey complexion, no hair, grey eyes
**Medical/Psyche**: None
**Size**: 8
**Languages**: Ivashi 11/61, Old Jarinese 11/61, Old Hârnic 11/61
**Religion**: Ritual: Ilvir 11/11; Piety: 14
**Psionics**: Charm 14/75 (★★★), Sensitivity 14/63
**Armor**: Club with helmet tied to it.
**Other Equipment**: None
**Valuables**: Enchanted Jarin silver bowl
**Notes**: The Nolah’s primary hunting method is to Charm a single victim: roll 3d6; if the roll exceeds the victim’s WIL, they will come to the Nolah’s lair and submit. The Charm has a range of one league, provided the Nolah can see or hear the victim. Their prey is any animal up to the size of a horse, but they also enjoy human flesh. [From COL #4611 Ivashu, page 8]

## Biography

A nolah named Mohra-Nu-Desmi (“Falling Twelve Echoes” in Ivashi) resides in the
cavern where the Brooder’s Stream enters Araka-Kalai. Solitary by nature, it is
uneasy and insecure around others (even other Ivashu), preferring to spend its
time alone. It is very familiar with the cave system and can often be found
wandering throughout the upper caverns and nearby surface areas in search of
food. A powerful swimmer and resistant to cold, when possible it moves from area
to area by water.

While its name is known to the clerics of the Dark Order and some in the Order
of the Ochre Womb, many of the clerics and pilgrims who have encountered the
nolah believe it to be the reincarnation of Hasbod [see Araka-Kalai, The Church,
location #6]; a perception Mohra-Nu-Desmi feels little need to correct.

While indifferent to most of the odds and ends that litter its cavern, the nolah
cherishes one item: an enchanted 12” diameter silver bowl engraved with an
elaborate Jarin knotwork pattern. The spirit of a Jarin princess named Aoine is
bound to the bowl; if it is filled with clear water, an attuned user who gazes
into it can communicate telepathically with her. Mohra-Nu-Desmi has become
deeply attached to Aoine and will fiercely defend the bowl.

The nolah is quite clever and capable of making cunning plans. It speaks its
native Ivashi and has learned Old Jarinese and Old Hârnic from Aoine. Should the
bowl be successfully taken (perhaps while Mohra-Nu-Desmi is away from the
cavern), the nolah will pursue its recovery with a singular focus, tracking the
thieves across Hârn and into settled lands if necessary. Attuned and bonded to
the bowl through its psionic sensitivity, Mohra-Nu-Desmi senses when the bowl is
within a league.

## Adventure Hooks

Hunger. Several days have passed since Mohra-Nu-Desmi last ate. It is on the
hunt and it picks up the scent and trail of the PCs. It watches for an
opportunity to charm one of the PCs into its clutches.

Unknown Nemesis. Mohra-Nu-Desmi left its beloved bowl hidden in the Brooder’s
Stream cavern while it went hunting. The PCs happened along while it was gone,
discovered this valuable treasure unattended, and took it. Any psionically
sensitive or Shek-Pvar PCs can tell this is an enchanted item. Upon discovering
the theft of its bowl, the nolah is positively frantic and is now on the hunt to
recover it and then eat the heart of whoever took it.

Enemy Of My Enemy. The nolah despises gargun and will only eat them if nothing
else is available. The PCs are ambushed and badly outnumbered by a group of
gargu-hyeka from Huxuth. Mohra-Nu-Desmi makes a surprise attack from behind,
saving the PCs.

## Credits

This character is taken from "Friends, Foes, and Followers, Parts 20-21" on
Lythia.com (Writers: Rob Barnes, Kerry Mould; Artist: Richard Luschek; Layout:
Kerry Mould; Art Sponsor: Rob Barnes), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 64 is the mean of the HM3 weapon skills Club 56, Club (Club) 72.
- Charm (HM3 psionic, ML 75) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Sensitivity (HM3 psionic, ML 63) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Ritual Ilvir 11 as a mystical skill, beside the Ilvir affiliation. Piety 14
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 51 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 89, Oratory
  25, Unarmed 76, Foraging 67, Hunting 58, Weatherlore 73.
- HM3 gear with no SoHL counterpart, left off the sheet: Enchanted Jarin silver
  bowl, Natural armor, Hand/Arm, Foot/Leg/Knee, Head.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
