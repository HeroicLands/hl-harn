---
shortcode: grim
name: {full: Grim}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [cleric]
  gender: male
  species: humanflk
  age: 27
  born: 692.274
  height: '5'' 6"'
  weight: 145 lbs
  frame: medium
  appearance:
    eye_color: hazel
    hair_color: blonde
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [ilvir, naveh]}
  packFolder: fffclergy
  occupation: Ilviran Priest
  items:
    - {key: stf, model: commons-note-weapongear-stf, hm3: {system: {assocSkill: "Staff (Spear)"}}}
    - {key: kni, model: commons-note-weapongear-kni}
    - {key: crobe, model: commons-note-armorgear-crobe}
    - {key: chood, model: commons-note-armorgear-chood}
    - {key: cleg, model: commons-note-armorgear-cleg, hm3: {system: {isEquipped: false}}}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 10}}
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
    - {shortcode: acrobatics, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: climbing, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: legerdemain, type: skill, system: {masteryLevel: 72, skillBase: {value: 18}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 80, skillBase: {value: 16}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 72, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 40, skillBase: {value: 10}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 65, skillBase: {value: 13}}
    - shortcode: language
      type: skill
      name: "Language: Ivashi"
      system: {shortcode: languageivashi, masteryLevel: 56, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Old Jarinese"
      system: {shortcode: languageoldjarinese, masteryLevel: 56, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Besha"
      system: {shortcode: languagebesha, masteryLevel: 28, skillBase: {value: 14}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 85, skillBase: {value: 15}}
    - shortcode: script
      type: skill
      name: "Script: Khruni"
      system: {shortcode: scriptkhruni, masteryLevel: 85, skillBase: {value: 15}}
    - shortcode: script
      type: skill
      name: "Script: Neramic"
      system: {shortcode: scriptneramic, masteryLevel: 85, skillBase: {value: 15}}
    - shortcode: ilvir
      type: skill
      system: {masteryLevel: 60, skillBase: {value: 10}, ritual: {piety: 56}}
    - shortcode: naveh
      type: skill
      system: {masteryLevel: 56, skillBase: {value: 14}, ritual: {piety: 0}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 90, skillBase: {value: 15}}}
    - shortcode: unarmed
      type: skill
      name: Navehan (Unarmed)
      system: {masteryLevel: 70, skillBase: {value: 14}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: club, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 55, skillBase: {value: 13}}}
    - shortcode: spear
      type: skill
      name: Staff (Spear)
      system: {shortcode: staffspear, masteryLevel: 70, skillBase: {value: 13}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 50, skillBase: {value: 16}}}
    - shortcode: drawing
      type: skill
      name: Painting (Drawing)
      system: {shortcode: paintingdrawing, masteryLevel: 60, skillBase: {value: 16}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 28, skillBase: {value: 14}}}
    - {shortcode: fishing, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 32, skillBase: {value: 16}}}
    - {name: Ivashucraft, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: law, type: skill, system: {masteryLevel: 28, skillBase: {value: 14}}}
    - {shortcode: lockcraft, type: skill, system: {masteryLevel: 30, skillBase: {value: 15}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: tarotry, type: skill, system: {masteryLevel: 32, skillBase: {value: 16}}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 24, skillBase: {value: 12}}}
    - {shortcode: woodcraft, type: skill, system: {masteryLevel: 52, skillBase: {value: 16}}}
    - shortcode: woodcraft
      type: skill
      name: Carving (Woodcraft)
      system: {shortcode: carvingwoodcraft, masteryLevel: 64, skillBase: {value: 16}}
    - shortcode: medium
      type: psionic
      name: Medium (F1)
      system: {masteryLevel: 18, skillBase: {value: 15}}
    - {shortcode: ilvirendure, type: invocation}
    - {shortcode: communingwiththecycle, type: invocation}
    - {shortcode: featofalbarra, type: invocation}
    - {shortcode: ivashusong, type: invocation}
    - {name: Rope belt, type: miscgear, system: {quantity: 1}}
    - {name: Small river stone, type: miscgear, system: {quantity: 1, notes: Fist-sized}}
    - {name: Paints, type: miscgear, system: {quantity: 1}}
    - {name: Brushes, type: miscgear, system: {quantity: 1}}
    - {name: Holy ochre, type: miscgear, system: {quantity: 1}}
    - {name: Woad, type: miscgear, system: {quantity: 1}}
    - {name: Ilviran holy symbol, type: miscgear, system: {quantity: 1}}
  system:
    species: human
    sunsign: skorus-tai
    move: {base: 15}
    abilities:
      strength: {base: 12}
      stamina: {base: 14}
      dexterity: {base: 16}
      agility: {base: 15}
      intelligence: {base: 13}
      aura: {base: 14}
      will: {base: 15}
      eyesight: {base: 14}
      hearing: {base: 13}
      smell: {base: 8}
      voice: {base: 11}
      comeliness: {base: 7}
      morality: {base: 10}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 11}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 72}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 50}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 90}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 63}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 80}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 42}}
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
      system: {shortcode: psimentalconflict, masteryLevelBase: 60}
    - model: commons-sohl-skill-spirit
      name: Medium
      system: {shortcode: psimedium, masteryLevelBase: 18}
    - {model: commons-sohl-skill-acro, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-lgdm, system: {masteryLevelBase: 72}}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 65}
    - model: commons-sohl-skill-lang
      name: "Language: Ivashi"
      system: {shortcode: langivashi, masteryLevelBase: 56}
    - model: commons-sohl-skill-lang
      name: "Language: Old Jarinese"
      system: {shortcode: langoldjarinese, masteryLevelBase: 56}
    - model: commons-sohl-skill-lang
      name: "Language: Besha"
      system: {shortcode: langbesha, masteryLevelBase: 28}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 85}
    - model: commons-sohl-skill-script
      name: "Script: Khruni"
      system: {shortcode: scriptkhruni, masteryLevelBase: 85}
    - model: commons-sohl-skill-script
      name: "Script: Neramic"
      system: {shortcode: scriptneramic, masteryLevelBase: 85}
    - model: commons-sohl-skill-draw
      name: Painting (Drawing)
      system: {shortcode: drawpaintingdrawing, masteryLevelBase: 60}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-fish, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-lock, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-mysticalability-tarot, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-trak, system: {masteryLevelBase: 24}}
    - {model: commons-sohl-skill-wood, system: {masteryLevelBase: 52}}
    - model: commons-sohl-skill-wood
      name: Carving (Woodcraft)
      system: {shortcode: woodcarvingwoodcraft, masteryLevelBase: 64}
    - {name: Ilvir, type: affiliation, system: {shortcode: ilvir, subType: divine}}
    - name: Ilvir
      type: skill
      system:
        subType: mystical
        shortcode: ilvir
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 60
    - {name: Naveh, type: affiliation, system: {shortcode: naveh, subType: divine}}
    - name: Naveh
      type: skill
      system:
        subType: mystical
        shortcode: naveh
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 56
    - name: Endure (III)
      type: mysticalability
      system:
        shortcode: endureiii
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
        levelBase: 3
    - name: Communing With The Cycle (III)
      type: mysticalability
      system:
        shortcode: communingwiththecycleiii
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
        levelBase: 3
    - name: Feat of Albarra (III)
      type: mysticalability
      system:
        shortcode: featofalbarraiii
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
        levelBase: 3
    - name: Ivashu Song (III)
      type: mysticalability
      system:
        shortcode: ivashusongiii
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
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
**Social Class**: Freeman (unguilded)
**Height**: 5 ft 6 in
**Frame**: Medium
**Weight**: 145 lb
**Appearance**: Plain
**Hair Colour**: Blond
**Eye Colour**: Hazel
**Voice**: Average
**Obvious Medical Traits**: Facial scars
**Apparent Occupation**: Ilviran Priest
**Apparent Wealth**: Little
**Weapons**: Staff
**Armor**: None
**Companions**: Inanimate objects, ghosts
**Other obvious features**: Unkempt

# Dossier {#dossier}

**Title**: FFF 603-3 Priest Ilvir
**Birthday**: 4 Ilvin 692 (Skorus-Tai)
**Appearance**: Age 27, height 5’ 6”, medium frame, weight 145 lb, plain appearance, medium complexion, blond hair, hazel eyes
**Medical/Psyche**: Facial scars. Amnesia (INT 3 for purposes of remembering events before his rescue in 713). Dreads graveyards (test WILx4) and suffers nightmares.
**Size**: 6
**Languages**: Hârnic 13/65, Ivashi 14/56, Old Jarinese 14/56, Besha 14/28
**Scripts**: Lakise 15/85, Khruni 15/85, Neramic 15/85
**Religion**: Ritual: Ilvir 10/60 (3 stars), Naveh 14/56; Piety: 56 / 0
**Invocations**: All Common Level II, Endure (III), Communing with the Cycle (III), Feat of Albarra (III), Ivashu Song (III)
**Psionics**: Medium 15/18
**Armor**: Staff; knife; cloth robe, hood, and leggings; leather shoes, rope belt
**Other Equipment**: Small river stone (fist-sized), paints and brushes, holy ochre and woad
**Valuables**: 10d, Ilviran holy symbol
**Notes**: Grim believes (or pretends to believe) that the stone he carries is an immature Hru.

## Biography

Discovered naked and beaten nearly to death, the man who would become known
simply as the Pilgrim has no memory of his life before 713. Found by Ilviran
pilgrims returning from Araka-Kalai, he was taken to the Tashal temple of the
Order of the Yellow Hand.

Nursed back to health, with nothing, not even a name, remaining of his previous
life. He found himself drawn to the strange mysticism of the Ilvirans.
Undergoing a “rebirth” of sorts through Ilvir, he converted and assumed the name
of the Pilgrim (just “Grim” to his friends). When he was well enough, he asked
to enter the church. Six years later, he was ordained into the priesthood and
sent out to preach and tend to the faithful.

After a period of wandering, Grim made his way to Vemionshire where he became
involved in a nascent sect calling itself the Order of the Lame Adder. He
settled near Erthen and adopted the local Ilvirans as his congregation.

By day, Grim is a friendly, if unusual character. He believes in the potential
for rebirth through Ilvir. To the Ilvirans of Erthen, he represents someone
touched by the god. To the rest of Erthen’s population, he’s just touched.

Once night falls, however, Grim’s sleep becomes a nightmare realm of shadows and
peril. He invariably awakens before death takes him, but the experience is
profoundly disturbing. He keeps this aspect of his life secret for fear of how
his congregation might react. He is considering making the holy pilgrimage to
Araka-Kalai for the coming Araksin Festival. He hopes that perhaps there he can
purify himself of whatever evil haunts him.

He supports himself through odd jobs, donations, and through the sale of small
wooden statues he carves (mostly Ivashu and other fanciful creatures). A
particular favorite is his “Garden Dwarf” (said to protect one’s vegetables from
harm), which he often paints in whatever bright colours he can purchase from the
local chandler. He keeps a cottage a short distance from the village at the base
of the wooded Jarin Mound, favouring the Serpent Stone for his sermons.

Grim is known for his ability to carry on conversations with inanimate objects,
but whether this is evidence of insanity or merely a clever ruse, none can say
for sure.

## Adventure Hooks

Children of the Brooder: When one or more Ivashu begin causing trouble for a
local village, Grim may show up, offering his services to help rid them of their
pests.

Double Life: After a particularly vivid nightmare, Grim wakes with real blood on
his hands. When the body of a local is found, he begins to realize that he may
be the murderer. Can the Player Characters find the truth?

## Credits

This character is taken from "Friends, Foes, and Followers, Parts 17 and 18" on
Lythia.com (Writers: Bill Gilsdorf Rob Barnes; Artist: Richard Luschek; Layout:
Kerry Mould; Art Sponsor: Rob Barnes), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgement from Rob Barnes: Bill Gilsforf is a long time friend and
player in my Lynnfana campaign.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 63 is the mean of the HM3 weapon skills Club 52, Dagger 75, Spear 55,
  Staff (Spear) 70.
- Mental Conflict (HM3 psionic, ML 60) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Medium (HM3 psionic, ML 18) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Ritual Ilvir 60 as a mystical skill, beside the Ilvir affiliation. Piety 56
  has no SoHL counterpart.
- Ritual Naveh 56 as a mystical skill, beside the Naveh affiliation. Piety 0 has
  no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 70 as
  Discourse; Woodcraft 52 as Woodworking; Carving (Woodcraft) 64 as Woodworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 70, Oratory
  40, Navehan (Unarmed) 70, Foraging 39, Ivashucraft 70.
- Invocations are carried as divine incantations at the circle HM3 states,
  tested against the ritual skill named for the deity.
- HM3 gear with no SoHL counterpart, left off the sheet: Rope belt, Small river
  stone, Paints, Brushes, Holy ochre, Woad, Ilviran holy symbol.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
