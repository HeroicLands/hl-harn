---
shortcode: pasunjakkyn
name: {full: Pasun Jakkyn}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [mage]
  gender: male
  species: humanflk
  age: 40
  born: 679.128
  height: '6'' 0"'
  weight: 170 lbs
  frame: medium
  appearance:
    eye_color: blue
    hair_color: blonde
    skin_color: fair
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [agrik]}
  packFolder: fffmages
  occupation: Renegade Peleahn
  items:
    - {key: lrobe, model: commons-note-armorgear-lrobe}
    - {key: lleg, model: commons-note-armorgear-lleg}
    - {key: ltvest, model: commons-note-armorgear-ltvest}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - key: shrtswd
      model: commons-note-weapongear-shrtswd
      hm3:
        system:
          assocSkill: "Shortsword (Sword)"
          weaponQuality: 14
          blunt: 6
          edged: 8
          piercing: 8
    - key: dgr
      model: commons-note-weapongear-dgr
      hm3:
        system: {assocSkill: "Dagger (Dagger)", weaponQuality: 13, blunt: 3, edged: 4, piercing: 7}
    - {key: stf, model: commons-note-weapongear-stf, hm3: {system: {assocSkill: "Staff (Spear)"}}}
    - {key: gldcrwn, model: commons-note-miscgear-gldcrwn}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 179}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 57, skillBase: {value: 12}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 64, skillBase: {value: 11}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 59, skillBase: {value: 14}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 74, skillBase: {value: 12}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 46, skillBase: {value: 11}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 49, skillBase: {value: 11}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 47, skillBase: {value: 14}}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 59, skillBase: {value: 14}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 23, skillBase: {value: 11}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 46, skillBase: {value: 13}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 32, skillBase: {value: 10}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 93, skillBase: {value: 13}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 94, skillBase: {value: 12}}
    - shortcode: agrik
      type: skill
      system: {masteryLevel: 14, skillBase: {value: 14}, ritual: {piety: 17}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 68, skillBase: {value: 13}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 57, skillBase: {value: 12}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 77, skillBase: {value: 15}}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 62, skillBase: {value: 12}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 61, skillBase: {value: 12}}}
    - shortcode: dagger
      type: skill
      name: Dagger (Dagger)
      system: {shortcode: daggerdagger, masteryLevel: 82, skillBase: {value: 12}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 69, skillBase: {value: 13}}}
    - shortcode: sword
      type: skill
      name: Shortsword (Sword)
      system: {shortcode: shortswordsword, masteryLevel: 98, skillBase: {value: 13}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 43, skillBase: {value: 10}}}
    - shortcode: spear
      type: skill
      name: Staff (Spear)
      system: {shortcode: staffspear, masteryLevel: 46, skillBase: {value: 10}}
    - {shortcode: alchemy, type: skill, system: {masteryLevel: 48, skillBase: {value: 14}}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 45, skillBase: {value: 10}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 62, skillBase: {value: 14}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 35, skillBase: {value: 11}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 30, skillBase: {value: 11}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 33, skillBase: {value: 13}}}
    - {shortcode: metalcraft, type: skill, system: {masteryLevel: 18, skillBase: {value: 12}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 28, skillBase: {value: 12}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 41, skillBase: {value: 11}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 18, skillBase: {value: 11}}}
    - {shortcode: peleahn, type: skill, system: {masteryLevel: 76, skillBase: {value: 19}}}
    - {shortcode: neutral, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - shortcode: clairvoyance
      type: psionic
      name: Clairvoyance (F1)
      system: {masteryLevel: 79, skillBase: {value: 15}}
    - shortcode: psychometry
      type: psionic
      name: Psychometry (F3)
      system: {masteryLevel: 69, skillBase: {value: 15}}
    - {shortcode: sphereofshanakar, type: spell}
    - {shortcode: skinoflexesh, type: spell}
    - {shortcode: orbofzatara, type: spell}
    - {shortcode: seaoffire, type: spell}
    - {name: Bolts of Dag (IV), type: spell, system: {convocation: Peleahn, level: 4}}
    - {shortcode: dispell, type: spell}
    - {shortcode: maintain, type: spell}
    - {shortcode: attune, type: spell}
    - {shortcode: charge, type: spell}
    - {shortcode: ward, type: spell}
    - {shortcode: focus, type: spell}
    - {name: Well of Anasirion (III), type: spell, system: {convocation: Neutral, level: 3}}
    - name: Linen Cloak
      type: armorgear
      system:
        material: Linen
        locations: [Upper Arm, Shoulder, Thorax, Abdomen, Hip]
        isEquipped: false
    - {name: Personal grimoire, type: miscgear, system: {quantity: 1}}
    - name: Scrolls with unique Peleahn spells Pasun stole from other Satia-Mavari
      type: miscgear
      system: {quantity: 3, notes: GM’s discretion}
    - name: Peleahn focus +8
      type: miscgear
      system: {quantity: 1, notes: Steel striker on a necklace}
  system:
    species: human
    sunsign: angberelius
    move: {base: 15}
    abilities:
      strength: {base: 11}
      stamina: {base: 11}
      dexterity: {base: 9}
      agility: {base: 15}
      intelligence: {base: 14}
      aura: {base: 17}
      will: {base: 12}
      eyesight: {base: 12}
      hearing: {base: 9}
      smell: {base: 11}
      voice: {base: 13}
      comeliness: {base: 7}
      morality: {base: 4}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 4}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 13}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 49}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 57}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 46}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 62}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 47}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 59}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 77}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-ridg, system: {masteryLevelBase: 62}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 74}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 41}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 46}}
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
      system: {shortcode: psimentalconflict, masteryLevelBase: 59}
    - model: commons-sohl-skill-spirit
      name: Clairvoyance
      system: {shortcode: psiclairvoyance, masteryLevelBase: 79}
    - model: commons-sohl-skill-spirit
      name: Psychometry
      system: {shortcode: psipsychometry, masteryLevelBase: 69}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 93}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 94}
    - {model: commons-sohl-mysticalability-alch, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-mtlc, system: {masteryLevelBase: 18}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 18}}
    - {model: commons-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Agrik, type: affiliation, system: {shortcode: agrik, subType: divine}}
    - name: Agrik
      type: skill
      system:
        subType: mystical
        shortcode: agrik
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 14
    - {name: Peleahn, type: affiliation, system: {shortcode: peleahn, subType: arcane}}
    - name: Peleahn
      type: skill
      system:
        subType: mystical
        shortcode: peleahn
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 76
    - {name: Neutral, type: affiliation, system: {shortcode: neutral, subType: arcane}}
    - name: Neutral
      type: skill
      system:
        subType: mystical
        shortcode: neutral
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 60
    - name: Sphere of Shanakar (I)
      type: mysticalability
      system:
        shortcode: sphereofshanakari
        subType: arcaneincantation
        assocSkillCode: peleahn
        assocAffiliationCode: peleahn
        levelBase: 1
    - name: Skin of Lexesh (II)
      type: mysticalability
      system:
        shortcode: skinoflexeshii
        subType: arcaneincantation
        assocSkillCode: peleahn
        assocAffiliationCode: peleahn
        levelBase: 2
    - name: Orb of Zatara (III)
      type: mysticalability
      system:
        shortcode: orbofzataraiii
        subType: arcaneincantation
        assocSkillCode: peleahn
        assocAffiliationCode: peleahn
        levelBase: 3
    - name: Sea of Fire (IV)
      type: mysticalability
      system:
        shortcode: seaoffireiv
        subType: arcaneincantation
        assocSkillCode: peleahn
        assocAffiliationCode: peleahn
        levelBase: 4
    - name: Bolts of Dag (IV)
      type: mysticalability
      system:
        shortcode: boltsofdagiv
        subType: arcaneincantation
        assocSkillCode: peleahn
        assocAffiliationCode: peleahn
        levelBase: 4
    - name: Dispell (I)
      type: mysticalability
      system:
        shortcode: dispelli
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 1
    - name: Maintain (I)
      type: mysticalability
      system:
        shortcode: maintaini
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 1
    - name: Attune (II)
      type: mysticalability
      system:
        shortcode: attuneii
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 2
    - name: Charge (II)
      type: mysticalability
      system:
        shortcode: chargeii
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 2
    - name: Ward (II)
      type: mysticalability
      system:
        shortcode: wardii
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 2
    - name: Focus (III)
      type: mysticalability
      system:
        shortcode: focusiii
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 3
    - name: Well of Anasirion (III)
      type: mysticalability
      system:
        shortcode: wellofanasirioniii
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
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
**Sex**: Male
**Apparent Age**: Middle aged
**Culture**: Feudal
**Social Class**: Noble
**Height**: 6 ft 0 in
**Frame**: Medium
**Weight**: 170 lb
**Appearance**: Plain
**Hair Colour**: Blond
**Eye Colour**: Blue
**Voice**: Pleasant
**Obvious Medical Traits**: Missing left hand, burn scars past the elbow on the left arm
**Apparent Occupation**: Not obvious
**Apparent Wealth**: Wealthy
**Weapons**: Shortsword and dagger
**Armor**: None
**Companions**: None
**Other obvious features**: Staff carved with skulls

# Dossier {#dossier}

**Title**: FFF 709-1 Renegade Peleahn
**Birthday**: 8 Larane 679 (Angberelius)
**Appearance**: Age 40, height 6’ 0”, medium frame, weight 170 lb, plain appearance, fair complexion, blond hair, blue eyes
**Medical/Psyche**: Missing left arm below elbow, Ophidiophobia (Mild, WILL x 5)
**Size**: 7
**Languages**: Hârnic 13/93
**Scripts**: Lakise 12/94
**Religion**: Ritual: Agrik 14/14; Piety: 17
**Convocations**: Peleahn 19/76 (3 stars), Neutral 15/60
**Spells**: Peleahn: Sphere of Shanakar I, Skin of Lexesh II, Orb of Zatara III, Sea of Fire IV, Bolts of Dag IV; Neutral: Dispell I, Maintain I, Attune II, Charge II, Ward II, Focus III, Well of Anasirion III
**Psionics**: Clairvoyance 15/79, Psychometry 15/69
**Armor**: Fine linen robe with leggings and cloak, leather vest and shoes. High quality shortsword and matching dagger (each WQ +2), and the Staff of Skulls (Fount of Power, capacity 12, with permanent resurge).
**Other Equipment**: His personal grimoire and three scrolls with unique Peleahn spells Pasun stole from other Satia-Mavari (GM’s discretion)
**Valuables**: £1 in gold, 179d in silver in a money pouch, Peleahn focus +8 (steel striker on a necklace)
**Notes**:

## Biography

The third son of the lord of Bendry Manor in Rethem, Pasun had a strange aura
about him even as a child. The family’s Agrikan chaplain suspected he might have
supernatural powers, because despite his young age he knew things he shouldn’t,
such as secrets and discussions for which he was not present. The priest
convinced his father to take him to a small, covert Peleahn chantry when he
reached his fourteenth birthday.

Pasun showed promise and was taken on by one of the masters. He excelled at his
studies, but chafed at the restrictions of the Shek P’var. He had impressive
natural psionic abilities in clairvoyance and psychometry. He was sanctioned
several times for using clairvoyance to learn spells before they were
“deserved,” including one spell that misfired, consuming his left hand in
flames. However, his master knew that Pasun's psionic talents would be
exceptionally useful to the chantry if he could be tamed.

Once elevated to the rank of Satia-Mavari (journeyman), Pasun headed out into
the world. During his travels, he encountered Aledro, another Shek P’var. The
man had a powerful and unique magic item, the Staff of Skulls. Pasun managed to
touch it without Aledro being aware. His psychometry flooded him with haunting
visions of the souls sacrificed in the making of the staff.

The staff whispered to Pasun in his dreams; he became obsessed with obtaining
it. He used his powers to spy on Aledro. One night, while the man slept, Pasun
snuck into his home and stabbed him to death. He took the staff and Aledro’s
grimoire. Since taking possession of the artefact, Pasun’s character flaws have
gotten progressively worse. There is no act of depravity that is beyond him now.
He used his psychometry and clairvoyance to hunt down and kill every member of
his chantry, stealing their unique spells. When word of his deeds reached the
White Hand, he was declared renegade. So far, he has managed to evade capture
and he will kill to keep it that way.

## Adventure Hooks

You Have What I Want. One of the PCs has a spell or an artefact that Pasun
wants. He will use his psionic and magical powers to give himself every
advantage. Pasun is also an exceptionally skilled swordsman. He is perfectly
comfortable dispatching his victim with mundane means if it suits his purpose.

Dangerous Quarry. The PCs are hired to find someone. He is missing his left
hand, and is bearing a morbid staff carved with skulls. The employer can only
give a vague area where he might be. If the PCs locate him, they are not to
approach, but keep him under observation and send word to their employer. They
are warned; their quarry is very dangerous.

## Credits

This character is taken from "Friends, Foes, and Followers, Parts 17 and 18" on
Lythia.com (Writer: Kerry Mould; Artist: Richard Luschek; Layout: Kerry Mould;
Art Sponsor: Patrick Nilsson), and is "fanon", a derivative work of copyrighted
material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 66 is the mean of the HM3 weapon skills Dagger 61, Dagger (Dagger) 82,
  Sword 69, Shortsword (Sword) 98, Spear 43, Staff (Spear) 46.
- Mental Conflict (HM3 psionic, ML 59) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Clairvoyance (HM3 psionic, ML 79) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Psychometry (HM3 psionic, ML 69) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Ritual Agrik 14 as a mystical skill, beside the Agrik affiliation. Piety 17
  has no SoHL counterpart.
- Convocation Peleahn 76 as a mystical skill, beside the Peleahn affiliation.
- Convocation Neutral 60 as a mystical skill, beside the Neutral affiliation.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 46 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 64, Oratory
  23, Unarmed 57, Foraging 35.
- Spells are carried as arcane incantations at the level HM3 states, tested
  against the convocation skill.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Linen Cloak, Personal
  grimoire, Scrolls with unique Peleahn spells Pasun stole from other
  Satia-Mavari, Peleahn focus +8.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
