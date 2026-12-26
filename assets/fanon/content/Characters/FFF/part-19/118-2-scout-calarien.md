---
shortcode: calarien
name: {full: Calarien}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [skirmisher]
  gender: female
  species: aenarin
  height: '5'' 0"'
  weight: 112 lbs
  frame: light
  appearance:
    eye_color: green
    hair_color: red
    skin_color: fair
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [siem]}
  packFolder: fffmilitary
  occupation: Ranger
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 68, skillBase: {value: 12}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 66, skillBase: {value: 11}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 59, skillBase: {value: 14}}}
    - {shortcode: legerdemain, type: skill, system: {masteryLevel: 36, skillBase: {value: 14}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 87, skillBase: {value: 17}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 44, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 91, skillBase: {value: 18}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - shortcode: musician
      type: skill
      name: Harp (Musician)
      system: {masteryLevel: 47, skillBase: {value: 15}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 28, skillBase: {value: 14}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 62, skillBase: {value: 15}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 73, skillBase: {value: 13}}
    - shortcode: language
      type: skill
      name: "Language: Jarinese (Taelda dialect)"
      system: {shortcode: languagejarinesetaeldadialect, masteryLevel: 30, skillBase: {value: 13}}
    - shortcode: siem
      type: skill
      system: {masteryLevel: 32, skillBase: {value: 16}, ritual: {piety: 36}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 63, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: bow, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - shortcode: bow
      type: skill
      name: Hartbow (Bow)
      system: {shortcode: hartbowbow, masteryLevel: 72, skillBase: {value: 14}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 51, skillBase: {value: 12}}}
    - shortcode: sword
      type: skill
      name: Longknife (Sword)
      system: {shortcode: longknifesword, masteryLevel: 62, skillBase: {value: 12}}
    - {shortcode: agriculture, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - shortcode: animalcraft
      type: skill
      name: Dogcraft (Animalcraft)
      system: {masteryLevel: 28, skillBase: {value: 14}}
    - {shortcode: fletching, type: skill, system: {masteryLevel: 38, skillBase: {value: 17}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 47, skillBase: {value: 15}}}
    - {shortcode: hunting, type: skill, system: {masteryLevel: 44, skillBase: {value: 14}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 50, skillBase: {value: 12}}}
    - {shortcode: timbercraft, type: skill, system: {masteryLevel: 24, skillBase: {value: 8}}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 63, skillBase: {value: 15}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 65, skillBase: {value: 16}}}
    - shortcode: prescience
      type: psionic
      name: Prescience (F2)
      system: {masteryLevel: 25, skillBase: {value: 17}}
    - name: Diagnose Plant of Animal Disease (I)
      type: invocation
      system: {diety: Siem, circle: 1}
    - {name: Uldin’s Tent (I), type: invocation, system: {diety: Siem, circle: 1}}
    - {name: Spark (I), type: invocation, system: {diety: Siem, circle: 1}}
    - {name: Cure Plant or Animal (II), type: invocation, system: {diety: Siem, circle: 2}}
    - {name: Little Sun (II), type: invocation, system: {diety: Siem, circle: 2}}
    - {shortcode: LtScoat, type: armorgear}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: CLeg, type: armorgear}
    - {shortcode: MByr, type: armorgear}
    - {shortcode: PlVamb, type: armorgear}
    - {shortcode: HBw, type: weapongear, system: {assocSkill: "Hartbow (Bow)"}}
    - shortcode: LKni
      type: weapongear
      system: {assocSkill: "Longknife (Sword)", weaponQuality: 15}
    - {name: Acorn cloak clasp, type: miscgear, system: {quantity: 1}}
    - {shortcode: beltpouchl3, type: containergear}
    - {shortcode: bowstring, type: miscgear}
    - {name: Drydust x5, type: miscgear, system: {quantity: 1}}
    - {name: Flint, type: miscgear, system: {quantity: 1}}
    - {name: Steel, type: miscgear, system: {quantity: 1}}
    - {shortcode: beltwaist, type: miscgear}
    - {shortcode: quiversmsh, type: miscgear}
    - {name: Rogryn’s acorns x4, type: miscgear, system: {quantity: 1}}
    - {shortcode: waterskinsm, type: miscgear}
    - {name: Wooden azure bowl, type: miscgear, system: {quantity: 1}}
    - {shortcode: pence, type: miscgear, system: {quantity: 14}}
    - {shortcode: pursebuckram, type: containergear, name: Coin purse}
  system:
    species: aenarin
    sunsign: hirin
    move: {base: 14}
    abilities:
      strength: {base: 9}
      stamina: {base: 10}
      dexterity: {base: 14}
      agility: {base: 14}
      intelligence: {base: 12}
      aura: {base: 17}
      will: {base: 14}
      eyesight: {base: 17}
      hearing: {base: 16}
      smell: {base: 15}
      voice: {base: 14}
      comeliness: {base: 16}
      morality: {base: 13}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 18}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 15}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 16}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 17}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 18}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 14}}
    - {model: sohl-sohl-skill-archery, system: {masteryLevelBase: 64}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 91}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 68}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 39}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 63}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 42}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 59}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 70}}
    - {model: sohl-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 62}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 87}}
    - {model: sohl-sohl-skill-srvl, system: {masteryLevelBase: 50}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {masteryLevelBase: 44}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 60}}
    - {model: sohl-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: sohl-sohl-mysticalability-sprt}
    - model: sohl-sohl-skill-spirit
      name: Prescience
      system: {shortcode: psiprescience, masteryLevelBase: 25}
    - {model: sohl-sohl-skill-lgdm, system: {masteryLevelBase: 36}}
    - model: sohl-sohl-skill-musc
      name: Harp (Musician)
      system: {shortcode: muscharpmusician, masteryLevelBase: 47}
    - model: sohl-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 73}
    - model: sohl-sohl-skill-lang
      name: "Language: Jarinese (Taelda dialect)"
      system: {shortcode: langjarinesetaeldadialect, masteryLevelBase: 30}
    - {model: sohl-sohl-skill-agri, system: {masteryLevelBase: 33}}
    - model: sohl-sohl-skill-anmcft
      name: Dogcraft (Animalcraft)
      system: {shortcode: anmcftdogcraftanimalcraft, masteryLevelBase: 28}
    - {model: sohl-sohl-skill-fltch, system: {masteryLevelBase: 38}}
    - {model: sohl-sohl-skill-herb, system: {masteryLevelBase: 47}}
    - {model: sohl-sohl-skill-timb, system: {masteryLevelBase: 24}}
    - {model: sohl-sohl-skill-trak, system: {masteryLevelBase: 63}}
    - {model: sohl-sohl-armorgear-ltscoat}
    - {model: sohl-sohl-armorgear-ltcboot}
    - {model: sohl-sohl-armorgear-cleg}
    - {model: sohl-sohl-armorgear-mbyr}
    - {model: sohl-sohl-armorgear-plvamb}
    - {model: sohl-sohl-weapongear-lkni}
    - {model: sohl-sohl-containergear-beltpouchl3}
    - {model: sohl-sohl-miscgear-fletchkit}
    - {model: sohl-sohl-miscgear-beltwaist}
    - {model: sohl-sohl-containergear-quiversmsh}
    - {model: sohl-sohl-miscgear-pence, system: {quantity: 14}}
    - {model: sohl-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Siem, type: affiliation, system: {shortcode: siem, subType: divine}}
    - name: Siem
      type: skill
      system:
        subType: mystical
        shortcode: siem
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 32
    - name: Diagnose Plant of Animal Disease (I)
      type: mysticalability
      system:
        shortcode: diagnoseplantofanimaldiseasei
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
    - name: Spark (I)
      type: mysticalability
      system:
        shortcode: sparki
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
    - name: Little Sun (II)
      type: mysticalability
      system:
        shortcode: littlesunii
        subType: divineincantation
        assocSkillCode: siem
        assocAffiliationCode: siem
        levelBase: 2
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
**Apparent Age**: Young adult
**Culture**: Feudal
**Social Class**: Freeman (unguilded)
**Height**: 5 ft 0 in
**Frame**: Light
**Weight**: 112 lb
**Appearance**: Handsome
**Hair Colour**: Red
**Eye Colour**: Green
**Voice**: Excellent
**Obvious Medical Traits**: Birthmark (white hair)
**Apparent Occupation**: Hunter / forester
**Apparent Wealth**: Some
**Weapons**: Bow, longknife
**Armour**: Mail byrnie; plate vambraces; leather tunic, leggings, calf boots
**Companions**: Sammavael
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 118-2 Scout
**Birthday**: Unknown (Hirin)
**Appearance**: Age unk (approx. 17 yrs), height 5’0”, light frame, weight 112 lb, handsome appearance, fair complexion, red hair, green eyes
**Medical/Psyche**: Birthmark (white shock of hair); xenophobia (moderate)
**Size**: 5
**Languages**: Hârnic 13/73, Jarinese (Taelda dialect) 13/30
**Religion**: Ritual: Siem 16/32; Piety: 36
**Invocations**: Diagnose Plant of Animal Disease I, Uldin’s Tent I, Spark I, Cure Plant or Animal II, Little Sun II
**Psionics**: Prescience 17/25
**Armor**: Leather surcoat and calf boots; cloth leggings; Sindarin mail byrnie (½ weight) and plate vambraces (½ weight). Carries a hartbow (WQ16) and Sindarin longknife.
**Other Equipment**: Acorn cloak clasp, belt pouch, bowstrings x10, drydust x5, flint & steel, leather belt, quiver, Rogryn’s acorns x4, waterskin, wooden azure bowl.
**Valuables**: 14d in silver in a money pouch.
**Notes**: Calarien is deathly afraid of strangers. Her time with Sammavael helped her to master her fear somewhat, but she is still quite shy and reserved around those she doesn’t know and trust.

## Biography

In early 718, in the dark city of Golotha, an urchin girl attempted to cut a
cloaked stranger’s purse. Suddenly, the girl’s hand was caught in an iron grip.
She yelped in surprise and struggled, but her wrist was held fast. As she looked
up into the dark cavern of the stranger’s hood, she heard him whisper a single
word – “Aenarin.”

The grip upon her wrist was gone. She fled, but in her fear and haste she failed
to see the group of rough men ahead until she barrelled right into them. Within
moments strong hands held her fast and the next day she stood in chains upon the
auction block in Golotha’s market square, hungry eyes studying her intently.

The bidding was fierce, but then the crowd was stunned into silence by a bid
more than double the previous amount. When the winning bidder stepped forward to
claim his prize, the girl was terrified to see the same cloaked stranger that
had grasped her wrist the day before. She was quickly taken aboard a ship with
eleven other slaves and secured in the dark hold, her future uncertain. It was
only when the ship arrived at its destination – the fabled city of Ulfshafen –
that the slaves learned the true nature of the vessel and its crew. The cloaked
man, revealed to be an elf by the name of Sammavael Soranor, personally removed
the shackles from the girl’s wrists and gave her a name – Calarien. She was told
of her half-elven heritage and welcomed into Evael. She fled.

When Samm found her, he recognized the fear and turmoil within the girl, he had
seen it many times before. He offered to take her wherever she wished to go. For
over a year they travelled together throughout the wilds of Harn, Calarien
leading and Samm following and teaching her a small measure of his knowledge and
woodcraft. They arrived in the foothills of the Sorkin Mountains where Samm knew
a small group of Uthriem Roliri dwelt. It was there, among the Brotherhood that
Calarien chose to remain for a time. Bidding Samm farewell, Calarien was taken
in as a member of the rangers and finally found some small measure of peace for
her troubled soul.

## Adventure Hooks

The Gargun Gauntlet: The PCs are traveling with a Silver Way caravan and are set
upon by a band of gargu-viasal out of Fana. Calarien and her Uthriem Roliri
companions appear out of the forest to lend aid to the beleaguered caravan.

Who is She? The PCs are passing through the Sorkin foothills and come across the
scene of a battle. A beautiful young woman lays amidst several slain foes
(brigands, gargun, etc.). After she is tended and regains consciousness, she
asks the PCs to help her return “home”.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 19" on
Lythia.com (Writer: Andrew Buyan; Artist: Richard Luschek; Layout: Kerry Mould;
Reviewer: Rob Barnes; Art Sponsor: Andrew Buyan), and is "fanon", a derivative
work of copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 56 is the mean of the HM3 weapon skills Sword 51, Longknife (Sword) 62.
- Archery 64 is the mean of the HM3 bow skills Bow 56, Hartbow (Bow) 72.
- Prescience (HM3 psionic, ML 25) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Ritual Siem 32 as a mystical skill, beside the Siem affiliation. Piety 36 has
  no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 39 as
  Discourse; Bow 56 as Archery; Hartbow (Bow) 72 as Archery.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 66, Oratory
  28, Unarmed 52, Foraging 42, Hunting 44, Weatherlore 65.
- Invocations are carried as divine incantations at the circle HM3 states,
  tested against the ritual skill named for the deity.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Hartbow, Acorn cloak
  clasp, Drydust x5, Flint, Steel, Rogryn’s acorns x4, Water skin, sm, Wooden
  azure bowl.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
