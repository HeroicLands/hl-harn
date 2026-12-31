---
shortcode: tumisofqueldstan
name: {full: Tumis of Queldstan}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [artisan]
  gender: male
  species: humanflk
  age: 40
  born: 680.247
  height: '5'' 5"'
  weight: 155 lbs
  frame: heavy
  appearance:
    eye_color: gray
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [agrik]}
  packFolder: fffguilded
  affiliations: {fffbaggagetrain: {rank: 1}}
  occupation: Master Blacksmith
  items:
    - {key: ccap, model: commons-note-armorgear-ccap}
    - {key: lttrsr, model: commons-note-armorgear-lttrsr}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - {key: ltcowl, model: commons-note-armorgear-ltcowl}
    - {key: kni, model: commons-note-weapongear-kni, hm3: {system: {assocSkill: "Knife (Dagger)"}}}
    - key: falcn
      model: commons-note-weapongear-falcn
      hm3: {system: {assocSkill: "Falchion (Sword)"}}
    - {key: beltpouchl3, model: commons-note-containergear-beltpouchl3}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 81}}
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
    - {shortcode: condition, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 45, skillBase: {value: 9}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 18, skillBase: {value: 9}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 24, skillBase: {value: 8}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 72, skillBase: {value: 12}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 82, skillBase: {value: 12}}
    - shortcode: agrik
      type: skill
      system: {masteryLevel: 12, skillBase: {value: 12}, ritual: {piety: 16}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: club, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - shortcode: dagger
      type: skill
      name: Knife (Dagger)
      system: {shortcode: knifedagger, masteryLevel: 71, skillBase: {value: 12}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 62, skillBase: {value: 13}}}
    - shortcode: sword
      type: skill
      name: Falchion (Sword)
      system: {shortcode: falchionsword, masteryLevel: 85, skillBase: {value: 13}}
    - {shortcode: alchemy, type: skill, system: {masteryLevel: 50, skillBase: {value: 13}}}
    - shortcode: alchemy
      type: skill
      name: Bog iron (Alchemy)
      system: {shortcode: bogironalchemy, masteryLevel: 72, skillBase: {value: 13}}
    - {shortcode: animalcraft, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 44, skillBase: {value: 12}}}
    - shortcode: drawing
      type: skill
      name: Sketching (Drawing)
      system: {shortcode: sketchingdrawing, masteryLevel: 50, skillBase: {value: 12}}
    - {shortcode: fletching, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 44, skillBase: {value: 11}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 28, skillBase: {value: 14}}}
    - {shortcode: jewelcraft, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: lockcraft, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 63, skillBase: {value: 15}}}
    - shortcode: mathematics
      type: skill
      name: Geometry (Mathematics)
      system: {shortcode: geometrymathematics, masteryLevel: 77, skillBase: {value: 15}}
    - {shortcode: metalcraft, type: skill, system: {masteryLevel: 62, skillBase: {value: 14}}}
    - shortcode: metalcraft
      type: skill
      name: Blacksmith (Metalcraft)
      system: {shortcode: blacksmithmetalcraft, masteryLevel: 85, skillBase: {value: 14}}
    - {shortcode: mining, type: skill, system: {masteryLevel: 55, skillBase: {value: 13}}}
    - shortcode: mining
      type: skill
      name: Mineralogy (Mining)
      system: {shortcode: mineralogymining, masteryLevel: 71, skillBase: {value: 13}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - name: Cloth Shirt
      type: armorgear
      system:
        material: Cloth
        locations: [Forearm, Elbow, Upper Arm, Shoulder, Thorax, Abdomen]
        protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    - name: Hammer
      type: weapongear
      system: {assocSkill: Club, weight: 2, weaponQuality: 10, blunt: 4}
  system:
    species: human
    sunsign: tai
    move: {base: 9}
    abilities:
      strength: {base: 16}
      stamina: {base: 13}
      dexterity: {base: 12}
      agility: {base: 12}
      intelligence: {base: 11}
      aura: {base: 10}
      will: {base: 14}
      eyesight: {base: 11}
      hearing: {base: 6}
      smell: {base: 11}
      voice: {base: 9}
      comeliness: {base: 7}
      morality: {base: 10}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 9}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 69}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 24}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 52}}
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
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 72}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 82}
    - {model: commons-sohl-mysticalability-alch, system: {masteryLevelBase: 50}}
    - model: commons-sohl-mysticalability-alch
      name: Bog iron (Alchemy)
      system: {shortcode: alchbogironalchemy, masteryLevelBase: 72}
    - {model: commons-sohl-skill-anmcft, system: {masteryLevelBase: 36}}
    - model: commons-sohl-skill-draw
      name: Sketching (Drawing)
      system: {shortcode: drawsketchingdrawing, masteryLevelBase: 50}
    - {model: commons-sohl-skill-fltch, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-jewl, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-lock, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 63}}
    - model: commons-sohl-skill-math
      name: Geometry (Mathematics)
      system: {shortcode: mathgeometrymathematics, masteryLevelBase: 77}
    - {model: commons-sohl-skill-mtlc, system: {masteryLevelBase: 62}}
    - model: commons-sohl-skill-mtlc
      name: Blacksmith (Metalcraft)
      system: {shortcode: mtlcblacksmithmetalcraft, masteryLevelBase: 85}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 70}}
    - {name: Agrik, type: affiliation, system: {shortcode: agrik, subType: divine}}
    - name: Agrik
      type: skill
      system:
        subType: mystical
        shortcode: agrik
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 12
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
**Apparent Age**: Middle-aged
**Culture**: Feudal
**Social Class**: Freeman (guilded)
**Height**: 5 ft 5 in
**Frame**: Heavy
**Weight**: 155 lb
**Appearance**: Plain
**Hair Colour**: Brown
**Eye Colour**: Grey
**Voice**: Average
**Obvious Medical Traits**: No medical traits
**Apparent Occupation**: Blacksmith
**Apparent Wealth**: Moderate
**Weapons**: Falchion, hammer, dagger, knife
**Armor**: Leather Apron
**Companions**: Londal of Sauras, Apprentice, Baggage train
**Other obvious features**: Moustache and beard

# Dossier {#dossier}

**Title**: FFF 319-2 Metalsmith
**Birthday**: 07 Savor 680 (Tai)
**Appearance**: Age 40, height 5’ 5”, heavy frame, weight 155 lb, plain appearance, medium complexion, brown hair, grey eyes
**Medical/Psyche**: None
**Size**: 6
**Languages**: Hârnic 12/72
**Scripts**: Lakise 12/82
**Religion**: Ritual: Agrik 12/12; Piety: 16
**Armor**: Wool shirt and cap, leather apron pants, calf boots and cowl, eating knife, hammer, falchion
**Other Equipment**: Belt pouch
**Valuables**: 81d in silver
**Notes**:

## Biography

Master Blacksmith

Tumis is the eldest son of a blacksmith who worked for the Company of the Copper
Hook in Menekod. He and his mother had to flee when Kanday took the castle. His
father, along with his brothers, uncles, cousins, and friends, died hanging from
the gallows erected and utilized by the Checkered Shield following the siege of
Menekod. Like many in the Company of the Copper Hook, Tumis wishes to see the
crest of the Copper Hook flying over Menekod Castle again. Tumis and his mother
followed the Copper Hook into exile at Hyen Keep, where he followed in his
father’s footsteps and became a blacksmith. Tumis will offer no quarter to any
member of the Checkered Shield.

Tumis spent time working for both Gyran of Teltara, Metalsmith, whom he holds in
barely veiled contempt, and Vardrin of Sauras, from whom Tunis learned new
techniques and holds in awe for his weaponcrafting. Rather than attempt to take
over either of these franchises, he answered the call of the Copper Hook
Quartermaster, Sir Rihan Jemel. Sir Jemel established baggage trains to avoid
losing logistical trade know-how on supplying forces in the field. There was a
need for blacksmithing, metalworking, and weapon smithing in the austere
environments of these baggage trains.

Tumis makes and sells locks, rings, and necklaces for Copper Hook or Baggage
train members. They provide the materials for the jewellery from loot acquired
during patrols. Tumis is hard of hearing due to decades of hammering in the
forge. He is also interested in Ebon of Vas-tin, the baggage train laundress.
Tumis drives a specialized cart with spare armour, arrows, equipment, shields,
and weapons. It also has an anvil, bellows, bricks, charcoal, a shaving horse,
tools, and the materials necessary to build a makeshift forge for more effective
repairs of weapons, armour, tools, and horseshoes in the field.

Tumis is a master blacksmith who has recently taken on an apprentice, Londal of
Astirkon, whom he is teaching the profession of blacksmithing, but in an austere
environment, without the usual workshop advantages, and how to make do with what
you have on hand in a field environment. Tumis is very familiar with and
effectively uses bog iron in his smithing. Unbeknownst to Tumis is that he may
be the finest blacksmith on Hârn for working in austere environments, a fact not
lost on Sir Rihan Jemel.

## Adventure Hooks

Looking for a signet ring. The PCs need to recover the ring of a knight who did
not return from Tesien Moor.

Travelling Companion. The PCs need repair work on their weapons and armour, but
they are on the Tesien Moor.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 23" on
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
- Melee 69 is the mean of the HM3 weapon skills Axe 75, Club 75, Dagger 60,
  Knife (Dagger) 71, Shield 65, Spear 60, Sword 62, Falchion (Sword) 85.
- Ritual Agrik 12 as a mystical skill, beside the Agrik affiliation. Piety 16
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 36 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 70, Oratory
  18, Unarmed 65, Foraging 44, Mining 55, Mineralogy (Mining) 71.
- HM3 gear with no SoHL counterpart, left off the sheet: Cloth Shirt, Hammer.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
