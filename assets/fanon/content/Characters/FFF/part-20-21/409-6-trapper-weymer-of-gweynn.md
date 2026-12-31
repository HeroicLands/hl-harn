---
shortcode: weymerofgweynn
name: {full: Weymer of Gweynn}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [woodsman]
  gender: male
  species: humanflk
  age: 40
  born: 679.39
  height: '5'' 2"'
  weight: 143 lbs
  frame: heavy
  appearance:
    eye_color: hazel
    hair_color: brown
    skin_color: fair
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [ilvir]}
  packFolder: fffunguilded
  occupation: Trapper
  items:
    - {key: ctunic, model: commons-note-armorgear-ctunic}
    - {key: cleg, model: commons-note-armorgear-cleg}
    - {key: ccap, model: commons-note-armorgear-ccap, hm3: {system: {isEquipped: false}}}
    - {key: kvamb, model: commons-note-armorgear-kvamb}
    - {key: beltwaist, model: commons-note-miscgear-beltwaist}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - key: lbw100
      model: commons-note-weapongear-lbw100
      hm3: {system: {assocSkill: "Longbow (Bow)"}}
    - key: arwstd
      model: commons-note-projectilegear-arwstd
      data: {quantity: 24}
      hm3: {system: {assocSkill: "Longbow (Bow)"}}
    - key: haxe
      model: commons-note-weapongear-haxe
      hm3: {system: {assocSkill: "Handaxe (Axe)", blunt: 3, edged: 4, piercing: -1}}
    - key: dgr
      model: commons-note-weapongear-dgr
      hm3: {system: {assocSkill: "Dagger (Dagger)", blunt: 0, edged: 1, piercing: 4}}
    - {key: litebdrl, model: commons-note-miscgear-litebdrl}
    - {key: bowstring, model: commons-note-miscgear-bowstring}
    - {key: tndrbx, model: commons-note-miscgear-tndrbx}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 182}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 55, skillBase: {value: 13}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 74, skillBase: {value: 12}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 61, skillBase: {value: 11}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 61, skillBase: {value: 12}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 53, skillBase: {value: 11}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 68, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 42, skillBase: {value: 10}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 21, skillBase: {value: 9}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 33, skillBase: {value: 10}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 32, skillBase: {value: 10}}}
    - shortcode: language
      type: skill
      name: "Language: Jarinese"
      system: {masteryLevel: 60, skillBase: {value: 10}}
    - shortcode: ilvir
      type: skill
      system: {masteryLevel: 8, skillBase: {value: 8}, ritual: {piety: 27}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 66, skillBase: {value: 12}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 46, skillBase: {value: 11}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 68, skillBase: {value: 12}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 52, skillBase: {value: 11}}}
    - shortcode: axe
      type: skill
      name: Handaxe (Axe)
      system: {shortcode: handaxeaxe, masteryLevel: 64, skillBase: {value: 11}}
    - {shortcode: bow, type: skill, system: {masteryLevel: 62, skillBase: {value: 11}}}
    - shortcode: bow
      type: skill
      name: Longbow (Bow)
      system: {shortcode: longbowbow, masteryLevel: 84, skillBase: {value: 11}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 56, skillBase: {value: 12}}}
    - shortcode: dagger
      type: skill
      name: Dagger (Dagger)
      system: {shortcode: daggerdagger, masteryLevel: 72, skillBase: {value: 12}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 45, skillBase: {value: 11}}}
    - {shortcode: fishing, type: skill, system: {masteryLevel: 55, skillBase: {value: 12}}}
    - {shortcode: fletching, type: skill, system: {masteryLevel: 66, skillBase: {value: 12}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 71, skillBase: {value: 13}}}
    - {shortcode: hidework, type: skill, system: {masteryLevel: 68, skillBase: {value: 13}}}
    - {shortcode: hunting, type: skill, system: {masteryLevel: 61, skillBase: {value: 13}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 71, skillBase: {value: 13}}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 77, skillBase: {value: 15}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 53, skillBase: {value: 11}}}
    - shortcode: weaponcraft
      type: skill
      name: Longbow (Weaponcraft)
      system: {shortcode: longbowweaponcraft, masteryLevel: 66, skillBase: {value: 11}}
    - name: Fur tunic
      type: armorgear
      system:
        material: ""
        locations: [Upper Arm, Shoulder, Thorax, Abdomen, Hip, Groin]
        isEquipped: false
    - {shortcode: quiversmsh, type: miscgear}
    - {name: Leather shoulder pouch containing hardtack, type: miscgear, system: {quantity: 1}}
    - {name: Cheese, type: miscgear, system: {quantity: 1}}
    - {name: Deer jerky, type: miscgear, system: {quantity: 1}}
    - {name: Sharpening stone, type: miscgear, system: {quantity: 1}}
    - {name: Fetching supplies, type: miscgear, system: {quantity: 1}}
    - {name: Silver rings, type: miscgear, system: {quantity: 3, notes: Total value 124d}}
    - {name: Lumps of pure gold, type: miscgear, system: {quantity: 1, value: 889}}
  system:
    species: human
    sunsign: aralius
    move: {base: 12}
    abilities:
      strength: {base: 10}
      stamina: {base: 14}
      dexterity: {base: 12}
      agility: {base: 12}
      intelligence: {base: 10}
      aura: {base: 7}
      will: {base: 12}
      eyesight: {base: 12}
      hearing: {base: 13}
      smell: {base: 11}
      voice: {base: 8}
      comeliness: {base: 10}
      morality: {base: 8}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 8}}
    - {model: commons-sohl-skill-archery, system: {masteryLevelBase: 73}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 61}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 61}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 61}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 71}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 53}}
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
      system: {shortcode: langjarinese, masteryLevelBase: 60}
    - {model: commons-sohl-skill-fish, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-fltch, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-hide, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-trak, system: {masteryLevelBase: 77}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 53}}
    - model: commons-sohl-skill-wpnc
      name: Longbow (Weaponcraft)
      system: {shortcode: wpnclongbowweaponcraft, masteryLevelBase: 66}
    - {model: commons-sohl-containergear-quiversmsh}
    - {model: commons-sohl-miscgear-fletchkit}
    - {model: commons-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Ilvir, type: affiliation, system: {shortcode: ilvir, subType: divine}}
    - name: Ilvir
      type: skill
      system:
        subType: mystical
        shortcode: ilvir
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 8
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
**Social Class**: Freeman (unguilded)
**Height**: 5 ft 2 in
**Frame**: Heavy
**Weight**: 143 lb
**Appearance**: Average
**Hair Colour**: Brown
**Eye Colour**: Hazel
**Voice**: Unpleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Trapper
**Apparent Wealth**: Little
**Weapons**: Longbow, handaxe, dagger
**Armor**: Fur tunic and cap
**Companions**: Two sons
**Other obvious features**: Long moustache

# Dossier {#dossier}

**Title**: FFF 409-6 Trapper
**Birthday**: 9 Peonu 679 (Aralius)
**Appearance**: Age 40, height 5’ 2”, heavy frame, weight 143 lb, average appearance, fair complexion, brown hair, hazel eyes
**Medical/Psyche**: Left-handed
**Size**: 6
**Languages**: Jarinese 10/60
**Religion**: Ritual: Ilvir 8/8; Piety: 27
**Armor**: Long-sleeved cloth tunic and leggings, fur tunic and cap, kurbul vambraces, leather belt and calf boots. Longbow, quiver with 24 arrows, handaxe, and dagger
**Other Equipment**: Bedroll, Leather shoulder pouch containing hardtack, cheese, deer jerky, sharpening stone, spare bowstrings, fetching supplies and tinderbox
**Valuables**: 3d in silver in his coin purse; 179d in coin, three silver rings (total value 124d) and several lumps of pure gold (889d) hidden in a leather pouch under the floor of his cottage
**Notes**: He is usually accompanied by his two sons: Brela (19) and Jelayn (18). They are equipped the same equipment and similar skills, but reduced by 10-20%.

## Biography

The Gweynn Clan have lived in Ochrynn for seven generations. Their knowledge of
the region has been handed down from father to son. In the absence of a feudal
lord, they are free to hunt as many deer as they like. Unfortunately, hungry
Ivashu and generations of hunting have thinned the local herds drastically,
making them a rare treat. Weymer and his two sons trap rabbits, muskrat and
squirrel for food and animals like beaver, otter and weasel for their pelts.
They also produce and repair leather goods for the community and visitors.

Weymer is a quiet individual. His hunting habits carry over into his village
life, as he prefers to watch and listen very patiently, rarely speaking. Weymer
is fiercely loyal to his family, clan, abbey and fellow villagers. However, he
has no such feelings towards visiting pilgrims. He views them as interlopers and
only tolerates them for the income they bring him. His wife sews crude but warm
fur hats, mittens, coats and blankets that are popular with visitors staying the
winter.

Last autumn, while hunting far from Ochrynn, Weymer and his sons came upon
pilgrims being attacked by a pack of Skaigeth. His eldest wanted to help them;
Weymer told him to wait. The Skaigeth made short work of the party, ate their
fill, and wandered off. Weymer and his sons then looted the bodies, including a
very valuable gold necklace from the body of a wealthy woman. Knowing that
Skaigeth have no interest in valuables, Weymer made sure to leave a few coins in
each purse to reduce suspicion. He reported the dead to the abbey, claiming to
have come across them “too late to help.” He later melted down the necklace to
resell the gold.

## Adventure Hooks

Gold For Sale. It has been a rough year, and Weymer is short of funds. He
assessed that the PCs have more money than most pilgrims and asks them if they
want to buy some gold “nuggets” he found, for half their market value. Anyone
with Jewelcraft will realize they are melted jewellery. Trying to sell them in a
civilized town will raise serious questions and suspicions of brigandry.

We Know The Area Well. Weymer and his two sons can be persuaded to guide
visitors to Misyn’s more interesting sights, for the right price. Their
trustworthiness is doubtful. In a skirmish they might break and run; that can be
changed by a quickly negotiated increase to their fee.

Charging Bear. The PCs party hears crashing coming towards them. Suddenly, a
black bear bursts out of the woods and charges them. When they slay it, they
realize it already had two arrows in it. Shortly thereafter, Weymer and his sons
arrive, running and out of breath. They claim the animal for its meat and pelt.

## Credits

This character is taken from "Friends, Foes, and Followers, Parts 20-21" on
Lythia.com (Writers: Rob Barnes, Kerry Mould; Artist: Richard Luschek; Layout:
Kerry Mould; Art Sponsor: Tom Rodriguez), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 61 is the mean of the HM3 weapon skills Axe 52, Handaxe (Axe) 64, Dagger
  56, Dagger (Dagger) 72.
- Archery 73 is the mean of the HM3 bow skills Bow 62, Longbow (Bow) 84.
- Ritual Ilvir 8 as a mystical skill, beside the Ilvir affiliation. Piety 27 has
  no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 33 as
  Discourse; Bow 62 as Archery; Longbow (Bow) 84 as Archery; Hidework 68 as
  Hideworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 74, Oratory
  21, Unarmed 46, Foraging 71, Hunting 61.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Fur tunic, Longbow,
  Arrow (Longbow), Leather shoulder pouch containing hardtack, Cheese, Deer
  jerky, Sharpening stone, Fetching supplies, Silver rings, Lumps of pure gold.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
