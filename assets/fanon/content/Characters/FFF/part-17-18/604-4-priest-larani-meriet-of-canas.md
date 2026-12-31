---
shortcode: merietofcanas
name: {full: Meriet of Canas}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [cleric]
  gender: male
  species: humanflk
  age: 26
  born: 693.104
  height: '5'' 7"'
  weight: 149 lbs
  frame: medium
  appearance:
    eye_color: green
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [larani]}
  packFolder: fffclergy
  occupation: Laranian Priest
  items:
    - {key: crobe, model: commons-note-armorgear-crobe}
    - {key: ctunic, model: commons-note-armorgear-ctunic}
    - {key: cleg, model: commons-note-armorgear-cleg}
    - {key: chood, model: commons-note-armorgear-chood}
    - {key: ltvest, model: commons-note-armorgear-ltvest}
    - {key: rhgntl, model: commons-note-armorgear-rhgntl}
    - {key: ltkboot, model: commons-note-armorgear-ltkboot}
    - key: brdswd
      model: commons-note-weapongear-brdswd
      hm3: {system: {assocSkill: "Broadsword (Sword)"}}
    - {key: dgr, model: commons-note-weapongear-dgr}
    - {key: backpk, model: commons-note-containergear-backpk, name: "Leather backpack"}
    - key: firstaidbagwinstruments
      model: commons-note-miscgear-firstaidbagwinstruments
      name: "Medical kit"
    - {key: tndrbx, model: commons-note-miscgear-tndrbx}
    - {key: soap, model: commons-note-miscgear-soap}
    - {key: needlethread, model: commons-note-miscgear-needlethread}
    - {key: gobletpewt, model: commons-note-miscgear-gobletpewt}
    - {key: platepewte, model: commons-note-miscgear-platepewte}
    - {key: litebdrl, model: commons-note-miscgear-litebdrl}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 137}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 51, skillBase: {value: 12}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 62, skillBase: {value: 12}}}
    - {shortcode: dancing, type: skill, system: {masteryLevel: 35, skillBase: {value: 11}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 46, skillBase: {value: 11}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 36, skillBase: {value: 11}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 45, skillBase: {value: 11}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 60, skillBase: {value: 7}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 77, skillBase: {value: 12}}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 47, skillBase: {value: 11}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 68, skillBase: {value: 13}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 78, skillBase: {value: 14}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 42, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 85, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Emela"
      system: {shortcode: languageemela, masteryLevel: 84, skillBase: {value: 14}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 82, skillBase: {value: 12}}
    - shortcode: script
      type: skill
      name: "Script: Khruni"
      system: {shortcode: scriptkhruni, masteryLevel: 82, skillBase: {value: 12}}
    - shortcode: larani
      type: skill
      system: {masteryLevel: 61, skillBase: {value: 15}, ritual: {piety: 67}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 78, skillBase: {value: 12}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 62, skillBase: {value: 12}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 58, skillBase: {value: 11}}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 98, skillBase: {value: 12}}}
    - {shortcode: club, type: skill, system: {masteryLevel: 54, skillBase: {value: 12}}}
    - shortcode: club
      type: skill
      name: Walking Stick (Club)
      system: {shortcode: walkingstickclub, masteryLevel: 60, skillBase: {value: 12}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 59, skillBase: {value: 11}}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 57, skillBase: {value: 15}}}
    - shortcode: shield
      type: skill
      name: Knight (Shield)
      system: {shortcode: knightshield, masteryLevel: 76, skillBase: {value: 15}}
    - shortcode: shield
      type: skill
      name: Round (Shield)
      system: {shortcode: roundshield, masteryLevel: 60, skillBase: {value: 15}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 72, skillBase: {value: 12}}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 59, skillBase: {value: 15}}}
    - shortcode: sword
      type: skill
      name: Broadsword (Sword)
      system: {shortcode: broadswordsword, masteryLevel: 80, skillBase: {value: 15}}
    - shortcode: sword
      type: skill
      name: Shortsword (Sword)
      system: {shortcode: shortswordsword, masteryLevel: 65, skillBase: {value: 15}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 31, skillBase: {value: 10}}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 25, skillBase: {value: 9}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 54, skillBase: {value: 15}}}
    - shortcode: folklore
      type: skill
      name: Nephshire (Folklore)
      system: {shortcode: nephshirefolklore, masteryLevel: 63, skillBase: {value: 15}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 47, skillBase: {value: 11}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 75, skillBase: {value: 11}}}
    - {name: Horsecraft, type: skill, system: {masteryLevel: 88, skillBase: {value: 13}}}
    - {shortcode: hidework, type: skill, system: {masteryLevel: 33, skillBase: {value: 10}}}
    - {shortcode: law, type: skill, system: {masteryLevel: 50, skillBase: {value: 14}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 55, skillBase: {value: 12}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 69, skillBase: {value: 13}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 28, skillBase: {value: 13}}}
    - {shortcode: laranibaptism, type: invocation}
    - {shortcode: laraniblessing, type: invocation}
    - {shortcode: laranicommune, type: invocation}
    - {shortcode: laraniliturgy, type: invocation}
    - {shortcode: laranimarriage, type: invocation}
    - {shortcode: laranipassageofthesoul, type: invocation}
    - {shortcode: passagetotirithor, type: invocation}
    - {shortcode: valaminsinsight, type: invocation}
    - {shortcode: bandageofstperelyne, type: invocation}
    - {shortcode: heraldoftheendoflife, type: invocation}
    - {shortcode: laranitruthsense, type: invocation}
    - name: Leather Vambraces
      type: armorgear
      system:
        material: Leather
        locations: [Forearm]
        protection: {blunt: 2, edged: 4, piercing: 3, fire: 3}
    - {name: Leather shoulder bag with parchment, type: miscgear, system: {quantity: 1}}
    - {name: Pen, type: miscgear, system: {quantity: 1}}
    - {name: Ink, type: miscgear, system: {quantity: 1}}
    - {name: Small book, type: miscgear, system: {quantity: 1, notes: Holy text}}
    - {name: Food, type: miscgear, system: {quantity: 1}}
    - {name: Oiled canvas tarp, type: miscgear, system: {quantity: 1}}
    - {shortcode: waterskinsm, type: miscgear, name: Wineskin}
    - {name: Laranian holy symbol, type: miscgear, system: {quantity: 1, notes: "Silver, 120d"}}
    - name: Ring with Archbishop of Kaldor coat of arms
      type: miscgear
      system: {quantity: 1, notes: "Silver, 110d"}
    - name: Ring with coat of arms of Clan Caldeth
      type: miscgear
      system: {quantity: 1, notes: "Silver with gold inlay, 225d"}
    - name: Walking Stick
      type: weapongear
      system: {assocSkill: Walking Stick (Club), weight: 3, weaponQuality: 11, blunt: 5}
  system:
    species: human
    sunsign: ahnu
    move: {base: 11}
    abilities:
      strength: {base: 12}
      stamina: {base: 10}
      dexterity: {base: 12}
      agility: {base: 11}
      intelligence: {base: 16}
      aura: {base: 7}
      will: {base: 13}
      eyesight: {base: 9}
      hearing: {base: 8}
      smell: {base: 5}
      voice: {base: 14}
      comeliness: {base: 9}
      morality: {base: 12}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 4}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 5}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 14}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 51}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {masteryLevelBase: 35}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 78}}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 31}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 54}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 78}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 77}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 46}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 64}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 58}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-ridg, system: {masteryLevelBase: 98}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 69}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 45}}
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
      system: {shortcode: psimentalconflict, masteryLevelBase: 47}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 85}
    - model: commons-sohl-skill-lang
      name: "Language: Emela"
      system: {shortcode: langemela, masteryLevelBase: 84}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 82}
    - model: commons-sohl-skill-script
      name: "Script: Khruni"
      system: {shortcode: scriptkhruni, masteryLevelBase: 82}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 25}}
    - model: commons-sohl-skill-folklr
      name: Nephshire (Folklore)
      system: {shortcode: folklrnephshirefolklore, masteryLevelBase: 63}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-hide, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 50}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-miscgear-medsupil, name: Medical kit}
    - {model: commons-sohl-miscgear-sewkit}
    - {name: Larani, type: affiliation, system: {shortcode: larani, subType: divine}}
    - name: Larani
      type: skill
      system:
        subType: mystical
        shortcode: larani
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 61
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
    - name: Commune (II)
      type: mysticalability
      system:
        shortcode: communeii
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
    - name: Passage to Tirithor (II)
      type: mysticalability
      system:
        shortcode: passagetotirithorii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 2
    - name: Valamin’s Insight (II)
      type: mysticalability
      system:
        shortcode: valaminsinsightii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
        levelBase: 2
    - name: Bandage of St. Perelyne (III)
      type: mysticalability
      system:
        shortcode: bandageofstperelyneiii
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
    - name: Truthsense (III)
      type: mysticalability
      system:
        shortcode: truthsenseiii
        subType: divineincantation
        assocSkillCode: larani
        assocAffiliationCode: larani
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
**Culture**: Feudal
**Social Class**: Noble
**Height**: 5 ft 7 in
**Frame**: Average
**Weight**: 149 lb
**Appearance**: Average
**Hair Colour**: Brown
**Eye Colour**: Green
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Laranian Priest
**Apparent Wealth**: Moderate
**Weapons**: Broadsword, walking stick and dagger
**Armor**: None
**Companions**: Other priests and nobles
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 604-4 Priest Larani
**Birthday**: 14 Nolus 693 (Ahnu)
**Appearance**: Age 26, height 5’7”, average frame, weight 149 lb, average appearance, medium complexion, brown hair, green eyes
**Medical/Psyche**: None
**Size**: 6
**Languages**: Hârnic 14/85, Emela 14/84
**Scripts**: Lakise 12/82, Khruni 12/82
**Religion**: Ritual: Larani 15/61 (3 stars); Piety: 67
**Invocations**: Baptism II, Blessing II, Commune II, Liturgy II, Marriage II, Passage of the Soul II, Passage to Tirithor II, Valamin’s Insight II, Bandage of St. Perelyne III, Herald of the End of Life III, Truthsense III
**Armor**: Fine white cloth robe w/ chequered red trim, undertunic, leggings & hood, leather vest (under the robe), decorated vambraces, gauntlets & knee boots; broadsword, walking stick and dagger
**Other Equipment**: Leather shoulder bag with parchment, pen and ink, and a small book (holy text). Leather backpack with medical kit, tinderbox, soap, sewing needles and thread, pewter goblet and plate and food. Oiled canvas tarp and wool blanket bedroll. Wineskin.
**Valuables**: 137d in silver, Laranian holy symbol (silver, 120d), ring with Archbishop of Kaldor coat of arms (silver, 110d), ring with coat of arms of Clan Caldeth (silver with gold inlay, 225d)
**Notes**:

## Biography

Meriet is the youngest of three sons of Bran of Canas, a successful ostler
bonded to the Lady of Paladins Chapterhouse in Jenkald. His family are commoner
Laranians and have a long history of service to the order. Meriet was interested
in becoming a Meken since he was a young boy. With his father’s support and a
reference from their priest, he was accepted as a Meken at the age of 17.

He progressed easily through the first couple of years of his training. He was a
solid recruit but otherwise unremarkable. On a routine patrol up the Silver Way,
a gargun swarm ambushed them. Men were falling left and right, the situation was
dire. Then, eyewitnesses report a strange glow enveloped Meriet. He began to
move like a hardened veteran, slaying more than a dozen gargun in as many
strokes. His charge broke the gargun attack; Meriet had no recollection of his
actions after the battle.

On their return to Jenkald, the chaplain was adamant; Meriet had been touched by
Larani and was destined for greatness. He was released from Meken training and
send to Brynd to be trained as a priest. Meriet didn’t fit in well with the
noble sons and daughters, but he impressed his masters and excelled at his
classes. Promoted to Matakea upon completion of his studies, it was abundantly
clear that he was ill suited to the cloistered life.

The young man first became personal courier for the bishop. Proving himself to
be a loyal and trusted messenger, he was quickly given more sensitive tasks,
including verbally delivering supplementary messages too delicate to write down.
He was promoted to the court of the archbishop’s, and then made chaplain to the
Earl of Vemion. Now in his mid-twenties, Meriet has grown from a simple priest
to a diplomat in robes, the religious equivalent of a herald. He is accustomed
to unusual and "discrete" tasks.

Meriet’s life continues to be touched by strange and supernatural events,
including visitation by saints leading to miraculous healing of a companion and
discovery of a secretly Morgathian noble. These events have had a profound
effect on him and he truly believes Larani is watching and guiding his life.

## Adventure Hooks

Highly Observant Priest: A young Laranian priest arrives in town. He does not
spend much time at the temple; instead, he seems to be taking a great interest
in the PCs and their current mission.

Beset On The Road: The PCs come across a Laranian priest fighting for his life
against several attackers. Although a skilled horseman, he is outnumbered. The
PCs arrive just as his horse is slain and he is thrown. He is carrying important
documents for the church, and those who assist him will be well rewarded.

## Credits

This character is taken from "Friends, Foes, and Followers, Parts 17 and 18" on
Lythia.com (Writer: Kerry Mould; Artist: Richard Luschek; Layout: Kerry Mould;
Art Sponsor: Rob Barnes), and is "fanon", a derivative work of copyrighted
material by Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgement: To Rob Barnes, fellow Hârnwriter and gamemaster of the
Lynnfana Hundred campaign, in which this character appears.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 64 is the mean of the HM3 weapon skills Club 54, Walking Stick (Club)
  60, Dagger 59, Shield 57, Knight (Shield) 76, Round (Shield) 60, Spear 72,
  Sword 59, Broadsword (Sword) 80, Shortsword (Sword) 65.
- Mental Conflict (HM3 psionic, ML 47) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Ritual Larani 61 as a mystical skill, beside the Larani affiliation. Piety 67
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 78 as
  Discourse; Hidework 33 as Hideworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 62, Oratory
  68, Unarmed 62, Foraging 47, Horsecraft 88.
- Invocations are carried as divine incantations at the circle HM3 states,
  tested against the ritual skill named for the deity.
- Gear carried under its HM3 name on the nearest catalogue item: Leather
  backpack as the catalogue's Backpack; Medical kit as the catalogue's Medical
  Supplies, per IL.
- HM3 gear with no SoHL counterpart, left off the sheet: Leather Vambraces,
  Leather Gauntlets, Leather shoulder bag with parchment, Pen, Ink, Small book,
  Food, Oiled canvas tarp, Wineskin, Laranian holy symbol, Ring with Archbishop
  of Kaldor coat of arms, Ring with coat of arms of Clan Caldeth, Walking Stick.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
