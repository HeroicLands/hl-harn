---
shortcode: ryssiofchert
name: {full: "Ryssi of Chert"}
type: being
subType: npc
tags: [draft]
data:
  icon: image-ryssiofcherthead
  tokenIcon: image-ryssiofcherttok
  id: 83bDi0eAHIBBA8zI
  templatePriority: null
  archetypes: [cleric, healer]
  gender: female
  born: "699.58"
  height: '5'' 4"'
  weight: "123 lbs"
  frame: scant
  appearance:
    eye_color: hazel
    hair_color: black
    skin_color: fair
    complexion: [clear]
    extra_features: [Birthmark on neck]
  packFolder: ashowerofsilver
  items:
    - {key: chood, model: commons-note-armorgear-chood}
    - {key: crobe, model: commons-note-armorgear-crobe}
    - {key: ctunic, model: commons-note-armorgear-ctunic}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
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
    - name: Left Forearm
      type: armorlocation
      system:
        isFumble: true
        isAmputate: true
        impactType: forearm
        effectiveImpact.ei5: M1
        effectiveImpact.ei9: S2
        effectiveImpact.ei13: S3
        effectiveImpact.ei17: G4
        probWeight.high: 40
        probWeight.mid: 20
        probWeight.low: 30
    - name: Right Forearm
      type: armorlocation
      system:
        isFumble: true
        isAmputate: true
        impactType: forearm
        effectiveImpact.ei5: M1
        effectiveImpact.ei9: S2
        effectiveImpact.ei13: S3
        effectiveImpact.ei17: G4
        probWeight.high: 40
        probWeight.mid: 20
        probWeight.low: 30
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
    - {shortcode: stealth, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 40, skillBase: {value: 10}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 36, skillBase: {value: 9}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 50, skillBase: {value: 10}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 26, skillBase: {value: 13}}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: language
      type: skill
      name: "Language: Emela"
      system: {shortcode: languageemela, masteryLevel: 39, skillBase: {value: 13}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: script
      type: skill
      name: "Script: Khruni"
      system: {shortcode: scriptkhruni, masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: spear
      type: skill
      name: Staff (Spear)
      system: {masteryLevel: 33, skillBase: {value: 11}}
    - {shortcode: agriculture, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: alchemy, type: skill, system: {masteryLevel: 26, skillBase: {value: 13}}}
    - {shortcode: animalcraft, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 44, skillBase: {value: 11}}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 22, skillBase: {value: 11}}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 22, skillBase: {value: 11}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 22, skillBase: {value: 11}}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: law, type: skill, system: {masteryLevel: 26, skillBase: {value: 13}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: textilecraft, type: skill, system: {masteryLevel: 26, skillBase: {value: 13}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: peoni, type: skill, system: {masteryLevel: 64, skillBase: {value: 16}}}
    - {shortcode: peonibaptism, type: invocation}
    - {shortcode: peoniblessing, type: invocation}
    - {shortcode: peonicommune, type: invocation}
    - {shortcode: peoniliturgy, type: invocation}
    - {shortcode: peonimarriage, type: invocation}
    - {shortcode: peonipassageofthesoul, type: invocation}
    - {shortcode: peoniawe, type: invocation}
    - {shortcode: peoniendure, type: invocation}
    - {shortcode: peaceofvalon, type: invocation}
    - {shortcode: tirralascure, type: invocation}
    - {shortcode: peonisaid, type: invocation}
    - {shortcode: HndArm, type: weapongear}
  system:
    species: human
    sunsign: aralius
    move: {base: 75}
    abilities:
      strength: {base: 8}
      stamina: {base: 11}
      dexterity: {base: 14}
      agility: {base: 15}
      intelligence: {base: 16}
      aura: {base: 13}
      will: {base: 11}
      eyesight: {base: 9}
      hearing: {base: 9}
      smell: {base: 10}
      voice: {base: 13}
      comeliness: {base: 12}
      morality: {base: 14}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 13}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 22}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 40}}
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
      name: "Mental Conflict"
      system: {shortcode: psimentalconflict, masteryLevelBase: 48}
    - model: commons-sohl-skill-lang
      name: "Language: Hârnic"
      system: {shortcode: langharnic, masteryLevelBase: 83}
    - model: commons-sohl-skill-lang
      name: "Language: Emela"
      system: {shortcode: langemela, masteryLevelBase: 39}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 83}
    - model: commons-sohl-skill-script
      name: "Script: Khruni"
      system: {shortcode: scriptkhruni, masteryLevelBase: 83}
    - {model: commons-sohl-skill-agri, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-mysticalability-alch, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-skill-anmcft, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 22}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 22}}
    - {model: commons-sohl-skill-herb, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-txtl, system: {masteryLevelBase: 26}}
    - model: commons-sohl-skill-ritual
      name: "Peoni"
      system: {shortcode: peoni, masteryLevelBase: 64}
    - name: "Baptism (II)"
      type: mysticalability
      system:
        shortcode: baptismii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 2
    - name: "Blessing (II)"
      type: mysticalability
      system:
        shortcode: blessingii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 2
    - name: "Commune (II)"
      type: mysticalability
      system:
        shortcode: communeii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 2
    - name: "Liturgy (II)"
      type: mysticalability
      system:
        shortcode: liturgyii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 2
    - name: "Marriage (II)"
      type: mysticalability
      system:
        shortcode: marriageii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 2
    - name: "Passage of the Soul (II)"
      type: mysticalability
      system:
        shortcode: passageofthesoulii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 2
    - name: "Awe (III)"
      type: mysticalability
      system:
        shortcode: aweiii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 3
    - name: "Endure (III)"
      type: mysticalability
      system:
        shortcode: endureiii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 3
    - name: "Peace of Valon (III)"
      type: mysticalability
      system:
        shortcode: peaceofvaloniii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 3
    - name: "Tirrala's Cure (III)"
      type: mysticalability
      system:
        shortcode: tirralascureiii
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
        levelBase: 3
    - name: "Peoni's Aid (IV)"
      type: mysticalability
      system:
        shortcode: peonisaidiv
        subType: divineincantation
        assocSkillCode: peoni
        assocAffiliationCode: peoni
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

**Apparent Age**: Early 20s
**Culture**: Feudal
**Social Class**: Cleric
**Height**: 5 feet 4 inches
**Frame**: Scant
**Weight**: 123 lbs
**Appearance/Comeliness**: Fair complexion, Average comeliness
**Hair Color**: Black
**Eye Color**: Hazel
**Obvious Medical Traits**: Birthmark on neck
**Apparent Occupation**: Ebasethe (Preistess of Peoni)
**Apparent Wealth**: Poor

# Dossier {#dossier}

## Data

**Birthdate**: 28 Peonu 699
**Birthplace**: Umbatir, Myaman Hundred, Meselynshire, Kaldor
**Sibling Rank**: 5 of 6
**Parent(s)**: Bastard - not acknowledged
**Parent Occupation**: Freehold farmer
**Estrangement**: Average
**Clanhead**: Great Grandfather
**Medical Traits**: Birthmark on neck
**Psyche Traits**: Arachnophobia (mild): afraid of spiders

## Life Story

### Who am I?

You are Ryssi of Clan Chert, though your clan name means little. You are twenty
one years old. Last spring you were ordained as an Ebasethe (Priestess of Peoni)
of the all female order of the Balm of Joy.

### Who are my family?

Your mother was widowed three years before you were born. You don’t know who
your father was, and if your mother does, she has not told you. She remarried
two years after you were born, to Farrik of Chert, a freehold farmer. Though you
bear his clan name, your step-father always reminded you that you were of clan
Chert by his sufferance, not by blood or right. Three years after they married
your mother gave birth to your half-brother, Ardin. Your elder half-siblings
were fostered with various relatives when their father died. They all belong to
clan Arlath. Your childhood might have been unhappy if it had not been for
Ebasethe Maris, the local Priestess of Peoni. She took to you and helped you
through your early years. She even taught you your letters. In your fourteenth
year your stepfather told you that he intended to betroth you to his cousin
Halir. Halir was already forty. Horrified, you confided in Ebasethe Maris, and
she somehow managed to persuade your stepfather to allow you to train as a
priestess.

### Where do I come from?

You were born and raised in Umbatir, in the Hundred of Myaman, in the Shire of
Meselyne, in the Kingdom of Kaldor. You lived in Umbatir for the first fourteen
years of your life. A small settlement of twenty-one households, you knew
everyone. Umbatir lies north east of the road between Olokand and Tashal.

At fourteen Ebasethe Maris took you to the temple in Tashal, where for the next
six years you were trained as a priestess. You lived in the temple, in the
Esolani (acolyte) quarters, but took every opportunity to explore the great city
of Tashal. Your curiosity has got you into trouble on several occasions. Upon
your ordination almost a year and a half ago your curiosity once again got the
better of you. You petitioned the temple to be allowed to leave. Your wish was
granted. You, together with Ebasethe Garythe were sent to accompany the elderly
Ebasethe Yrtha on a pilgrimage. You travelled to her birthplace, Qualdris,
before turning west to visit the shrine of Saint Bromel at Bromeleon. Between
Hutop and Jedes. You were summoned by a couple of youths to the local mine,
where there had been a collapse. Six corpses were pulled from the collapse, and
three survivors. You nursed them all back to health. You continued to Bromeleon
and then went, with Yrtha, to the leper colony at Poynter. Ebasethe Garythe
left, but you remained at Poynter and nursed Yrtha until her death. You spent
much of the year in the leper colony at Poynter. As winter began, you left, and
went to help an elderly priestess, Bredyth, minister to the village of Novelim.
In the middle of winter a guardsman from Yalen arrived, he had been sent for
help as the local lord was ill and the local priest had recently died. Bredyth
sent you, a sensible decision, as you were younger and fitter. An attractive
young yeoman’s son, Kalas of Delsin, was sent with you. You were halfway between
Novelim & Yalen when Kalas spotted someone in the river. He waded in and pulled
out an unconscious young man. The young man, Gorrys of Lunn, was extremely cold
and close to death. After plunging into the river Kalas, too, was freezing. The
three of you struggled into Yalen in a blizzard. You left the men in the care of
Gorrys’ family and went to the manor house. The old lord was weak and feverish.
Despite your efforts, he died ten days later. The lord’s son let it be known
that you were no longer welcome, so you left for Bromeleon. From Bromeleon you
were sent to the sheriff in Hutop, to deliver a message. The sheriff had died
and the acting sheriff, a coarse man with little respect for you, read it and
them told you to deliver it to the constable at Jedes instead.

### Who are my friends?

You have few true friends. You’ve met several people over your last few months
in this part of Kaldor. You’ve decided to travel from settlement to settlement,
staying with the resident priests and getting to know the area.

### What can I do?

You’re a farmers daughter and your church encourages knowledge of agriculture,
you can cook, you have helped lay out corpses, you are literate and can
illuminate manuscripts, though not well. You have the basics of several healing
skills. You know a little about a lot, law, mathematics, folklore etc.

### What do I own?

You own nothing! The goddess will provide for you. Praise be to Peoni! The
church of Peoni provides the clothes that you wear. Your robes are ceremonially
changed at the beginning of each season. You currently wear the white robes of
winter: you have a long-sleeved ankle length wool robe; a short sleeved thigh
length wool over-tunic; a wool hood, and a pair of leather shoes. In a little
over ten days you must attend the Turning Ceremony, to receive the green robes
of Spring. You carry a knife, to eat with. You have neither money nor goods, but
your calling means that you are guaranteed hospitality in most villages.

### Where am I going?

You are travelling to Jedes, you have a message for the constable. After that,
who knows? You are an Ebasethe and should return to your temple in Tashal.
However, you’d rather explore this area. If people keep asking you for help, how
can you refuse? You can justify your stay for as long as you’re doing the
goddess’ work. Last night you stayed in the village of Calsite, asking
hospitality of the Peonian Priestess. Ondren of Lemra, one of the miners you
nursed was also there. He has offered to escort you to Jedes.

### Religion

Most people worship your goddess, gentle Peoni, goddess of healing and
agriculture. You can be sure of charity and aid from the pious, but the goddess
preaches a life of celibacy poverty and service for her clergy. You should take
little, and expect little, from the lay worshippers.

The nobles worship Larani, goddess of the feudal ideal. Most noble lords will
treat you respectfully, in most cases this is genuine respect for your calling.
All nobles know that a lack of respect for the ‘peasants goddess’ can create
problems.

Wanton Halea, goddess of selfishness is becoming popular with many merchants and
freemen. You should preach against her ways.

Ilvir the craven lord is followed by some. His followers preach of fate and
mysticism, some practice animal sacrifice. His followers should be gently guided
to the true path.

Morgath, Naveh, and Agrik are dark and evil; bringers of death, chaos and
destruction. Following them will damn your eternal soul.

### ASOLADE HUNDRED

#### Background

Asolade Hundred is in the south-western corner of the Kingdom of Kaldor. The
Kald River forms the northeastern boundary, the Osel river, the southern
boundary. The western part of the hundred is mostly flat and fertile farmland.
The settlements are mostly manorial villages, similar to your own home village.
The largest settlement is Jedes, with its tall and imposing keep. There is a
monastery to the south, Bromeleon is the home of the shrine to St. Bromel and
contains a large hospital. The monks also maintain a leper colony nearby. There
are two mining settlements in the hills, one Orofal, mines copper, the other,
Tasinald, is a lead mine. The eastern part of the hundred is heavily forested
and sparsely populated.

The roads are poor and can be dangerous, but all roads lead to Tashal, the
capital, a great city where wise old King Miginath rules. To the east lies
Daynora Hundred and Hutop Keep, home of the Sheriff of Osel, keeper of the
king’s peace.

#### Law

The manor lords hold court irregularly, they deal with disputes between the
serfs in their village. Most of the manor lords owe fealty to Earl Dariune, a
mighty lord who lives in a huge castle in far off Kiban. A constable, Sir
Shernath Mirdarne, rules Jedes on behalf of the earl. The constable is a
powerful man, able to call upon dozens of knights and men-at-arms. As Earl
Dariune’s representative in the hundred, he can hold court over his vassals. But
he is not above the king’s law.

The representative of the king’s law within the hundred is the Bailiff of the
Hundred. Serious disputes may reach the sheriffs court in Hutop, or even the
king.

## Conversion notes

This SoHL actor is a first-pass conversion of the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Mental Conflict (HM3 psionic, ML 48) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Melee 33 is the mean of the HM3 weapon skills Staff (Spear) 33.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 52 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Oratory 42, Unarmed
  48, Condition 50, Weatherlore 36.
- Invocations are carried as divine incantations at the circle HM3 states,
  tested against the ritual skill named for the deity.
- HM3 gear with no SoHL counterpart, left off the sheet: Hand/Arm.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
