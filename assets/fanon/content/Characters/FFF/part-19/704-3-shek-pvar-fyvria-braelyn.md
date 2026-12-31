---
shortcode: braelyn
name: {full: Braelyn}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [mage]
  gender: male
  species: humanflk
  age: 29
  born: 690.33
  height: '4'' 11"'
  weight: 109 lbs
  frame: light
  appearance:
    eye_color: green
    hair_color: blonde
    skin_color: light
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [peoni]}
  packFolder: fffmages
  occupation: Fyvrian Shenava
  items:
    - {key: beltwaist, model: commons-note-miscgear-beltwaist}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - {key: stf, model: commons-note-weapongear-stf, hm3: {system: {assocSkill: "Staff (Spear)"}}}
    - {key: kni, model: commons-note-weapongear-kni, hm3: {system: {assocSkill: "Knife (Dagger)"}}}
    - {key: pursebuckram, model: commons-note-containergear-pursebuckram, name: "Coin purse"}
    - {key: backpk, model: commons-note-containergear-backpk, name: "Knapsack"}
    - {key: spoonwooden, model: commons-note-miscgear-spoonwooden}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 120}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 62, skillBase: {value: 15}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 78, skillBase: {value: 15}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 57, skillBase: {value: 14}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 46, skillBase: {value: 15}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 39, skillBase: {value: 15}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 57, skillBase: {value: 13}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 63, skillBase: {value: 15}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 51, skillBase: {value: 16}}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 76, skillBase: {value: 17}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 31, skillBase: {value: 13}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 46, skillBase: {value: 15}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 40, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 95, skillBase: {value: 15}}
    - shortcode: language
      type: skill
      name: "Language: Feline"
      system: {shortcode: languagefeline, masteryLevel: 28, skillBase: {value: 15}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 95, skillBase: {value: 15}}
    - shortcode: script
      type: skill
      name: "Script: Korotanish"
      system: {shortcode: scriptkorotanish, masteryLevel: 95, skillBase: {value: 15}}
    - shortcode: peoni
      type: skill
      system: {masteryLevel: 14, skillBase: {value: 14}, ritual: {piety: 85}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 85, skillBase: {value: 17}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 45, skillBase: {value: 13}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 99, skillBase: {value: 16}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - shortcode: dagger
      type: skill
      name: Knife (Dagger)
      system: {shortcode: knifedagger, masteryLevel: 50, skillBase: {value: 15}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 50, skillBase: {value: 12}}}
    - shortcode: spear
      type: skill
      name: Staff (Spear)
      system: {shortcode: staffspear, masteryLevel: 60, skillBase: {value: 12}}
    - {shortcode: agriculture, type: skill, system: {masteryLevel: 48, skillBase: {value: 16}}}
    - {shortcode: alchemy, type: skill, system: {masteryLevel: 71, skillBase: {value: 17}}}
    - {shortcode: brewing, type: skill, system: {masteryLevel: 52, skillBase: {value: 17}}}
    - {name: Catcraft, type: skill, system: {masteryLevel: 32, skillBase: {value: 16}}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 52, skillBase: {value: 17}}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 34, skillBase: {value: 17}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 52, skillBase: {value: 14}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 75, skillBase: {value: 17}}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 65, skillBase: {value: 19}}}
    - shortcode: lore
      type: skill
      name: Preg/Birthing (Lore)
      system: {masteryLevel: 99, skillBase: {value: 15}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 85, skillBase: {value: 15}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 62, skillBase: {value: 15}}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 85, skillBase: {value: 20}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 25, skillBase: {value: 16}}}
    - {shortcode: fyvria, type: skill, system: {masteryLevel: 87, skillBase: {value: 18}}}
    - {shortcode: neutral, type: skill, system: {masteryLevel: 72, skillBase: {value: 18}}}
    - shortcode: healing
      type: psionic
      name: Healing (F2)
      system: {masteryLevel: 90, skillBase: {value: 18}}
    - shortcode: telepathy
      type: psionic
      name: Telepathy (F3)
      system: {masteryLevel: 72, skillBase: {value: 18}}
    - {shortcode: balmofgresan, type: spell}
    - {shortcode: tongueofpvara, type: spell}
    - {shortcode: charge, type: spell}
    - {shortcode: handofiliam, type: spell}
    - {name: Balm of Herl (III), type: spell, system: {convocation: Fyvria, level: 3}}
    - name: Braelyn’s Quickening (III)
      type: spell
      system: {convocation: Fyvria, level: 3, notes: New Fyvrian spell for pregnancy}
    - {name: Nurture of Isla (III), type: spell, system: {convocation: Fyvria, level: 3}}
    - {shortcode: powerofsharadorn, type: spell}
    - {name: Dispel (IV), type: spell, system: {convocation: Neutral, level: 4}}
    - {shortcode: dreamofgalega, type: spell}
    - {name: Feel (IV), type: spell, system: {convocation: Neutral, level: 4}}
    - {name: Focus (IV), type: spell, system: {convocation: Neutral, level: 4}}
    - name: Labour of the Matriarch (IV)
      type: spell
      system: {convocation: Fyvria, level: 4, notes: New Fyvrian spell for pregnancy}
    - {name: Periapt of Power (IV), type: spell, system: {convocation: Neutral, level: 4}}
    - {name: Regenesis (IV), type: spell, system: {convocation: Fyvria, level: 4}}
    - name: Rebirth of the Barren Vessel (V)
      type: spell
      system: {convocation: Fyvria, level: 5, notes: New Fyvrian spell for pregnancy}
    - {name: Succor of Blezil (V), type: spell, system: {convocation: Fyvria, level: 5}}
    - {shortcode: passageofchabar, type: spell}
    - {name: Touch of Ptaris (VII), type: spell, system: {convocation: Fyvria, level: 7}}
    - name: Long sleeve tunic
      type: armorgear
      system:
        material: Cloth
        locations: [Upper Arm, Shoulder, Thorax, Abdomen, Hip, Groin]
        protection: {blunt: 2, edged: 2, piercing: 2, fire: 2}
    - name: Leggings
      type: armorgear
      system: {material: "", locations: [Hip, Groin, Thigh, Knee, Calf, Foot], isEquipped: false}
    - {name: Fork of Etosha, type: miscgear, system: {quantity: 1}}
    - {name: Mantle of the everlasting balm, type: miscgear, system: {quantity: 1}}
    - {name: Medicinal supplies, type: miscgear, system: {quantity: 1}}
    - {name: Fyvrian Focus +6, type: miscgear, system: {quantity: 1}}
    - {name: Periapt of Power, type: miscgear, system: {quantity: 1, notes: "12 charges"}}
    - {name: £1 usurer’s notes, type: miscgear, system: {quantity: 5}}
    - {name: Personal grimoire, type: miscgear, system: {quantity: 1}}
  system:
    species: human
    sunsign: ulandus/aralius
    move: {base: 16}
    abilities:
      strength: {base: 10}
      stamina: {base: 14}
      dexterity: {base: 14}
      agility: {base: 16}
      intelligence: {base: 14}
      aura: {base: 18}
      will: {base: 17}
      eyesight: {base: 16}
      hearing: {base: 11}
      smell: {base: 18}
      voice: {base: 13}
      comeliness: {base: 13}
      morality: {base: 16}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 13}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 63}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 62}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 46}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 85}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 51}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 57}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 51}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 99}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 85}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 46}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 62}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 57}}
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
      system: {shortcode: psimentalconflict, masteryLevelBase: 76}
    - model: commons-sohl-skill-spirit
      name: Healing
      system: {shortcode: psihealing, masteryLevelBase: 90}
    - model: commons-sohl-skill-spirit
      name: Telepathy
      system: {shortcode: psitelepathy, masteryLevelBase: 72}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 95}
    - model: commons-sohl-skill-lang
      name: "Language: Feline"
      system: {shortcode: langfeline, masteryLevelBase: 28}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 95}
    - model: commons-sohl-skill-script
      name: "Script: Korotanish"
      system: {shortcode: scriptkorotanish, masteryLevelBase: 95}
    - {model: commons-sohl-skill-agri, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-mysticalability-alch, system: {masteryLevelBase: 71}}
    - {model: commons-sohl-skill-brew, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 34}}
    - {model: commons-sohl-skill-herb, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-trak, system: {masteryLevelBase: 85}}
    - {model: commons-sohl-containergear-pouchbuckram, name: Coin purse}
    - {model: commons-sohl-miscgear-spoonpewte}
    - {name: Peoni, type: affiliation, system: {shortcode: peoni, subType: divine}}
    - name: Peoni
      type: skill
      system:
        subType: mystical
        shortcode: peoni
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 14
    - {name: Fyvria, type: affiliation, system: {shortcode: fyvria, subType: arcane}}
    - name: Fyvria
      type: skill
      system:
        subType: mystical
        shortcode: fyvria
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 87
    - {name: Neutral, type: affiliation, system: {shortcode: neutral, subType: arcane}}
    - name: Neutral
      type: skill
      system:
        subType: mystical
        shortcode: neutral
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 72
    - name: Balm of Gresan (I)
      type: mysticalability
      system:
        shortcode: balmofgresani
        subType: arcaneincantation
        assocSkillCode: fyvria
        assocAffiliationCode: fyvria
        levelBase: 1
    - name: Tongue of Pvara (I)
      type: mysticalability
      system:
        shortcode: tongueofpvarai
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 1
    - name: Charge (II)
      type: mysticalability
      system:
        shortcode: chargeii
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 2
    - name: Hand of Iliam (II)
      type: mysticalability
      system:
        shortcode: handofiliamii
        subType: arcaneincantation
        assocSkillCode: fyvria
        assocAffiliationCode: fyvria
        levelBase: 2
    - name: Balm of Herl (III)
      type: mysticalability
      system:
        shortcode: balmofherliii
        subType: arcaneincantation
        assocSkillCode: fyvria
        assocAffiliationCode: fyvria
        levelBase: 3
    - name: Braelyn’s Quickening (III)
      type: mysticalability
      system:
        shortcode: braelynsquickeningiii
        subType: arcaneincantation
        assocSkillCode: fyvria
        assocAffiliationCode: fyvria
        levelBase: 3
    - name: Nurture of Isla (III)
      type: mysticalability
      system:
        shortcode: nurtureofislaiii
        subType: arcaneincantation
        assocSkillCode: fyvria
        assocAffiliationCode: fyvria
        levelBase: 3
    - name: Power of Sharadorn (III)
      type: mysticalability
      system:
        shortcode: powerofsharadorniii
        subType: arcaneincantation
        assocSkillCode: fyvria
        assocAffiliationCode: fyvria
        levelBase: 3
    - name: Dispel (IV)
      type: mysticalability
      system:
        shortcode: dispeliv
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 4
    - name: Dream of Galega (IV)
      type: mysticalability
      system:
        shortcode: dreamofgalegaiv
        subType: arcaneincantation
        assocSkillCode: fyvria
        assocAffiliationCode: fyvria
        levelBase: 4
    - name: Feel (IV)
      type: mysticalability
      system:
        shortcode: feeliv
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 4
    - name: Focus (IV)
      type: mysticalability
      system:
        shortcode: focusiv
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 4
    - name: Labour of the Matriarch (IV)
      type: mysticalability
      system:
        shortcode: labourofthematriarchiv
        subType: arcaneincantation
        assocSkillCode: fyvria
        assocAffiliationCode: fyvria
        levelBase: 4
    - name: Periapt of Power (IV)
      type: mysticalability
      system:
        shortcode: periaptofpoweriv
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 4
    - name: Regenesis (IV)
      type: mysticalability
      system:
        shortcode: regenesisiv
        subType: arcaneincantation
        assocSkillCode: fyvria
        assocAffiliationCode: fyvria
        levelBase: 4
    - name: Rebirth of the Barren Vessel (V)
      type: mysticalability
      system:
        shortcode: rebirthofthebarrenvesselv
        subType: arcaneincantation
        assocSkillCode: fyvria
        assocAffiliationCode: fyvria
        levelBase: 5
    - name: Succor of Blezil (V)
      type: mysticalability
      system:
        shortcode: succorofblezilv
        subType: arcaneincantation
        assocSkillCode: fyvria
        assocAffiliationCode: fyvria
        levelBase: 5
    - name: Passage of Chabar (VI)
      type: mysticalability
      system:
        shortcode: passageofchabarvi
        subType: arcaneincantation
        assocSkillCode: fyvria
        assocAffiliationCode: fyvria
        levelBase: 6
    - name: Touch of Ptaris (VII)
      type: mysticalability
      system:
        shortcode: touchofptarisvii
        subType: arcaneincantation
        assocSkillCode: fyvria
        assocAffiliationCode: fyvria
        levelBase: 7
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
**Apparent Age**: Young adult
**Culture**: Feudal
**Social Class**: Freeman (guilded)
**Height**: 4 ft 11 in
**Frame**: Light
**Weight**: 109 lb
**Appearance**: Attractive
**Hair Colour**: Blond
**Eye Colour**: Green
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Physician
**Apparent Wealth**: Well-off
**Weapons**: Staff, knife
**Armor**: None
**Companions**: A black cat named Boots
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 704-3 Shek Pvar Fyvria
**Birthday**: 3 Peonu 690 (Ulandus/Aralius)
**Appearance**: Age 29, height 4’ 11, light frame, weight 109 lb, attractive appearance, light complexion, blond hair, green eyes
**Medical/Psyche**: Epilepsy (Will x5)
**Size**: 4
**Languages**: Hârnic 15/95, Feline 15/28
**Scripts**: Lakise 15/95, Korotanish 15/95
**Religion**: Ritual: Peoni 14/14; Piety: 85
**Convocations**: Fyvria 18/87 (!!!!), Neutral 18/72
**Spells**: Balm of Gresan IF, Tongue of Pvara IN, Charge IIN, Hand of Iliam IIF, Balm of Herl IIIF, Braelyn’s Quickening IIIP, Nurture of Isla IIIF, Power of Sharadorn IIIF, Dispel IVN, Dream of Galega IVF, Feel IVN, Focus IVN, Labour of the Matriarch IVP, Periapt of Power IVN, Regenesis IVF, Rebirth of the Barren Vessel VP, Succor of Blezil VF; Passage of Chabar VIF, Touch of Ptaris VIIF. (N = Neutral, F = Fyvrian, P = new Fyvrian for pregnancy) Psionic: Healing 18/90, Telepathy 18/72
**Armor**: Long sleeve tunic and leggings, leather belt and shoes, staff, physician’s knife
**Other Equipment**: Coin purse, Knapsack with Physician’s tools, Fork of Etosha, Spoon of Yavari, Mantle of the everlasting balm, Medicinal supplies, Fyvrian Focus +6. Periapt of Power (12 charges)
**Valuables**: 120d in silver, five £1 usurer’s notes, personal grimoire
**Notes**:

## Biography

Abandoned as an infant on the steps of the Peonian convent in Aleath, Braelyn
was raised by the priestesses of the Balm of Joy, primarily by Dalena Koradas
who has since advanced to the rank of Bishop. When Braelyn’s telepathic
abilities began to manifest, it frightened many. Although he begged her not to
send him away, Dalena did what she thought best and apprenticed him with the
Guild of Arcane Lore. Braelyn found a master and followed him to Cherafir where
he completed his apprenticeship. He recently was named Shenava.

Despite being nearly 30, Braelyn looks remarkably youthful and healthy. This
seems to be the result of healthy living and good genes; some whisper he is
Aenarin. Because of this, some people don’t take him seriously, or trust him at
first, due to his teenage appearance.

A skilled physician renowned for his knowledge of pregnancy and childbirth,
Braelyn is a devout and pious Peonian. He respects the Peonian clerics’
abilities as skilled physicians and herbalists. His faith and Shek-Pvar training
allow him to reconcile their ability to channel Peoni’s divine grace for healing
with his own arcane skills. Braelyn considers his personal psionic healing
ability to be a gift from Peoni and always addresses a prayer to her before
attempting to use it.

Boots, a black shorthaired cat with white forepaws, adopted Braelyn as its human
twelve years ago; the animal appears to be a normal domestic housecat. That is
far from the truth; Boots has extraordinary intelligence and psionic abilities.
Braelyn and Boots communicate via Telepathy and simple concepts via mews and
purrs (Feline). Boots personality is aloof with a dry wit. He distains those who
do not follow Siem or Peoni, but is somewhat more tolerant of the more morally
aligned religions of Laranii and Save-K’nor. He considers other faiths as
unworthy. Boots will hiss at those he sees as evil including the dark religions.

## Adventure Hooks

Is The Doctor In? A PC is badly injured. They are desperate for help. Braelyn
comes highly recommended. When he answers the door, he may be mistaken for the
son or apprentice of this renowned physician.

Unexpected Avenger. The PCs have wronged the Peonian church in some way. They
find themselves pursued by a young man. Although not personally imposing, he
seems to have many allies.

Barren Lady. The PCs’ liege has been unable to conceive an heir with his wife.
Rumours tell of a physician who can help with such a problem. The PCs are sent
to find and recruit him.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 19" on
Lythia.com (Writers: Patrick McDonald, Kerry Mould; Artist: Richard Luschek;
Reviewer: Rob Barnes; Layout: Kerry Mould; Art Sponsor: Patrick McDonald), and
is "fanon", a derivative work of copyrighted material by Columbia Games Inc. and
N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 51 is the mean of the HM3 weapon skills Dagger 45, Knife (Dagger) 50,
  Spear 50, Staff (Spear) 60.
- Mental Conflict (HM3 psionic, ML 76) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Healing (HM3 psionic, ML 90) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Telepathy (HM3 psionic, ML 72) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Ritual Peoni 14 as a mystical skill, beside the Peoni affiliation. Piety 85
  has no SoHL counterpart.
- Convocation Fyvria 87 as a mystical skill, beside the Fyvria affiliation.
- Convocation Neutral 72 as a mystical skill, beside the Neutral affiliation.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 46 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 78, Oratory
  31, Unarmed 45, Catcraft 32, Foraging 75, Preg/Birthing (Lore) 99, Weatherlore 25.
- Spells are carried as arcane incantations at the level HM3 states, tested
  against the convocation skill.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram; Knapsack as the catalogue's Backpack.
- HM3 gear with no SoHL counterpart, left off the sheet: Long sleeve tunic,
  Leggings, Fork of Etosha, Mantle of the everlasting balm, Medicinal supplies,
  Fyvrian Focus +6, Periapt of Power, £1 usurer’s notes, Personal grimoire.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
