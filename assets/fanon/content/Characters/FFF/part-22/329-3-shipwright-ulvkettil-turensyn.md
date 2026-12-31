---
shortcode: ulvkettilturensyn
name: {full: Ulvkettil Turensyn}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [artisan]
  gender: male
  species: humanflk
  age: 45
  born: 674.319
  height: '5'' 0"'
  weight: 136 lbs
  frame: medium
  appearance:
    eye_color: blue
    hair_color: blonde
    skin_color: fair
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [sarajin]}
  packFolder: fffguilded
  affiliations: {fffwulfricsraiders: {rank: 1}}
  occupation: Shipwright
  items:
    - {key: sbyrn, model: commons-note-armorgear-sbyrn}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - key: haxe
      model: commons-note-weapongear-haxe
      hm3: {system: {piercing: -1, assocSkill: "Handaxe (Axe)"}}
    - key: shrtswd
      model: commons-note-weapongear-shrtswd
      hm3: {system: {assocSkill: "Shortsword (Sword)"}}
    - {key: dgr, model: commons-note-weapongear-dgr}
    - {key: kni, model: commons-note-weapongear-kni}
    - key: rndsh
      model: commons-note-weapongear-rndsh
      hm3: {system: {piercing: -1, assocSkill: "Roundshield (Shield)"}}
    - {key: sbw, model: commons-note-weapongear-sbw, hm3: {system: {assocSkill: "Shortbow (Bow)"}}}
    - {key: beltpouchl3, model: commons-note-containergear-beltpouchl3}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 3}}
    - {key: pursebuckram, model: commons-note-containergear-pursebuckram, name: "Coin purse"}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 71, skillBase: {value: 14}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 56, skillBase: {value: 11}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 56, skillBase: {value: 13}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 34, skillBase: {value: 11}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 77, skillBase: {value: 15}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 60, skillBase: {value: 14}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 37, skillBase: {value: 9}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 55, skillBase: {value: 13}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 74, skillBase: {value: 12}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 40, skillBase: {value: 13}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36, skillBase: {value: 11}}}
    - shortcode: language
      type: skill
      name: "Language: Ivinian"
      system: {masteryLevel: 73, skillBase: {value: 13}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {shortcode: languageharnic, masteryLevel: 67, skillBase: {value: 13}}
    - shortcode: script
      type: skill
      name: "Script: Runic"
      system: {masteryLevel: 84, skillBase: {value: 14}}
    - shortcode: sarajin
      type: skill
      system: {masteryLevel: 17, skillBase: {value: 13}, ritual: {piety: 24}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 66, skillBase: {value: 13}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 67, skillBase: {value: 16}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 61, skillBase: {value: 12}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 52, skillBase: {value: 15}}}
    - shortcode: axe
      type: skill
      name: Handaxe (Axe)
      system: {shortcode: handaxeaxe, masteryLevel: 64, skillBase: {value: 15}}
    - {shortcode: bow, type: skill, system: {masteryLevel: 44, skillBase: {value: 14}}}
    - shortcode: bow
      type: skill
      name: Shortbow (Bow)
      system: {shortcode: shortbowbow, masteryLevel: 48, skillBase: {value: 14}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 48, skillBase: {value: 15}}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 53, skillBase: {value: 16}}}
    - shortcode: shield
      type: skill
      name: Roundshield (Shield)
      system: {shortcode: roundshieldshield, masteryLevel: 66, skillBase: {value: 16}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 48, skillBase: {value: 15}}}
    - shortcode: sword
      type: skill
      name: Shortsword (Sword)
      system: {shortcode: shortswordsword, masteryLevel: 56, skillBase: {value: 15}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 44, skillBase: {value: 10}}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 69, skillBase: {value: 13}}}
    - {shortcode: fletching, type: skill, system: {masteryLevel: 92, skillBase: {value: 15}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 53, skillBase: {value: 13}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 54, skillBase: {value: 13}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 32, skillBase: {value: 14}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 30, skillBase: {value: 14}}}
    - {shortcode: metalcraft, type: skill, system: {masteryLevel: 29, skillBase: {value: 14}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 49, skillBase: {value: 16}}}
    - {shortcode: seamanship, type: skill, system: {masteryLevel: 63, skillBase: {value: 15}}}
    - {shortcode: shipwright, type: skill, system: {masteryLevel: 65, skillBase: {value: 16}}}
    - shortcode: shipwright
      type: skill
      name: Talbar (Shipwright)
      system: {shortcode: talbarshipwright, masteryLevel: 90, skillBase: {value: 16}}
    - shortcode: shipwright
      type: skill
      name: Sails (Shipwright)
      system: {shortcode: sailsshipwright, masteryLevel: 90, skillBase: {value: 16}}
    - shortcode: shipwright
      type: skill
      name: Ropes (Shipwright)
      system: {shortcode: ropesshipwright, masteryLevel: 90, skillBase: {value: 16}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 62, skillBase: {value: 15}}}
    - {shortcode: timbercraft, type: skill, system: {masteryLevel: 44, skillBase: {value: 14}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 30, skillBase: {value: 14}}}
    - {shortcode: woodcraft, type: skill, system: {masteryLevel: 72, skillBase: {value: 15}}}
    - shortcode: woodcraft
      type: skill
      name: Carving (Woodcraft)
      system: {shortcode: carvingwoodcraft, masteryLevel: 104, skillBase: {value: 15}}
    - name: Average long-sleeved undertunic
      type: armorgear
      system:
        material: ""
        locations: [Upper Arm, Shoulder, Thorax, Abdomen, Hip, Groin]
        isEquipped: false
    - {name: Good quality, type: miscgear, system: {quantity: 1}}
    - name: Embroidered tunic
      type: armorgear
      system:
        material: ""
        locations: [Upper Arm, Shoulder, Thorax, Abdomen, Hip, Groin]
        isEquipped: false
    - name: Leggings
      type: armorgear
      system: {material: "", locations: [Hip, Groin, Thigh, Knee, Calf, Foot], isEquipped: false}
    - {shortcode: quiversmsh, type: miscgear}
    - {shortcode: ArwSbw, type: missilegear, system: {quantity: 24}}
  system:
    species: human
    sunsign: masara
    move: {base: 12}
    abilities:
      strength: {base: 14}
      stamina: {base: 7}
      dexterity: {base: 16}
      agility: {base: 12}
      intelligence: {base: 15}
      aura: {base: 12}
      will: {base: 13}
      eyesight: {base: 12}
      hearing: {base: 9}
      smell: {base: 7}
      voice: {base: 10}
      comeliness: {base: 11}
      morality: {base: 9}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 10}}
    - {model: commons-sohl-skill-archery, system: {masteryLevelBase: 46}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 37}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 71}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 69}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 53}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 58}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 61}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 49}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 34}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 62}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {masteryLevelBase: 77}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 60}}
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
      name: "Language: Ivinian"
      system: {shortcode: langivinian, masteryLevelBase: 73}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 67}
    - model: commons-sohl-skill-script
      name: "Script: Runic"
      system: {shortcode: scriptrunic, masteryLevelBase: 84}
    - {model: commons-sohl-skill-fltch, system: {masteryLevelBase: 92}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-mtlc, system: {masteryLevelBase: 29}}
    - {model: commons-sohl-skill-smsh, system: {masteryLevelBase: 63}}
    - {model: commons-sohl-skill-shpw, system: {masteryLevelBase: 65}}
    - model: commons-sohl-skill-shpw
      name: Talbar (Shipwright)
      system: {shortcode: shpwtalbarshipwright, masteryLevelBase: 90}
    - model: commons-sohl-skill-shpw
      name: Sails (Shipwright)
      system: {shortcode: shpwsailsshipwright, masteryLevelBase: 90}
    - model: commons-sohl-skill-shpw
      name: Ropes (Shipwright)
      system: {shortcode: shpwropesshipwright, masteryLevelBase: 90}
    - {model: commons-sohl-skill-timb, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-wood, system: {masteryLevelBase: 72}}
    - model: commons-sohl-skill-wood
      name: Carving (Woodcraft)
      system: {shortcode: woodcarvingwoodcraft, masteryLevelBase: 104}
    - {model: commons-sohl-containergear-quiversmsh}
    - {model: commons-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Sarajin, type: affiliation, system: {shortcode: sarajin, subType: divine}}
    - name: Sarajin
      type: skill
      system:
        subType: mystical
        shortcode: sarajin
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 17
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
**Culture**: Viking
**Social Class**: Freeman (guilded)
**Height**: 5 ft 0 in
**Frame**: Heavy
**Weight**: 136 lb
**Appearance**: Average
**Hair Colour**: Blond
**Eye Colour**: Blue
**Voice**: Average
**Obvious Medical Traits**: None
**Apparent Occupation**: Chippy
**Apparent Wealth**: Little
**Weapons**: Handaxe, dagger, shortsword, roundshield
**Armor**: Scale byrnie
**Companions**: Wulfric's Raiders
**Other obvious features**: Beard & moustache

# Dossier {#dossier}

**Title**: FFF 329-3 Shipwright
**Birthday**: 19 Navek 674 (Masara)
**Appearance**: Age 45, height 5’ 0”, medium frame, weight 136 lb, size 6, average appearance, fair complexion, blond hair, blue eyes
**Medical/Psyche**: Hirsutism
**Size**: 6
**Languages**: Ivinian13/73, Hârnic 13/67
**Scripts**: Runic 14/84
**Religion**: Ritual: Sarajin13/17; Piety: 24
**Armor**: Average long-sleeved undertunic, good quality, embroidered tunic and leggings, scale byrnie, leather calf boots, handaxe, shortsword, dagger, and whittling knife. Roundshield, shortbow, quiver w/24 arrows on the ship
**Other Equipment**: Belt pouch
**Valuables**: 3d in silver in a money pouch
**Notes**:

## Biography

Shipwright

Ulvlettil (called Ulvi by his friends) is from Heling in Rogna. The second son,
he knew his brother Njal was going to inherit, so he decided to strike out on
his own and see the world. He arrived in Golotha when he was 27. Out of money,
he applied for work with Hoder of Gathin. Perpetually overworked, Hoder took him
on in a heartbeat. Ulvi worked there for many years, specializing in talbars.

Ulvi got to know the small community of Ivinians that lived in Golotha. He
rented a small cottage in the village of Trevorman near to Thorfinn's Marines.
The Ivinians frequently gathered in the Smoking Meken Inn. He became especially
close friends with Wulfric.

Naturally outgoing and gregarious, Ulvi got to know many people in Golotha.
Through those connections, he started to hear rumours about Thorfinn of
Zarainsen and his brothers. He warned Wulfric and some of his other Ivinian
friends about who they were mixed up with. It pains him to talk badly about
people, but he has a knack for seeing through people's facades.

The news about Thorfinn and his brothers started some of the Ivinians thinking
about leaving. Wulfric had some money from his share of his cousin's trading
business and some from working for Thorfinn. He had ideas of starting his own
mercenary company and doing jobs upriver, but he needed his own boat. Ulvi
brokered the deal with Hoder to build a 29-foot long talbar, suitable for
navigating the Thard. Conscious that Thorfinn might not take it so well, they
disguised who the boat was for.

When the boat, named Lightning, was finished, Wulfric announced to Thorfinn that
he was leaving. Several other Ivinians announced they were going with him. At
the same time, Ulvi announced to Hoder that he was leaving to join Wulfric's new
company, Wulfric's Raiders. He would be the "chippy" on Lightning. Hoder was
furious. It was quite messy.

## Adventure Hooks

Amazing Carving. The PCs see a number of Thard River boats with amazing
figureheads on their prows and riverfront inns with carved figures advertising
their businesses. After asking around, they are directed to an Ilviran
shipwright. He is an exceptional artist and is willing to do work for them. His
rates are reasonable.

Streetwise Shipwright. Ulvi gets along with just about everyone. He is often
sent to buy supplies and negotiate with harbour masters. He is a smooth talker.

Between Jobs. If Wulfric's Raiders has collapsed, Ulvi could be looking for a
job. If there are no shipwright positions available, he is a decent woodcrafter
or a very average soldier. He is an exceptional fletcher.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 22" on
Lythia.com (Writer: Kerry Mould; Artist: Richard Luschek; Layout: Kerry Mould;
Art Sponsor: Anders Bersten), and is "fanon", a derivative work of copyrighted
material by Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgement: This illustration appears courtesy of Anders Bersten.
It is based on Jonas Pehrson, who bears no similarity, except in appearance, to
this NPC.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 58 is the mean of the HM3 weapon skills Axe 52, Handaxe (Axe) 64, Dagger
  48, Shield 53, Roundshield (Shield) 66, Spear 75, Sword 48, Shortsword (Sword) 56.
- Archery 46 is the mean of the HM3 bow skills Bow 44, Shortbow (Bow) 48.
- Ritual Sarajin 17 as a mystical skill, beside the Sarajin affiliation. Piety
  24 has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 40 as
  Discourse; Bow 44 as Archery; Shortbow (Bow) 48 as Archery; Woodcraft 72 as
  Woodworking; Carving (Woodcraft) 104 as Woodworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 56, Oratory
  74, Unarmed 67, Foraging 54.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Average long-sleeved
  undertunic, Good quality, Embroidered tunic, Leggings, Shortbow, Arrow
  (Shortbow).
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
