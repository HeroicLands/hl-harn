---
shortcode: saigeoftalfen
name: {full: Saige of Talfen}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [woodsman]
  gender: female
  species: humanflk
  age: 22
  born: 697.31
  height: '5'' 7"'
  weight: 146 lbs
  frame: medium
  appearance:
    eye_color: green
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [siem, peoni]}
  packFolder: fffunguilded
  occupation: Uthriem Roliri Ranger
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 68, skillBase: {value: 17}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 24, skillBase: {value: 12}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 42, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 72, skillBase: {value: 12}}
    - shortcode: language
      type: skill
      name: "Language: Gozyda"
      system: {shortcode: languagegozyda, masteryLevel: 24, skillBase: {value: 12}}
    - shortcode: siem
      type: skill
      system: {masteryLevel: 14, skillBase: {value: 14}, ritual: {piety: 32}}
    - shortcode: peoni
      type: skill
      system: {masteryLevel: 15, skillBase: {value: 15}, ritual: {piety: 0}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 68, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 68, skillBase: {value: 17}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - shortcode: bow
      type: skill
      name: Long (Bow)
      system: {masteryLevel: 85, skillBase: {value: 14}}
    - shortcode: dagger
      type: skill
      name: Knife (Dagger)
      system: {masteryLevel: 58, skillBase: {value: 16}}
    - shortcode: spear
      type: skill
      name: Staff (Spear)
      system: {masteryLevel: 82, skillBase: {value: 15}}
    - shortcode: animalcraft
      type: skill
      name: Dogs (Animalcraft)
      system: {masteryLevel: 85, skillBase: {value: 15}}
    - shortcode: animalcraft
      type: skill
      name: Sheep (Animalcraft)
      system: {shortcode: sheepanimalcraft, masteryLevel: 85, skillBase: {value: 15}}
    - {shortcode: fletching, type: skill, system: {masteryLevel: 48, skillBase: {value: 16}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 45, skillBase: {value: 14}}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 42, skillBase: {value: 12}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 35, skillBase: {value: 14}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 52, skillBase: {value: 15}}}
    - {shortcode: timbercraft, type: skill, system: {masteryLevel: 36, skillBase: {value: 18}}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - name: Diagnose Plant or Animal Disease (I)
      type: invocation
      system: {diety: Siem, circle: 1}
    - {name: Uldin’s Tent (I), type: invocation, system: {diety: Siem, circle: 1}}
    - {name: Cure Plant or Animal (II), type: invocation, system: {diety: Siem, circle: 2}}
    - {name: Forget (III), type: invocation, system: {diety: Siem, circle: 3}}
    - {shortcode: LtVest, type: armorgear}
    - {shortcode: LtLeg, type: armorgear}
    - name: Leather Vambraces
      type: armorgear
      system:
        material: Leather
        locations: [Forearm]
        protection: {blunt: 2, edged: 4, piercing: 3, fire: 3}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: LBw, type: weapongear, system: {assocSkill: "Long (Bow)"}}
    - {shortcode: quiversmsh, type: miscgear}
    - {shortcode: ArwLbw, type: missilegear, system: {assocSkill: "Long (Bow)", quantity: 24}}
    - {shortcode: Stf, type: weapongear, system: {assocSkill: "Staff (Spear)"}}
    - {shortcode: Kni, type: weapongear, system: {assocSkill: "Knife (Dagger)"}}
    - {shortcode: axefellers, type: miscgear}
    - {shortcode: SgTunic, type: armorgear}
    - {shortcode: SgCowl, type: armorgear, system: {isEquipped: false}}
    - {shortcode: SgClk, type: armorgear, system: {isEquipped: false}}
    - {shortcode: backpk, type: containergear, name: Knapsack}
    - {shortcode: whetstone, type: miscgear}
    - {shortcode: tndrbx, type: miscgear}
    - {shortcode: bowlwooden, type: miscgear}
    - {shortcode: candlestal, type: miscgear}
    - {name: Waterproofing oil, type: miscgear, system: {quantity: 1}}
    - {shortcode: comb, type: miscgear}
    - {name: Leather cord, type: miscgear, system: {quantity: 1}}
    - {shortcode: bowstring, type: miscgear}
    - {name: Fletching tools, type: miscgear, system: {quantity: 1}}
    - {shortcode: beltpouchl3, type: containergear}
    - name: Uthriem Roliri badge
      type: miscgear
      system: {quantity: 1, notes: Silver cloak clasp with oak leaves and acorns}
    - {shortcode: pence, type: miscgear, system: {quantity: 26}}
  system:
    species: human
    sunsign: ulandus
    move: {base: 15}
    abilities:
      strength: {base: 12}
      stamina: {base: 13}
      dexterity: {base: 17}
      agility: {base: 15}
      intelligence: {base: 11}
      aura: {base: 16}
      will: {base: 13}
      eyesight: {base: 14}
      hearing: {base: 11}
      smell: {base: 9}
      voice: {base: 13}
      comeliness: {base: 10}
      morality: {base: 12}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 17}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 15}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 16}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 13}}
    - {model: sohl-sohl-skill-archery, system: {masteryLevelBase: 85}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 60}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 68}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-folklr, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 68}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 52}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 61}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 75}}
    - {model: sohl-sohl-skill-pysn, system: {masteryLevelBase: 35}}
    - {model: sohl-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 42}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 65}}
    - {model: sohl-sohl-skill-srvl, system: {masteryLevelBase: 52}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 42}}
    - {model: sohl-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: sohl-sohl-mysticalability-sprt}
    - model: sohl-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 72}
    - model: sohl-sohl-skill-lang
      name: "Language: Gozyda"
      system: {shortcode: langgozyda, masteryLevelBase: 24}
    - model: sohl-sohl-skill-anmcft
      name: Dogs (Animalcraft)
      system: {shortcode: anmcftdogsanimalcraft, masteryLevelBase: 85}
    - model: sohl-sohl-skill-anmcft
      name: Sheep (Animalcraft)
      system: {shortcode: anmcftsheepanimalcraft, masteryLevelBase: 85}
    - {model: sohl-sohl-skill-fltch, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-herb, system: {masteryLevelBase: 42}}
    - {model: sohl-sohl-skill-timb, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-trak, system: {masteryLevelBase: 60}}
    - {model: sohl-sohl-armorgear-ltvest}
    - {model: sohl-sohl-armorgear-lttrsr}
    - {model: sohl-sohl-armorgear-ltcboot}
    - {model: sohl-sohl-containergear-quiversmsh}
    - {model: sohl-sohl-weapongear-stf}
    - {model: sohl-sohl-weapongear-kni}
    - {model: sohl-sohl-miscgear-woodwrkkit}
    - {model: sohl-sohl-armorgear-sgtunic}
    - {model: sohl-sohl-armorgear-sgcowl}
    - {model: sohl-sohl-armorgear-sgclk}
    - {model: sohl-sohl-containergear-backpk, name: Knapsack}
    - {model: sohl-sohl-miscgear-wpnsup}
    - {model: sohl-sohl-miscgear-tndrbx}
    - {model: sohl-sohl-miscgear-bowlcer}
    - {model: sohl-sohl-miscgear-candlestal}
    - {model: sohl-sohl-miscgear-groomkit}
    - {model: sohl-sohl-miscgear-fletchkit}
    - {model: sohl-sohl-containergear-beltpouchl3}
    - {model: sohl-sohl-miscgear-pence, system: {quantity: 26}}
    - {name: Siem, type: affiliation, system: {shortcode: siem, subType: divine}}
    - name: Siem
      type: skill
      system:
        subType: mystical
        shortcode: siem
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 14
    - {name: Peoni, type: affiliation, system: {shortcode: peoni, subType: divine}}
    - name: Peoni
      type: skill
      system:
        subType: mystical
        shortcode: peoni
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 15
    - name: Diagnose Plant or Animal Disease (I)
      type: mysticalability
      system:
        shortcode: diagnoseplantoranimaldiseasei
        subType: divineincantation
        assocSkillCode: siem
        assocAffiliationCode: siem
        levelBase: 1
    - name: Uldin’s Tent (I)
      type: mysticalability
      system:
        shortcode: uldinstenti
        subType: divineincantation
        assocSkillCode: siem
        assocAffiliationCode: siem
        levelBase: 1
    - name: Cure Plant or Animal (II)
      type: mysticalability
      system:
        shortcode: cureplantoranimalii
        subType: divineincantation
        assocSkillCode: siem
        assocAffiliationCode: siem
        levelBase: 2
    - name: Forget (III)
      type: mysticalability
      system:
        shortcode: forgetiii
        subType: divineincantation
        assocSkillCode: siem
        assocAffiliationCode: siem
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
**Apparent Age**: Adult
**Culture**: Feudal
**Social Class**: Unguilded freeman
**Height**: 5 ft 7 in
**Frame**: Medium
**Weight**: 146 lb
**Appearance**: Average
**Hair Colour**: Dark brown
**Eye Colour**: Green
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Hunter or guide
**Apparent Wealth**: Some
**Weapons**: Longbow, staff, knife, axe
**Armour**: Leather
**Companions**: Herding dog & other woodsmen
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 409-3 Huntsman
**Birthday**: 1 Peonu 697 (Ulandus)
**Appearance**: Age 22, height 5’ 7”, medium frame, weight 146 lb (size 6), average appearance, medium complexion, brown hair, green eyes
**Medical/Psyche**: Claustrophobia, mild fear of confined spaces. She prefers to be outdoors and favors small groups of people over crowds.
**Size**: 6
**Languages**: Hârnic 12/72, Gozyda 12/24
**Religion**: Ritual: Siem 14/14; Piety: 32 Ritual: Peoni 15/15; Piety: 0
**Invocations**: Diagnose Plant or Animal Disease I, Uldin’s Tent I, Cure Plant or Animal II, Forget III
**Armor**: Leather vest, leggings, vambraces, and calf boots. Longbow (custom made, WQ 12, +5 ML to hit), quiver (24 arrows), wooden staff, knife, felling axe.
**Other Equipment**: Serge tunic, hood, and cloak; knapsack with whetstone, tinderbox, wooden bowl, candles, waterproofing oil, comb, leather cord, bow strings, and fletching tools. A belt pouch fastened by a small wooden carving of an owl in flight holds a handful of dry bone marrow and Rogyn’s Acorns (8).
**Valuables**: Uthriem Roliri badge (silver cloak clasp with oak leaves and acorns), 26d in silver
**Notes**: Saige travels with a 40 lb copper brown herding dog named Dash; she has trained the dog to recognize hand and whistle commands, including heel, stay, fetch and silence.

## Biography

Saige’s mother Dreda was only 17 when she gave birth to Saige, the outcome of a
mid-summer festival and a tryst in the woods with a traveling huntsman. Forced
to marry a widowed sheep farmer with three young children, Dreda was content to
raise Saige amidst the farmer’s offspring. Her husband’s clan was less pleased,
and Saige was fostered out at age 7 to another herding family despite Dreda’s
pleading.

Saige’s elderly foster parents relied on her to watch their flock. She learned
to be independent and resourceful, and how to protect herself and her
four-legged friends from the weather, hunger, and predators. Her eye for trouble
was a boon to her duties, and her time outdoors was a respite.

When Saige turned 14, she ran away and headed for the shire’s forest in search
of her father. She knew his name only as Will, but she’d kept a wooden trinket
the hunter had carved for Dreda. It took half a year, but Saige succeeded in
finding her father. Willem of Talfen of Daenshire recognized the girl’s features
in his own and listened to her story as he turned the wooden owl in his hand.
Saige had no intention of leaving, and Will never asked her to.

An experienced ranger among the Uthriem Roliri, Will took Saige on as his
apprentice. She learned the worship of Siem, the ways of the forest, and skill
with a bow. When Will was promoted to a Guardian position three years ago, Saige
was given a wilderness area of her own to patrol. Will proudly gifted his
daughter with a well-made yew longbow to keep her safe. Saige is known as a
guide or scout, but she also sells what herbs she can.

## Adventure Hooks

You’re Not Alone. As the adventuring PCs move through the wooded landscape, the
more-aware among them begin to feel suspiciously watched as they note a stray
movement or noise. Saige will confront them if they should harm the wilderness,
or aid a group that respects the woods.

Tamsin Roliri Referral. The innkeeper overhears the travel plans of the PCs as
he sets a pitcher of ale at their table. “D’ya need a guide? I’ve a cousin who
can take you there safely,” the innkeeper says. “She’s over at the herbalist’s
shop.”

Dragon in the Forest. Saige arrives in town to enlist brave capable allies to
help rid the woods of a large forest drake ravaging the woodland fauna and
nearby livestock. She has stashed a reward in a Rola-Taur to share with
volunteers.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 15" on
Lythia.com (Writer: Taren Scott; Artist: Juha Makonnen; Layout: Kerry Mould;
Editor: Brent Bailey; Art Sponsor: Kerry Mould), and is "fanon", a derivative
work of copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 61 is the mean of the HM3 weapon skills Axe 42, Knife (Dagger) 58, Staff
  (Spear) 82.
- Archery 85 is the mean of the HM3 bow skills Long (Bow) 85.
- Ritual Siem 14 as a mystical skill, beside the Siem affiliation. Piety 32 has
  no SoHL counterpart.
- Ritual Peoni 15 as a mystical skill, beside the Peoni affiliation. Piety 0 has
  no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 36 as
  Discourse; Long (Bow) 85 as Archery.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 70, Oratory
  24, Unarmed 68, Foraging 45, Weatherlore 33.
- Invocations are carried as divine incantations at the circle HM3 states,
  tested against the ritual skill named for the deity.
- Gear carried under its HM3 name on the nearest catalogue item: Knapsack as the
  catalogue's Backpack.
- HM3 gear with no SoHL counterpart, left off the sheet: Leather Vambraces,
  Longbow, Arrow (Longbow), Waterproofing oil, Leather cord, Fletching tools,
  Uthriem Roliri badge.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
