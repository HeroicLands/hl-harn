---
shortcode: hestaofteklen
name: {full: Hesta of Teklen}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [cleric]
  gender: female
  species: humanflk
  age: 21
  born: 699.122
  height: '5'' 4"'
  weight: 123 lbs
  frame: light
  appearance:
    eye_color: green
    hair_color: brown
    skin_color: fair
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [agrik]}
  packFolder: fffclergy
  affiliations: {fffroughnecks: {rank: 1}}
  occupation: Agnichari Acolyte
  items:
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - key: wdmce
      model: commons-note-weapongear-wdmce
      hm3: {system: {assocSkill: "Mace (Club)"}}
    - {key: dgr, model: commons-note-weapongear-dgr, hm3: {system: {assocSkill: "knife (Dagger)"}}}
    - {key: skl, model: commons-note-weapongear-skl, hm3: {system: {assocSkill: "Sickle (Axe)"}}}
    - {key: beltpouchl3, model: commons-note-containergear-beltpouchl3}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 29}}
    - {key: rndsh, model: commons-note-weapongear-rndsh, hm3: {system: {piercing: -1}}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: lovecraft, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 84, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Surikal"
      system: {shortcode: languagesurikal, masteryLevel: 84, skillBase: {value: 14}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: script
      type: skill
      name: "Script: Zerin"
      system: {shortcode: scriptzerin, masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: agrik
      type: skill
      system: {masteryLevel: 60, skillBase: {value: 15}, ritual: {piety: 85}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - shortcode: axe
      type: skill
      name: Sickle (Axe)
      system: {shortcode: sickleaxe, masteryLevel: 81, skillBase: {value: 15}}
    - {shortcode: club, type: skill, system: {masteryLevel: 63, skillBase: {value: 14}}}
    - shortcode: club
      type: skill
      name: Mace (Club)
      system: {shortcode: maceclub, masteryLevel: 87, skillBase: {value: 14}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 57, skillBase: {value: 14}}}
    - shortcode: dagger
      type: skill
      name: knife (Dagger)
      system: {shortcode: knifedagger, masteryLevel: 75, skillBase: {value: 14}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 28, skillBase: {value: 14}}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: astrology, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 26, skillBase: {value: 13}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: law, type: skill, system: {masteryLevel: 28, skillBase: {value: 14}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 26, skillBase: {value: 13}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: timbercraft, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: woodcraft, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: agrikbaptism, type: invocation}
    - {shortcode: agrikblessing, type: invocation}
    - {shortcode: agrikcommune, type: invocation}
    - {shortcode: agrikliturgy, type: invocation}
    - {shortcode: agrikmarriage, type: invocation}
    - {shortcode: agrikpassageofthesoul, type: invocation}
    - {shortcode: aksytspeace, type: invocation}
    - {shortcode: flameofgashang, type: invocation}
    - {shortcode: mamakascry, type: invocation}
    - {shortcode: agriksrespite, type: invocation}
    - {shortcode: intimidation, type: invocation}
    - {name: Cloth tunic l/s, type: miscgear, system: {quantity: 1}}
    - name: Hose
      type: armorgear
      system: {material: "", locations: [Hip, Groin, Thigh, Knee, Calf, Foot], isEquipped: false}
    - name: Gloves
      type: armorgear
      system:
        material: Cloth
        locations: [Hand]
        protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    - {name: Hooded mantle, type: miscgear, system: {quantity: 1}}
    - {name: Quilt aketon, type: miscgear, system: {quantity: 1}}
  system:
    species: human
    sunsign: ahnu
    move: {base: 10}
    abilities:
      strength: {base: 13}
      stamina: {base: 15}
      dexterity: {base: 15}
      agility: {base: 13}
      intelligence: {base: 13}
      aura: {base: 15}
      will: {base: 15}
      eyesight: {base: 12}
      hearing: {base: 12}
      smell: {base: 11}
      voice: {base: 15}
      comeliness: {base: 13}
      morality: {base: 9}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 15}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-skill-ridg, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 39}}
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
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 84}
    - model: commons-sohl-skill-lang
      name: "Language: Surikal"
      system: {shortcode: langsurikal, masteryLevelBase: 84}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 83}
    - model: commons-sohl-skill-script
      name: "Script: Zerin"
      system: {shortcode: scriptzerin, masteryLevelBase: 83}
    - {model: commons-sohl-mysticalability-astr, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-timb, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-wood, system: {masteryLevelBase: 45}}
    - {name: Agrik, type: affiliation, system: {shortcode: agrik, subType: divine}}
    - name: Agrik
      type: skill
      system:
        subType: mystical
        shortcode: agrik
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 60
    - name: Baptism (II)
      type: mysticalability
      system:
        shortcode: baptismii
        subType: divineincantation
        assocSkillCode: agrik
        assocAffiliationCode: agrik
        levelBase: 2
    - name: Blessing (II)
      type: mysticalability
      system:
        shortcode: blessingii
        subType: divineincantation
        assocSkillCode: agrik
        assocAffiliationCode: agrik
        levelBase: 2
    - name: Commune (II)
      type: mysticalability
      system:
        shortcode: communeii
        subType: divineincantation
        assocSkillCode: agrik
        assocAffiliationCode: agrik
        levelBase: 2
    - name: Liturgy (II)
      type: mysticalability
      system:
        shortcode: liturgyii
        subType: divineincantation
        assocSkillCode: agrik
        assocAffiliationCode: agrik
        levelBase: 2
    - name: Marriage (II)
      type: mysticalability
      system:
        shortcode: marriageii
        subType: divineincantation
        assocSkillCode: agrik
        assocAffiliationCode: agrik
        levelBase: 2
    - name: Passage of the Soul (II)
      type: mysticalability
      system:
        shortcode: passageofthesoulii
        subType: divineincantation
        assocSkillCode: agrik
        assocAffiliationCode: agrik
        levelBase: 2
    - name: Ak-Syt’s Peace (II)
      type: mysticalability
      system:
        shortcode: aksytspeaceii
        subType: divineincantation
        assocSkillCode: agrik
        assocAffiliationCode: agrik
        levelBase: 2
    - name: Flame of Gashang (III)
      type: mysticalability
      system:
        shortcode: flameofgashangiii
        subType: divineincantation
        assocSkillCode: agrik
        assocAffiliationCode: agrik
        levelBase: 3
    - name: Mamaka’s Cry (III)
      type: mysticalability
      system:
        shortcode: mamakascryiii
        subType: divineincantation
        assocSkillCode: agrik
        assocAffiliationCode: agrik
        levelBase: 3
    - name: Agrik’s Respite (IV)
      type: mysticalability
      system:
        shortcode: agriksrespiteiv
        subType: divineincantation
        assocSkillCode: agrik
        assocAffiliationCode: agrik
        levelBase: 4
    - name: Intimidation (IV)
      type: mysticalability
      system:
        shortcode: intimidationiv
        subType: divineincantation
        assocSkillCode: agrik
        assocAffiliationCode: agrik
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
**Apparent Age**: Adult
**Culture**: Feudal
**Social Class**: Freeman (unguilded)
**Height**: 5 ft 4 in
**Frame**: Light
**Weight**: 123 lb
**Appearance**: Attractive
**Hair Colour**: Brown
**Eye Colour**: Green
**Voice**: Excellent
**Obvious Medical Traits**: None
**Apparent Occupation**: Cleric
**Apparent Wealth**: Moderate
**Weapons**: Dagger, Mace, Sickle
**Armor**: Cloth Robe, Leather vest
**Companions**: Roughnecks and baggage train
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 601-2 Priestess Agrik
**Birthday**: 2 Larane 699 (Ahnu)
**Appearance**: Age 21, height 5’ 4”, light frame, weight 123 lb, attractive appearance, fair complexion, brown hair, green eyes
**Medical/Psyche**: Burned face/None
**Size**: 5
**Languages**: Harnic 14/84, Surikal 14/84,
**Scripts**: Lakise 13/83, Zerin 13/83
**Religion**: Ritual: Agrik 15/60; Piety: 85
**Invocations**: Baptism II, Blessing II, Commune II, Liturgy II, Marriage II, Passage of the Soul II, Ak-Syt’s Peace II, Flame of Gashang III, Mamaka’s Cry III, Agrik’s Respite IV, Intimidation IV
**Armor**: Cloth tunic l/s, hose, gloves, hooded mantle; Leather calf boots; quilt aketon; mail long vest/Mace, dagger, sickle
**Other Equipment**: Belt pouch
**Valuables**: 29d in silver
**Notes**:

## Biography

Agnichari (Acolyte) in the Order of the Fuming Gate

The eldest child of a timberwright, Hesta always imagined herself taking on her
father’s franchise. Her parents believed that the Order of the Fuming Gate would
provide their daughter with better opportunities and paid a substantial sum to
support her entry to the seminary. The Order’s aggressively egalitarian
teachings have bolstered Hesta’s opinion that she was unfairly denied an
apprenticeship in the guild. She recklessly throws herself into improving her
physical attributes, planning to return home someday and outperform her brothers
in the saw pit. (Hy-en Keep #5747 pg. 16)

Though physically fit as an Agnichari (Acolyte), she is out of her depth at
religious proselytizing. She was a beautiful woman whose beauty was often
compared to the Goddesses Halea and Larani in jest. Her response was to burn
half of her face ritually. If seen from her unburned side, she is still an
attractive woman. Because of Hesta’s extreme actions with her face, she was
tasked to provide chaplain services to the band of misfits, known as Rasczak’s
Roughnecks, and the baggage train it is responsible for.

Though an unsure priestess, she has meshed well with the troops and the staff of
the baggage train. Hesta continues to work out daily while on the logistical
treks with the baggage train. This has been to Rasczak’s liking, which aligns
with his no-nonsense attitude towards training. He also appreciates that her
evangelizing includes a great deal about improving oneself physically. He feels
that it helps motivate his Roughnecks to stay fit and be ready for any situation
that may arise while on the road. Rasczak has taken Hesta under his wing and
ensured she was primarily assigned to his security team and its baggage train.

Like much of the Fuming Gate, Hesta has a very egalitarian view of Agrikanism
and a disdain for the base feudal nature of Laranism. She would rather stand and
die for the plot of land and the peasant who worked it than step aside and
genuflect to the feudal lord on the receiving end of that peasant’s toil. She is
impressed with the woodwork of Obres of Parda, the Ivinian teamster who is part
of the baggage train.

## Adventure Hooks

Don’t be feeble: Hesta proselytizes the advantages of physical exertion and
working out. When bandits attack the baggage team, they are unarmoured but have
improvised bludgeoning weapons available to them.

The Checkered Shield: Hesta and the Roughnecks discover Checkered Shield
soldiers reminding peasants of their feudal duty while partaking of the
peasants’ labour. Unfortunately, they didn’t set up any security or warning of
the Copper Hooks' arrival.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 24" on
Lythia.com (Writer: Phil Calkins, Marc Renouf, Brent Bailey; Editors: Lauri
Tuiskuharju, Joe Adams, Kerry Mould; Artist: Richard Luschek; Layout: Kerry
Mould; Art Sponsor: Phil & Hunter Calkins), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 68 is the mean of the HM3 weapon skills Axe 60, Sickle (Axe) 81, Club
  63, Mace (Club) 87, Dagger 57, knife (Dagger) 75, Shield 56.
- Mental Conflict (HM3 psionic, ML 60) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Ritual Agrik 60 as a mystical skill, beside the Agrik affiliation. Piety 85
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 56 as
  Discourse; Woodcraft 45 as Woodworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 70,
  Lovecraft 42, Oratory 42, Unarmed 70, Weatherlore 48.
- Invocations are carried as divine incantations at the circle HM3 states,
  tested against the ritual skill named for the deity.
- HM3 gear with no SoHL counterpart, left off the sheet: Cloth tunic l/s, Hose,
  Gloves, Hooded mantle, Quilt aketon, Mace.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
