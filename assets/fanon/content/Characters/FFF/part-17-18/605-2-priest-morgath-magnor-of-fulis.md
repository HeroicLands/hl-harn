---
shortcode: magnoroffulis
name: {full: Magnor of Fulis}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [cleric]
  gender: male
  species: humanflk
  age: 27
  born: 692.56
  height: '5'' 10"'
  weight: 144 lbs
  frame: light
  appearance:
    eye_color: hazel
    hair_color: brown
    skin_color: fair
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [morgath]}
  packFolder: fffclergy
  occupation: Priest of Morgath
  items:
    - {key: cleg, model: commons-note-armorgear-cleg}
    - {key: ctunic, model: commons-note-armorgear-ctunic}
    - {key: crobe, model: commons-note-armorgear-crobe}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - key: dgr
      model: commons-note-weapongear-dgr
      hm3: {system: {assocSkill: "Dagger (Dagger)", weaponQuality: 15}}
    - {key: pursebuckram, model: commons-note-containergear-pursebuckram, name: "Coin purse"}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 89}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 57, skillBase: {value: 14}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 73, skillBase: {value: 12}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 55, skillBase: {value: 12}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 47, skillBase: {value: 11}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 56, skillBase: {value: 12}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 69, skillBase: {value: 13}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 62, skillBase: {value: 13}}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 51, skillBase: {value: 12}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 58, skillBase: {value: 12}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 49, skillBase: {value: 11}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 82, skillBase: {value: 12}}
    - shortcode: language
      type: skill
      name: "Language: Ormauk"
      system: {shortcode: languageormauk, masteryLevel: 60, skillBase: {value: 12}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: script
      type: skill
      name: "Script: Nuvesarl"
      system: {shortcode: scriptnuvesarl, masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: morgath
      type: skill
      system: {masteryLevel: 65, skillBase: {value: 13}, ritual: {piety: 55}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 60, skillBase: {value: 11}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 62, skillBase: {value: 12}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 67, skillBase: {value: 11}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 62, skillBase: {value: 11}}}
    - shortcode: dagger
      type: skill
      name: Dagger (Dagger)
      system: {shortcode: daggerdagger, masteryLevel: 84, skillBase: {value: 11}}
    - {shortcode: agriculture, type: skill, system: {masteryLevel: 60, skillBase: {value: 14}}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 40, skillBase: {value: 12}}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 49, skillBase: {value: 13}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 68, skillBase: {value: 14}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 29, skillBase: {value: 11}}}
    - {shortcode: hidework, type: skill, system: {masteryLevel: 57, skillBase: {value: 13}}}
    - shortcode: hidework
      type: skill
      name: Human Skin (Hidework)
      system: {shortcode: humanskinhidework, masteryLevel: 74, skillBase: {value: 13}}
    - {shortcode: law, type: skill, system: {masteryLevel: 28, skillBase: {value: 12}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 36, skillBase: {value: 13}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 72, skillBase: {value: 15}}}
    - {shortcode: tarotry, type: skill, system: {masteryLevel: 43, skillBase: {value: 13}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 52, skillBase: {value: 14}}}
    - shortcode: woodcraft
      type: skill
      name: Masks (Woodcraft)
      system: {masteryLevel: 37, skillBase: {value: 12}}
    - {shortcode: morgathbaptism, type: invocation}
    - {shortcode: morgathblessing, type: invocation}
    - {shortcode: morgathcommune, type: invocation}
    - {shortcode: morgathliturgy, type: invocation}
    - {shortcode: morgathmarriage, type: invocation}
    - {shortcode: morgathpassageofthesoul, type: invocation}
    - {shortcode: speakwithdead, type: invocation}
    - {shortcode: necrosy, type: invocation}
    - {shortcode: cloakofklyss, type: invocation}
    - {shortcode: klysscommand, type: invocation}
    - {shortcode: throatofklyss, type: invocation}
    - {name: Silver holy symbol, type: miscgear, system: {quantity: 1, value: 75}}
    - name: Wax paper package containing 12 Potion of Right fanosel lozenges
      type: miscgear
      system: {quantity: 1}
  system:
    species: human
    sunsign: aralius
    move: {base: 11}
    abilities:
      strength: {base: 14}
      stamina: {base: 10}
      dexterity: {base: 10}
      agility: {base: 11}
      intelligence: {base: 15}
      aura: {base: 13}
      will: {base: 11}
      eyesight: {base: 13}
      hearing: {base: 12}
      smell: {base: 15}
      voice: {base: 11}
      comeliness: {base: 12}
      morality: {base: 4}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 4}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 11}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 69}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 57}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 58}}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 62}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 73}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 67}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 49}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 47}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 72}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 56}}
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
      system: {shortcode: psimentalconflict, masteryLevelBase: 51}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 82}
    - model: commons-sohl-skill-lang
      name: "Language: Ormauk"
      system: {shortcode: langormauk, masteryLevelBase: 60}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 83}
    - model: commons-sohl-skill-script
      name: "Script: Nuvesarl"
      system: {shortcode: scriptnuvesarl, masteryLevelBase: 83}
    - {model: commons-sohl-skill-agri, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 49}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 29}}
    - {model: commons-sohl-skill-hide, system: {masteryLevelBase: 57}}
    - model: commons-sohl-skill-hide
      name: Human Skin (Hidework)
      system: {shortcode: hidehumanskinhidework, masteryLevelBase: 74}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-mysticalability-tarot, system: {masteryLevelBase: 43}}
    - model: commons-sohl-skill-wood
      name: Masks (Woodcraft)
      system: {shortcode: woodmaskswoodcraft, masteryLevelBase: 37}
    - {model: commons-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Morgath, type: affiliation, system: {shortcode: morgath, subType: divine}}
    - name: Morgath
      type: skill
      system:
        subType: mystical
        shortcode: morgath
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 65
    - name: Baptism (II)
      type: mysticalability
      system:
        shortcode: baptismii
        subType: divineincantation
        assocSkillCode: morgath
        assocAffiliationCode: morgath
        levelBase: 2
    - name: Blessing (II)
      type: mysticalability
      system:
        shortcode: blessingii
        subType: divineincantation
        assocSkillCode: morgath
        assocAffiliationCode: morgath
        levelBase: 2
    - name: Commune (II)
      type: mysticalability
      system:
        shortcode: communeii
        subType: divineincantation
        assocSkillCode: morgath
        assocAffiliationCode: morgath
        levelBase: 2
    - name: Liturgy (II)
      type: mysticalability
      system:
        shortcode: liturgyii
        subType: divineincantation
        assocSkillCode: morgath
        assocAffiliationCode: morgath
        levelBase: 2
    - name: Marriage (II)
      type: mysticalability
      system:
        shortcode: marriageii
        subType: divineincantation
        assocSkillCode: morgath
        assocAffiliationCode: morgath
        levelBase: 2
    - name: Passage of the Soul (II)
      type: mysticalability
      system:
        shortcode: passageofthesoulii
        subType: divineincantation
        assocSkillCode: morgath
        assocAffiliationCode: morgath
        levelBase: 2
    - name: Speak with Dead (II)
      type: mysticalability
      system:
        shortcode: speakwithdeadii
        subType: divineincantation
        assocSkillCode: morgath
        assocAffiliationCode: morgath
        levelBase: 2
    - name: Necrosy (II)
      type: mysticalability
      system:
        shortcode: necrosyii
        subType: divineincantation
        assocSkillCode: morgath
        assocAffiliationCode: morgath
        levelBase: 2
    - name: Cloak of Klyss (III)
      type: mysticalability
      system:
        shortcode: cloakofklyssiii
        subType: divineincantation
        assocSkillCode: morgath
        assocAffiliationCode: morgath
        levelBase: 3
    - name: Klyss’ Command (III)
      type: mysticalability
      system:
        shortcode: klysscommandiii
        subType: divineincantation
        assocSkillCode: morgath
        assocAffiliationCode: morgath
        levelBase: 3
    - name: Throat of Klyss (III)
      type: mysticalability
      system:
        shortcode: throatofklyssiii
        subType: divineincantation
        assocSkillCode: morgath
        assocAffiliationCode: morgath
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
**Apparent Age**: Adult
**Culture**: Imperial
**Social Class**: Freeman (unguilded)
**Height**: 5 ft 10 in
**Frame**: Light
**Weight**: 144 lb
**Appearance**: Average
**Hair Colour**: Brown
**Eye Colour**: Hazel
**Voice**: Average
**Obvious Medical Traits**: None
**Apparent Occupation**: Priest
**Apparent Wealth**: Moderate
**Weapons**: Dagger
**Armor**: None
**Companions**: None
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 605-2 Priest Morgath
**Birthday**: 26 Peonu 692 (Aralius)
**Appearance**: Age 27, height 5’ 10”, light frame, weight 144 lb, average appearance, fair complexion, brown hair, hazel eyes
**Medical/Psyche**: Addict (Fanosel), Pyromania (Mild WILL x 5)
**Size**: 6
**Languages**: Hârnic 12/82, Ormauk 12/60
**Scripts**: Lakise 13/83, Nuvesarl 13/83
**Religion**: Ritual: Morgath 13/65 (3 stars); Piety: 55
**Invocations**: Baptism II, Blessing II, Commune II, Liturgy II, Marriage II, Passage of the Soul II, Speak with Dead II, Necrosy II, Cloak of Klyss III, Klyss’ Command III, Throat of Klyss III
**Armor**: Cloth leggings, tunic, and hooded robes, leather shoes, and wavy dagger (WQ +4).
**Other Equipment**: Coin purse
**Valuables**: 89d in silver in a money pouch, silver holy symbol (75d), a wax paper package containing 12 Potion of Right fanosel lozenges
**Notes**:

## Biography

Magnor was born into an impoverished freeborn farm family in the Thardic
Republic. No matter what his father did, he could not get ahead. Their clan’s
‘patron,’ a member of Clan Holsine, was little better than a slave owner. Magnor
was determined he would not spend the rest of his days toiling for others.
During a visit to Coranan, young Magnor heard a Morgathian street sermon. He
learned that Morgathians seek to abolish all established orders and return to a
world where each man measured by his abilities, not his birth. Magnor was
hooked.

Although already 16, he sought out the temple and asked to join. Unable to pay
much, he was trained by an acolyte and took the Kenat-Retsa (passage ritual).
The more he learned, the more he wanted to know. He applied and was accepted as
an acolyte. Although average in most respects, Magnor's strength and
intelligence has served him well. He connived, deceived, and murdered his way to
the position of Khala-Zhada, Master of Discipline for the Coranan temple, an
impressive accomplishment for one so young.

As Khala-Zhada, Magnor is responsible for temple security. The handful of
acolytes he commands are particularly adept at violence and serve as the
temple's leg-breakers. He also has several spies and informants, mostly among
the laity.

Magnor desperately wants to learn the rituals of the undead, specifically
Myvria’s Kiss. He is well aware of the bargain one strikes to become an Amorvrin
and he is ready to make it. This is in part because Magnor is already addicted
to fanosel. Extreme caution, in part brought on mild paranoia from the drug, has
kept this secret from the other priests. Magnor is unaware that the Khidarmur
(High Priest) is not only aware of his addiction, but controls his supplier and
has the apothecary vary the strength of the lozenges in order to manipulate him.
The high priest is pleased with Magnor’s addiction, as it makes him easier to
control and reduces the Master of Discipline’s ability to effectively plot and
scheme against him.

## Adventure Hooks

Looking For A Fix. Magnor’s regular supplier of fanosel has disappeared. Because
his use of the drug is secret, he can’t just buy it openly; the priest is
getting desperate. One of his spies informed him that the PCs have come into
some fanosel as part of a previous adventure. He will try and steal it to avoid
revealing his addiction.

On The Run. Under the influence of fanosel, Magnor foolishly tried to kill the
high priest. He failed, but managed to escape. Now, he is on the run. He can be
found almost anywhere on Hârn, but his addiction to fanosel is his undoing. He
is constantly searching for more.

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
- Melee 73 is the mean of the HM3 weapon skills Dagger 62, Dagger (Dagger) 84.
- Mental Conflict (HM3 psionic, ML 51) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Ritual Morgath 65 as a mystical skill, beside the Morgath affiliation. Piety
  55 has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 58 as
  Discourse; Hidework 57 as Hideworking; Human Skin (Hidework) 74 as
  Hideworking; Masks (Woodcraft) 37 as Woodworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 73, Oratory
  52, Unarmed 62, Weatherlore 52.
- Invocations are carried as divine incantations at the circle HM3 states,
  tested against the ritual skill named for the deity.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Silver holy symbol, Wax
  paper package containing 12 Potion of Right fanosel lozenges.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
