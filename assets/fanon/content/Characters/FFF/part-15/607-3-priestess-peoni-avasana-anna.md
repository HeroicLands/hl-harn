---
shortcode: avasanaanna
name: {full: Avasana Anna}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [cleric]
  gender: female
  species: humanflk
  age: 49
  born: 670.183
  height: '4'' 10"'
  weight: 94 lbs
  frame: scant
  appearance:
    eye_color: hazel
    hair_color: black
    skin_color: dark
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [peoni]}
  packFolder: fffclergy
  occupation: Priestess of Peoni
  items:
    - {key: crobe, model: commons-note-armorgear-crobe}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 2}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 40, skillBase: {value: 10}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 30, skillBase: {value: 10}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 80, skillBase: {value: 10}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 86, skillBase: {value: 9}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 92, skillBase: {value: 13}}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 98, skillBase: {value: 12}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 80, skillBase: {value: 14}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 99, skillBase: {value: 14}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 74, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 74, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Emela"
      system: {shortcode: languageemela, masteryLevel: 70, skillBase: {value: 14}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 90, skillBase: {value: 11}}
    - shortcode: script
      type: skill
      name: "Script: Khruni"
      system: {shortcode: scriptkhruni, masteryLevel: 85, skillBase: {value: 11}}
    - shortcode: peoni
      type: skill
      system: {masteryLevel: 68, skillBase: {value: 13}, ritual: {piety: 93}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 40, skillBase: {value: 10}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 65, skillBase: {value: 15}}}
    - shortcode: animalcraft
      type: skill
      name: Donkey (Animalcraft)
      system: {masteryLevel: 70, skillBase: {value: 12}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 111, skillBase: {value: 11}}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 78, skillBase: {value: 9}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 68, skillBase: {value: 12}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 60, skillBase: {value: 10}}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 84, skillBase: {value: 11}}}
    - {shortcode: law, type: skill, system: {masteryLevel: 60, skillBase: {value: 14}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 111, skillBase: {value: 11}}}
    - {shortcode: peonibaptism, type: invocation}
    - {shortcode: belsirasinstears, type: invocation}
    - {shortcode: peoniblessing, type: invocation}
    - {name: Harbraen’s Well (III), type: invocation, system: {diety: Peoni, circle: 3}}
    - {shortcode: peoniliturgy, type: invocation}
    - {shortcode: peonimarriage, type: invocation}
    - {shortcode: peonipassageofthesoul, type: invocation}
    - {name: Peace of Valon (II), type: invocation, system: {diety: Peoni, circle: 2}}
    - {shortcode: tirralascure, type: invocation}
    - {name: Wooden holy symbol, type: miscgear, system: {quantity: 1}}
  system:
    species: human
    sunsign: nadai
    move: {base: 9}
    abilities:
      strength: {base: 9}
      stamina: {base: 10}
      dexterity: {base: 10}
      agility: {base: 10}
      intelligence: {base: 15}
      aura: {base: 10}
      will: {base: 13}
      eyesight: {base: 7}
      hearing: {base: 8}
      smell: {base: 11}
      voice: {base: 14}
      comeliness: {base: 14}
      morality: {base: 15}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 14}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 86}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 111}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 99}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 92}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-melee, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 111}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 74}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 80}}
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
      name: Mental Conflict
      system: {shortcode: psimentalconflict, masteryLevelBase: 98}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 74}
    - model: commons-sohl-skill-lang
      name: "Language: Emela"
      system: {shortcode: langemela, masteryLevelBase: 70}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 90}
    - model: commons-sohl-skill-script
      name: "Script: Khruni"
      system: {shortcode: scriptkhruni, masteryLevelBase: 85}
    - model: commons-sohl-skill-anmcft
      name: Donkey (Animalcraft)
      system: {shortcode: anmcftdonkeyanimalcraft, masteryLevelBase: 70}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 78}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-herb, system: {masteryLevelBase: 84}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 60}}
    - {name: Peoni, type: affiliation, system: {shortcode: peoni, subType: divine}}
    - name: Peoni
      type: skill
      system:
        subType: mystical
        shortcode: peoni
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 68
    - name: Baptism (II)
      type: mysticalability
      system:
        shortcode: baptismii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 2
    - name: Belsirasin’s Tears (II)
      type: mysticalability
      system:
        shortcode: belsirasinstearsii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 2
    - name: Blessing (II)
      type: mysticalability
      system:
        shortcode: blessingii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 2
    - name: Harbraen’s Well (III)
      type: mysticalability
      system:
        shortcode: harbraenswelliii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 3
    - name: Liturgy (II)
      type: mysticalability
      system:
        shortcode: liturgyii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 2
    - name: Marriage (II)
      type: mysticalability
      system:
        shortcode: marriageii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 2
    - name: Passage of the Soul (II)
      type: mysticalability
      system:
        shortcode: passageofthesoulii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 2
    - name: Peace of Valon (II)
      type: mysticalability
      system:
        shortcode: peaceofvalonii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 2
    - name: Tirrala’s Cure (III)
      type: mysticalability
      system:
        shortcode: tirralascureiii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 3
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
**Social Class**: Unguilded freeman
**Height**: 4 ft 10 in
**Frame**: Scant
**Weight**: 132 lb
**Appearance**: Plain
**Hair Colour**: Black/grey
**Eye Colour**: Hazel
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Priestess
**Apparent Wealth**: Little
**Weapons**: None
**Armor**: None
**Companions**: A scribe and guards of the Order of the Checkered Shield
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 607-3 Priestess Peoni
**Birthday**: 3 Azara 670 (Nadai)
**Appearance**: Age 49, height 4’10”, scant frame (size 4), weight 94 lb, plain appearance, dark complexion, black hair, hazel eyes
**Size**: 4
**Languages**: Hârnic 14/74, Emela 14/70
**Scripts**: Lakise 11/90, Khruni 11/85
**Religion**: Ritual: Peoni 13/68 (!!! ); Piety: 93
**Invocations**: Baptism (II), Belsirasin’s Tears (II), Blessing (II), Harbraen’s Well (III), Liturgy (II), Marriage (II), Passage of the Soul (II), Peace of Valon (II), Tirrala’s Cure (III).
**Armor**: Plain cloth robe, leather shoes.
**Other Equipment**: None.
**Valuables**: 2d in coin, wooden holy symbol
**Notes**: Pelnala Jerom of Borskin, Croaky Pete, and Petros of Sha are mentioned in the Coranan article by Columbia Games.

## Biography

Nialase of Jeredosta was her family’s third daughter. As is her family’s
tradition, she became an acolyte in a Peonian temple at the age of 10. She took
the name of Anna upon entering the priesthood at age 16. Anna rarely has contact
with her family and prefers to think of all of the Thardic Republic’s poor as
her closest relations.

Anna has served in the Coranan temple since 692 and has risen in prominence
within the Order of the Balm of Joy. She is affable, generous, and gregarious,
and always has time for those who need her. She is adapt at finding ways to cut
through politics and find her temple the patrons it needs to be able to feed and
house the poor and tend to the sick.

Anna serves her temple as Avasana, Mistress of Archives and Treasure, and works
well with Pelnala Jerom of Borskin, the high priest of the Coranan temple. He
jokingly calls her “the velvet fist.” She always seems to be in the midst of
some great project. Her most recent is the selection of a devout craftsman or
merchant to receive the Peonian Flower, a special daisy-shaped plaque. The sign
is given to a deserving member of the faith who has fallen on hard times. The
sign is displayed for one year to encourage the congregation to patronize the
honoree’s services, which usually increases their revenue significantly.

Avasana Anna is always willing to speak with visitors, who she usually puts to
work in helping with some task. Her mute scribe and assistant, an acolyte named
Mikial, is very good at protecting her time from those who would waste it. The
Temple of Larani often assigns guards to protect the Avasana when she leaves the
temple. The guards take their job very seriously and can usually be found a
polite distance away, watching with piercing scrutiny any who come near the
Avasana.

## Adventure Hooks

Where Have You Been? Anna has noticed that one of the congregation has not been
attending services. Unable to check up on the family herself, she sends the PCs,
assuring them it’s probably nothing.

Oh No, You Didn’t! Avasana Anna’s been kidnapped and her guards are dead! Mikial
the acolyte seeks out the PCs’ aid. He knows Croaky Pete is holding her, but
Pete swears he’s being set up. The Lia-Kaviar does not take kindly to the PCs’
questions.

Guilt of the Ages. Sister Anna visits the PCs and asks them for a favour. The
Peonian Flower, currently in the possession of Petros of Sha, has been stolen.
She believes Petros sold it and asks the PCs to find it and return it to her
while protecting Petros and his family.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 15" on
Lythia.com (Writer: Rebecca Downey; Artist: Juha Makkonen; Layout: Kerry Mould;
Editor: Brent Bailey; Art Sponsor: Kerry Mould), and is "fanon", a derivative
work of copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Mental Conflict (HM3 psionic, ML 98) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Ritual Peoni 68 as a mystical skill, beside the Peoni affiliation. Piety 93
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 99 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 55, Oratory
  80, Unarmed 40, Foraging 36.
- Invocations are carried as divine incantations at the circle HM3 states,
  tested against the ritual skill named for the deity.
- HM3 gear with no SoHL counterpart, left off the sheet: Wooden holy symbol.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
