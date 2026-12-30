---
shortcode: danaofsomner
name: {full: Dana of Somner}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [cleric]
  gender: female
  species: humanflk
  born: unknown
  height: '5'' 3"'
  weight: 128 lbs
  frame: medium
  appearance: {eye_color: brown, hair_color: blonde, complexion: [], extra_features: []}
  harnworld: {realm: "", ritual: [larani]}
  packFolder: fffclergy
  occupation: Priestess of Larani
  items:
    - {key: crobe, model: commons-note-armorgear-crobe}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - {key: brdswd, model: commons-note-weapongear-brdswd}
    - {key: knsh, model: commons-note-weapongear-knsh}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 43, skillBase: {value: 14}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 37, skillBase: {value: 15}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 35, skillBase: {value: 16}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 29, skillBase: {value: 15}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 24, skillBase: {value: 13}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 37, skillBase: {value: 16}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 40, skillBase: {value: 15}}}
    - {shortcode: agriculture, type: skill, system: {masteryLevel: 28, skillBase: {value: 15}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 22, skillBase: {value: 16}}}
    - {shortcode: law, type: skill, system: {masteryLevel: 31, skillBase: {value: 16}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 75, skillBase: {value: 16}}
    - shortcode: language
      type: skill
      name: "Language: Emela"
      system: {shortcode: languageemela, masteryLevel: 55, skillBase: {value: 16}}
    - shortcode: script
      type: skill
      name: "Script: Khruni"
      system: {masteryLevel: 65, skillBase: {value: 15}}
    - shortcode: larani
      type: skill
      system: {masteryLevel: 81, skillBase: {value: 17}, ritual: {piety: 54}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 78, skillBase: {value: 17}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: club, type: skill, system: {masteryLevel: 32, skillBase: {value: 14}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 37, skillBase: {value: 14}}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 51, skillBase: {value: 14}}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 53, skillBase: {value: 14}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 39, skillBase: {value: 15}}}
    - {shortcode: laranibaptism, type: invocation}
    - {shortcode: laraniblessing, type: invocation}
    - {shortcode: laraniliturgy, type: invocation}
    - {shortcode: laranimarriage, type: invocation}
    - {shortcode: laranipassageofthesoul, type: invocation}
    - {shortcode: bannerofmendiz, type: invocation}
    - {shortcode: courageofmendiz, type: invocation}
    - {shortcode: laranisshield, type: invocation}
    - {shortcode: enduranceofstambrathas, type: invocation}
    - {shortcode: heraldoftheendoflife, type: invocation}
    - {shortcode: shieldofhyvrik, type: invocation}
    - {shortcode: laranidivination, type: invocation}
    - {shortcode: laranitruesight, type: invocation}
  system:
    species: human
    sunsign: feniri
    move: {base: 14}
    abilities:
      strength: {base: 15}
      stamina: {base: 12}
      dexterity: {base: 13}
      agility: {base: 14}
      intelligence: {base: 15}
      aura: {base: 14}
      will: {base: 18}
      eyesight: {base: 16}
      hearing: {base: 14}
      smell: {base: 9}
      voice: {base: 16}
      comeliness: {base: 9}
      morality: {base: 15}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 16}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 37}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 29}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 78}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 35}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 43}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 43}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 37}}
    - {model: commons-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: commons-sohl-mysticalability-sprt}
    - {model: commons-sohl-skill-agri, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 22}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 31}}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 75}
    - model: commons-sohl-skill-lang
      name: "Language: Emela"
      system: {shortcode: langemela, masteryLevelBase: 55}
    - model: commons-sohl-skill-script
      name: "Script: Khruni"
      system: {shortcode: scriptkhruni, masteryLevelBase: 65}
    - {name: Larani, type: affiliation, system: {shortcode: larani, subType: divine}}
    - name: Larani
      type: skill
      system:
        subType: mystical
        shortcode: larani
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 81
    - name: Baptism (II)
      type: mysticalability
      system:
        shortcode: baptismii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 2
    - name: Blessing (II)
      type: mysticalability
      system:
        shortcode: blessingii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 2
    - name: Liturgy (II)
      type: mysticalability
      system:
        shortcode: liturgyii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 2
    - name: Marriage (II)
      type: mysticalability
      system:
        shortcode: marriageii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 2
    - name: Passage of the Soul (II)
      type: mysticalability
      system:
        shortcode: passageofthesoulii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 2
    - name: Banner of Mendiz (II)
      type: mysticalability
      system:
        shortcode: bannerofmendizii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 2
    - name: Courage of Mendiz (II)
      type: mysticalability
      system:
        shortcode: courageofmendizii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 2
    - name: Larani’s Shield (II)
      type: mysticalability
      system:
        shortcode: laranisshieldii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 2
    - name: Endurance of St. Ambrathas (III)
      type: mysticalability
      system:
        shortcode: enduranceofstambrathasiii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 3
    - name: Herald of the End of Life (III)
      type: mysticalability
      system:
        shortcode: heraldoftheendoflifeiii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 3
    - name: Shield of Hyvrik (III)
      type: mysticalability
      system:
        shortcode: shieldofhyvrikiii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 3
    - name: Divination (IV)
      type: mysticalability
      system:
        shortcode: divinationiv
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 4
    - name: Truesight (IV)
      type: mysticalability
      system:
        shortcode: truesightiv
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 4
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
**Apparent Age**: Twenties
**Culture**: Feudal
**Nationality (or Tribe)**: Melderyn
**Social Class**: Freeman
**Height**: 5’ 3”
**Frame**: Average
**Weight**: 128 #
**Appearance**: Plain
**Hair Colour**: Blonde
**Eye Colour**: Brown
**Voice**: Forceful
**Obvious Medical Traits**: None
**Apparent Occupation**: Priestess
**Apparent Wealth**: Some
**Weapons**: Sword
**Armor**: Shield
**Companions**: None
**Other obvious features**: None

# Dossier {#dossier}

**Title**: Priestess of Larani
**Sunsign**: Feniri
**Languages**: Harnic 75, Emela 55
**Scripts**: Khruni 65
**Religion**: Ritual: Larani 81, Piety: 54
**Invocations**: Baptism II, Blessing II, Liturgy II, Marriage II, Passage of the Soul II, Banner of Mendiz II, Courage of Mendiz II, Larani’s Shield II, Endurance of St. Ambrath III, Herald of the End of Life III, Shield of Hyvrik III, Divination IV, Truesight IV
**Armor**: White robe with red lining, good shoes, ceremonial broadsword and shield.
**Notes**: The sheet lists Seamanship 11 in brackets, and the actor leaves it off.

## Biography

Dana is the daughter of a Peonian priest and priestess residing at a manor near
Thay. Dana had always though herself to be destined for Peoni’s service until
the Rape of Thay.

During that horrible event, Dana’s village was attacked by Ivinian raiders. An
Ivinian killed her father and entered the small chapel in search of booty.
Finding none in their humble chaple, he grabbed Dana’s mother and went to rape
her. In that moment, Dana heard her true calling and slew her mother’s attacker
with his own sword.

Since then, Dana has entered the church of Larani and excelled at her studies,
learning the liturgies and rituals of of the goddess, rising to the post of the
bishop’s secretary in spite of her lack of noble connections. The bishop
confides much to Dana and trusts her implicitly.

## Adventure Hooks

St. Melik’s Broadsword: Great news has arrived. Saint Melik’s broadsword and
shield have been found in the hall of an Ivinian lord in Orbaal. The bishop has
commissioned a small party to travel to Orbaal to determine if the sword and
shield are indeed the the holy artifacts of Saint Melik. If they are, Dana is
charged to obtain the relics and return them to the temple in Thay, if possible.
They are to be kept there until an abbey can be built at the old site of Karnal
manor, where Saint Melik fell. If the sword and shield cannot be obtained, Dana
is to return to Thay and inform the Bishop. The party is to consist of Saint
Melik’s heir, Saint Melik’s brother-in-law and a knight of the Lady of Paladins.
Saint Melik’s heir, Alnu, is a lad of 14. He is squired to his uncle, Saint
Melik’s brother-in-law, Sir Leon Enhargen. The bishop has agreed to make Alnu a
bailiff of one of their holdings upon his majority if he relinquishes claims to
the sword, shield and site of Karnal manor. The knight of the Lady of Paladins,
Sir Derak, has apparently ‘distinguished’ himself in the Solori crusade. The
bishop thinks it will be best if he is doing something else during the
campaigning season.

Audience: The PCs need an audience with the bishop of Larani in Thay. They must
convince Dana to make the appointment for them.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- HM3 skill bases are computed from the abilities and the sunsign, because the
  sheet prints mastery levels only.
- Melee 43 is the mean of the HM3 weapon skills Club 32, Dagger 37, Shield 51,
  Sword 53.
- Ritual Larani 81 as a mystical skill, beside the Larani affiliation. Piety 54
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 37 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Oratory 24, Unarmed 42.
- Invocations are carried as divine incantations at the circle HM3 states,
  tested against the ritual skill named for the deity.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
