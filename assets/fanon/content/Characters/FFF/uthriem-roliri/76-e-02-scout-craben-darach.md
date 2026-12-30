---
shortcode: crabendarach
name: {full: Craben Darach}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [skirmisher]
  gender: male
  species: humanflk
  born: 690.213
  height: '5'' 9"'
  weight: 157 lbs
  frame: medium
  appearance: {eye_color: green, hair_color: black, complexion: [], extra_features: []}
  harnworld: {realm: "", ritual: [siem]}
  packFolder: fffmilitary
  occupation: Scout and Uthriem Roliri Ranger
  items:
    - {key: ltcowl, model: commons-note-armorgear-ltcowl}
    - {key: lttunic, model: commons-note-armorgear-lttunic}
    - {key: lttrsr, model: commons-note-armorgear-lttrsr}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - {key: kvamb, model: commons-note-armorgear-kvamb}
    - key: lkni
      model: commons-note-weapongear-lkni
      hm3: {system: {assocSkill: "Longknife (Sword)"}}
    - key: haxe
      model: commons-note-weapongear-haxe
      hm3: {system: {assocSkill: "Handaxe (Axe)"}}
    - key: lbw100
      model: commons-note-weapongear-lbw100
      hm3: {system: {assocSkill: "Longbow (Bow)"}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 64}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 65}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 68}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 90}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 68}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 56}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 36}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 28}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 39}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36}}
    - {shortcode: language, type: skill, name: "Language: Jarinese", system: {masteryLevel: 62}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {shortcode: languageharnic, masteryLevel: 60}
    - shortcode: language
      type: skill
      name: "Language: Sindarin"
      system: {shortcode: languagesindarin, masteryLevel: 24}
    - shortcode: language
      type: skill
      name: "Language: Orbaalese"
      system: {shortcode: languageorbaalese, masteryLevel: 36}
    - shortcode: language
      type: skill
      name: "Language: Tulwyn"
      system: {shortcode: languagetulwyn, masteryLevel: 24}
    - shortcode: language
      type: skill
      name: "Language: Anoan"
      system: {shortcode: languageanoan, masteryLevel: 24}
    - {shortcode: script, type: skill, name: "Script: Lakise", system: {masteryLevel: 80}}
    - {shortcode: siem, type: skill, system: {masteryLevel: 38, ritual: {piety: 30}}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 65}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 64}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 82}}
    - {shortcode: sword, type: skill, name: Longknife (Sword), system: {masteryLevel: 64}}
    - {shortcode: axe, type: skill, name: Handaxe (Axe), system: {masteryLevel: 30}}
    - {shortcode: bow, type: skill, name: Longbow (Bow), system: {masteryLevel: 96}}
    - {shortcode: animalcraft, type: skill, name: Horse (Animalcraft), system: {masteryLevel: 26}}
    - {shortcode: fletching, type: skill, name: Bowyer (Fletching), system: {masteryLevel: 72}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 39}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 26}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 24}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 45}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 75}}
    - {shortcode: timbercraft, type: skill, system: {masteryLevel: 48}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 60}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 39}}
    - {name: Uldin’s Tent (I), type: invocation, system: {diety: Siem, circle: 1}}
    - {name: Spark (I), type: invocation, system: {diety: Siem, circle: 1}}
    - {name: Little Sun (II), type: invocation, system: {diety: Siem, circle: 2}}
    - {name: Forget (III), type: invocation, system: {diety: Siem, circle: 3}}
    - {name: Sweet Dreams (III), type: invocation, system: {diety: Siem, circle: 3}}
  system:
    species: human
    sunsign: hirin/tarael
    move: {base: 16}
    abilities:
      strength: {base: 14}
      stamina: {base: 14}
      dexterity: {base: 17}
      agility: {base: 16}
      intelligence: {base: 13}
      aura: {base: 10}
      will: {base: 11}
      eyesight: {base: 14}
      hearing: {base: 12}
      smell: {base: 10}
      voice: {base: 12}
      comeliness: {base: 13}
      morality: {base: 11}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 12}}
    - {model: commons-sohl-skill-archery, system: {masteryLevelBase: 96}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 64}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 47}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 82}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 90}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: commons-sohl-mysticalability-sprt}
    - model: commons-sohl-skill-lang
      name: "Language: Jarinese"
      system: {shortcode: langjarinese, masteryLevelBase: 62}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 60}
    - model: commons-sohl-skill-lang
      name: "Language: Sindarin"
      system: {shortcode: langsindarin, masteryLevelBase: 24}
    - model: commons-sohl-skill-lang
      name: "Language: Orbaalese"
      system: {shortcode: langorbaalese, masteryLevelBase: 36}
    - model: commons-sohl-skill-lang
      name: "Language: Tulwyn"
      system: {shortcode: langtulwyn, masteryLevelBase: 24}
    - model: commons-sohl-skill-lang
      name: "Language: Anoan"
      system: {shortcode: langanoan, masteryLevelBase: 24}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 80}
    - model: commons-sohl-skill-anmcft
      name: Horse (Animalcraft)
      system: {shortcode: anmcfthorseanimalcraft, masteryLevelBase: 26}
    - model: commons-sohl-skill-fltch
      name: Bowyer (Fletching)
      system: {shortcode: fltchbowyerfletching, masteryLevelBase: 72}
    - {model: commons-sohl-skill-herb, system: {masteryLevelBase: 24}}
    - {model: commons-sohl-skill-timb, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-trak, system: {masteryLevelBase: 60}}
    - {name: Siem, type: affiliation, system: {shortcode: siem, subType: divine}}
    - name: Siem
      type: skill
      system:
        subType: mystical
        shortcode: siem
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 38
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
    - name: Little Sun (II)
      type: mysticalability
      system:
        shortcode: littlesunii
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
    - name: Sweet Dreams (III)
      type: mysticalability
      system:
        shortcode: sweetdreamsiii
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

**Name**: Craben Darach
**Species**: Human
**Sex**: Male
**Apparent Age**: Late twenties
**Culture**: Feudal
**Social Class**: Unguilded
**Height**: 5 ft 9 in
**Frame**: Medium
**Weight**: 157 lbs.
**Appearance**: Attractive
**Hair Color**: Black
**Eye Color**: Green
**Voice**: Average
**Obvious Medical Traits**: None
**Apparent Occupation**: Scout
**Apparent Wealth**: Low
**Weapons**: Longbow, handaxe, longknife
**Armor**: Leather
**Companions**: None
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 76-E-02 Scout
**Birthday**: 3 Halane 690 (Hirin/Tarael)
**Medical/Psyche**: Persecution complex (slight)
**Languages**: Jarinese 62, Harnic 60, Sindarin 24, Orbaalese 36, Tulwyn 24, Anoan 24
**Scripts**: Lakise 80
**Religion**: Ritual: Siem 38; Piety: 30.
**Invocations**: Uldin’s Tent I, Spark I, Little Sun II, Forget III, Sweet Dreams III
**Armor**: Leather cowl, tunic, leggings, and calf boots; kurbul vambraces. Longknife, handaxe, longbow
**Notes**: Carries some Bladesharp Oil, Drydust, and a handful of Rogyn’s Acorns (see Uthriem Roliri).

## Biography

When Craben was 11 years old, his father was killed during the taking of Quimen
Castle by the Agrikan Order of the Crimson Dancer. Craben and his mother were
captured by Ivinian mercenaries taking part in the attack and were sold as
thralls to a Jarin man from Ulfshafen, who freed them upon returning to Evael.

Craben learned many woodland skills as a youth in Evael. Apprenticed to a
bowyer, he became a devoted archer, training rigorously on his own and with
Ulfshafen’s Jarin levy. After winning the archery competition at the Festival of
Amar at the age of 19, Craben sought a place in the Sindarin Rangers but was
denied. He left Evael shortly thereafter as an apprentice to an Uthriem Roliri
Ranger.

During his training, Craben traveled extensively along the Salt Route, where he
became familiar with the ways of the Tulwyn and Chelni tribes. He also gained
considerable experience with gargun through many patrols into the Felsha
Mountains.

Craben grew up hearing stories of the Ivinian invasion and occupation of Jara
from his mother and other freed Jarin thralls in Evael. Upon becoming a Ranger,
Craben requested to be posted in Orbaal, where he quickly fell in with members
of the Jarin resistance effort. His skills have been crucial to the success of a
handful of attacks on Ivinian traders—attacks that have, so far, been blamed on
gargun or tribesmen.

Craben is now based in Leriel and finds work guiding Ilviran pilgrims to
Araka-Kalai. He has also worked as a scout for trade caravans traveling along
the Fur Road and through the Jahl Mountains.

Like many of his Jarin countrymen, Craben is highly independent, extremely
proud, and moody. Although usually calm and quiet, Craben is quick to take
offense when he feels someone is talking down to him or ordering him around.
While growing up in Ulfshafen, Craben grew to resent the Sindarin for what he
saw as their condescension and superior attitude toward humans.

## Adventure Hooks

Guard duty: The PCs have hired on as mercenaries guarding a Fur Road caravan or
pilgrims going to Araka-Kalai. Craben is along as a guide.

Deliver the message: Craben is a talented bowyer, and one of the only ones in
southern Orbaal. He offers the PCs a good discount on bows or arrows in return
for delivering a package for him.

Watch your back: Craben takes offense at the words of one of the PCs (especially
one who looks Ivinian). Although smart enough to know when he’s outnumbered,
Craben is unlikely to forget the insult.

## Credits

This character is taken from "Friends, Foes, and Followers, Uthriem Roliri" on
Lythia.com (Author: Brent Bailey; Photoillustration: Brent Bailey; Photo source:
Realm Collections (realmcollections.com)), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 47 is the mean of the HM3 weapon skills Longknife (Sword) 64, Handaxe
  (Axe) 30.
- Archery 96 is the mean of the HM3 bow skills Longbow (Bow) 96.
- Ritual Siem 38 as a mystical skill, beside the Siem affiliation. Piety 30 has
  no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 39 as
  Discourse; Longbow (Bow) 96 as Archery.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 65, Oratory
  28, Unarmed 64, Foraging 39, Weatherlore 39.
- Invocations are carried as divine incantations at the circle HM3 states,
  tested against the ritual skill named for the deity.
- HM3 gear with no SoHL counterpart, left off the sheet: Longbow.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
