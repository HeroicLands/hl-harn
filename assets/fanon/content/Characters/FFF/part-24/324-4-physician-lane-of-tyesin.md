---
shortcode: laneoftyesin
name: {full: Lanë of Tyesin}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [healer]
  gender: male
  species: humanflk
  age: 30
  born: 690.232
  height: '5'' 8"'
  weight: 153 lbs
  frame: medium
  appearance:
    eye_color: green
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [agrik]}
  packFolder: fffguilded
  affiliations: {fffroughnecks: {rank: 1}}
  occupation: Agrikan Physician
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 57, skillBase: {value: 14}}}
    - shortcode: rhetoric
      type: skill
      name: Interrogation (Rhetoric)
      system: {shortcode: interrogationrhetoric, masteryLevel: 74, skillBase: {value: 14}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 24, skillBase: {value: 8}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 84, skillBase: {value: 14}}
    - shortcode: agrik
      type: skill
      system: {masteryLevel: 26, skillBase: {value: 13}, ritual: {piety: 20}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: club, type: skill, system: {masteryLevel: 58, skillBase: {value: 12}}}
    - shortcode: club
      type: skill
      name: Mace (Club)
      system: {shortcode: maceclub, masteryLevel: 76, skillBase: {value: 12}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 80, skillBase: {value: 16}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - name: Roundshield
      type: skill
      system: {type: Combat, masteryLevel: 48, skillBase: {value: 12}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: whip, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - {shortcode: alchemy, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: animalcraft, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - shortcode: animalcraft
      type: skill
      name: Oxcraft (Animalcraft)
      system: {shortcode: oxcraftanimalcraft, masteryLevel: 50, skillBase: {value: 12}}
    - {shortcode: brewing, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 60, skillBase: {value: 14}}}
    - shortcode: herblore
      type: skill
      name: Medicinal (Herblore)
      system: {shortcode: medicinalherblore, masteryLevel: 80, skillBase: {value: 14}}
    - {shortcode: perfumery, type: skill, system: {masteryLevel: 51, skillBase: {value: 17}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 54, skillBase: {value: 13}}}
    - shortcode: physician
      type: skill
      name: Surgery (Physician)
      system: {shortcode: surgeryphysician, masteryLevel: 69, skillBase: {value: 13}}
    - shortcode: physician
      type: skill
      name: Torture (Physician)
      system: {shortcode: torturephysician, masteryLevel: 69, skillBase: {value: 13}}
    - {shortcode: woodcraft, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: RHbk, type: armorgear}
    - name: Cloth Shirt
      type: armorgear
      system:
        material: Cloth
        locations: [Forearm, Elbow, Upper Arm, Shoulder, Thorax, Abdomen]
        protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    - {shortcode: CLeg, type: armorgear}
    - {name: Wool long hood/cowl, type: miscgear, system: {quantity: 1}}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: Dgr, type: weapongear}
    - {shortcode: Mce, type: weapongear, system: {assocSkill: "Mace (Club)"}}
    - {shortcode: Whp, type: weapongear}
    - {shortcode: beltpouchl3, type: containergear}
    - {shortcode: pence, type: miscgear, system: {quantity: 38}}
    - {shortcode: RndSh, type: weapongear, system: {piercing: -1, assocSkill: "Roundshield"}}
    - {shortcode: Spr, type: weapongear}
  system:
    species: human
    sunsign: tarael
    move: {base: 8}
    abilities:
      strength: {base: 13}
      stamina: {base: 11}
      dexterity: {base: 11}
      agility: {base: 16}
      intelligence: {base: 17}
      aura: {base: 12}
      will: {base: 13}
      eyesight: {base: 10}
      hearing: {base: 9}
      smell: {base: 16}
      voice: {base: 8}
      comeliness: {base: 14}
      morality: {base: 10}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 16}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 16}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 17}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 7}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 8}}
    - {model: sohl-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 52}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 57}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 60}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 60}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 58}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 80}}
    - {model: sohl-sohl-skill-pysn, system: {masteryLevelBase: 54}}
    - {model: sohl-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 24}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 45}}
    - {model: sohl-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: sohl-sohl-mysticalability-sprt}
    - model: sohl-sohl-skill-dscr
      name: Interrogation (Rhetoric)
      system: {shortcode: dscrinterrogationrhetoric, masteryLevelBase: 74}
    - model: sohl-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 83}
    - model: sohl-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 84}
    - {model: sohl-sohl-mysticalability-alch, system: {masteryLevelBase: 75}}
    - {model: sohl-sohl-skill-anmcft, system: {masteryLevelBase: 48}}
    - model: sohl-sohl-skill-anmcft
      name: Oxcraft (Animalcraft)
      system: {shortcode: anmcftoxcraftanimalcraft, masteryLevelBase: 50}
    - {model: sohl-sohl-skill-brew, system: {masteryLevelBase: 42}}
    - {model: sohl-sohl-skill-embl, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-herb, system: {masteryLevelBase: 60}}
    - model: sohl-sohl-skill-herb
      name: Medicinal (Herblore)
      system: {shortcode: herbmedicinalherblore, masteryLevelBase: 80}
    - {model: sohl-sohl-skill-pfmy, system: {masteryLevelBase: 51}}
    - model: sohl-sohl-skill-pysn
      name: Surgery (Physician)
      system: {shortcode: pysnsurgeryphysician, masteryLevelBase: 69}
    - model: sohl-sohl-skill-pysn
      name: Torture (Physician)
      system: {shortcode: pysntorturephysician, masteryLevelBase: 69}
    - {model: sohl-sohl-skill-wood, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-armorgear-rhbk}
    - {model: sohl-sohl-armorgear-cleg}
    - {model: sohl-sohl-armorgear-ltcboot}
    - {model: sohl-sohl-weapongear-dgr}
    - {model: sohl-sohl-weapongear-whp}
    - {model: sohl-sohl-containergear-beltpouchl3}
    - {model: sohl-sohl-miscgear-pence, system: {quantity: 38}}
    - {model: sohl-sohl-weapongear-rndsh}
    - {model: sohl-sohl-weapongear-spr}
    - {name: Agrik, type: affiliation, system: {shortcode: agrik, subType: divine}}
    - name: Agrik
      type: skill
      system:
        subType: mystical
        shortcode: agrik
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 26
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
**Social Class**: Freeman (guilded)
**Height**: 5 ft 7 in
**Frame**: Medium
**Weight**: 153 lb
**Appearance**: Attractive
**Hair Colour**: Brown
**Eye Colour**: Green
**Voice**: Unpleasant
**Obvious Medical Traits**: No Medical Traits
**Apparent Occupation**: Man at Arms
**Apparent Wealth**: Some
**Weapons**: Mace, Whip
**Armour**: Ring Hauberk
**Companions**: Roughnecks, Baggage Train
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 324-4 Physician
**Birthday**: 22 Halane 690 (Tarael)
**Appearance**: Age 30, height 5’ 8”, medium frame, weight 153 lb, attractive appearance, medium complexion, Brown hair, green eyes
**Medical/Psyche**: No Medical/Psyche Traits
**Size**: 6
**Languages**: Hârnic 13/83
**Scripts**: Lakise 14/84
**Religion**: Agrik Ritual: 13/26; Piety: 20
**Armor**: Ring Hauberk, Cloth shirt and breeches, wool long hood/cowl, leather calf boots, Dagger, Mace, Whip.
**Other Equipment**: Belt pouch
**Valuables**: 38d in silver
**Notes**:

## Biography

Physician

Lanë was born in Techen, Rethem, the 3rd child of an apothecary. He was
apprenticed to a now-dead physician, Maen of Feltara, in Golotha, whose
physician’s guild license was seized by Shorka of Larsi, who paid Lia-Kavair
thugs to take it by force. Only the timely assigned task to fetch herbs from a
local apothecary saved Lanë from the same fate. He managed to escape from
Golotha, making his way to Hyen Keep, where he was accepted into the Order of
The Copper Hook.

Lanë’s physician training came to light, and he was ushered into another
training program that produced a reasonable alchemist, surgeon, and torturer but
a better-than-average herbalist and interrogator. Lanë followed T’kelen
(Sergeant) Rasczak into the baggage train, where his presence allowed for his
services to be provided to a broader array of the company’s men.

When not providing his standard services, Lanë provides members of the Hook with
barber services. He cuts and trims hair, beards, moustaches, nails, and pulls
teeth. He makes soaps, beard tonics, hair balms, and balms that he sells for
extra pennies. He preaches the need for cleanliness and hygiene, especially in
field conditions. He inspects troops' feet, nails, and teeth whenever possible.

Lanë has his own cart/wagon in the baggage train. It contains medicinal goods,
surgical and torture tools, hair and beard tonic oils, and balms. He provides
space for Uthena of Lyrken (camp follower) to ride on his cart/wagon. Lanë has
taught her grooming and hygiene skills. He turns a blind eye to the extra
services she provides during paid baths.

## Adventure Hooks

Short arm check. A Copper Hook squad comes out of the Moor with a significant
pubic lice (crabs) infestation and is required to have an inspection performed.
The team will then be deloused before being allowed into the camp for resupply.
It’s cold, and the troopers are unhappy about the inspection requirements.

Critical Information. Company men bring a mercenary into camp, and he knows
where a captured Rethemi knight is being held. They need information fast before
the knight is moved.

Collecting herbs. The Tesien Moor has some crucial herbs for medicines, such as
beard balm. He takes some time from the convoy to collect herbs they came
across, but he notices unusual tracks near one of the herb bushes.

Smugglers den. Avner of Gorth, the local Lia-Kavair boss and smuggler, wants
Lanë to harvest lucrative herbs for his contacts in Golotha and Selvos.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 24" on
Lythia.com (Writer: Phil Calkins; Editors: Lauri Tuiskuharju, Joe Adams, Kerry
Mould; Artist: Richard Luschek; Layout: Kerry Mould; Art Sponsor: Phil & Hunter
Calkins), and is "fanon", a derivative work of copyrighted material by Columbia
Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 58 is the mean of the HM3 weapon skills Club 58, Mace (Club) 76, Dagger
  55, Spear 48, Whip 55.
- Ritual Agrik 26 as a mystical skill, beside the Agrik affiliation. Piety 20
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 57 as
  Discourse; Interrogation (Rhetoric) 74 as Discourse; Woodcraft 48 as
  Woodworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 60, Oratory
  42, Unarmed 65, Roundshield 48.
- HM3 gear with no SoHL counterpart, left off the sheet: Cloth Shirt, Wool long
  hood/cowl, Mace.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
