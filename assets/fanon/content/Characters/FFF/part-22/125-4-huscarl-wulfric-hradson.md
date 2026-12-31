---
shortcode: wulfrichradson
name: {full: Wulfric Hradson}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [warrior]
  gender: male
  species: humanflk
  age: 42
  height: '6'' 0"'
  weight: 187 lbs
  frame: heavy
  appearance:
    eye_color: brown
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [sarajin]}
  packFolder: fffmilitary
  affiliations: {fffwulfricsraiders: {rank: 1}}
  occupation: Huscarl (MF)
  items:
    - {key: pl34hlm, model: commons-note-armorgear-pl34hlm}
    - {key: plbreast, model: commons-note-armorgear-plbreast}
    - {key: qtnc, model: commons-note-armorgear-qtnc}
    - {key: baxe, model: commons-note-weapongear-baxe, hm3: {system: {piercing: -1}}}
    - key: brdswd
      model: commons-note-weapongear-brdswd
      hm3: {system: {assocSkill: "Broadsword"}}
    - {key: dgr, model: commons-note-weapongear-dgr}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 30}}
    - {key: pursebuckram, model: commons-note-containergear-pursebuckram, name: "Coin purse"}
    - key: rndsh
      model: commons-note-weapongear-rndsh
      hm3: {system: {piercing: -1, assocSkill: "Round Shield"}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 96, skillBase: {value: 12}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 72, skillBase: {value: 12}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 72, skillBase: {value: 12}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 72, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 88, skillBase: {value: 11}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 26, skillBase: {value: 13}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 112, skillBase: {value: 14}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - shortcode: language
      type: skill
      name: "Language: Ivinian"
      system: {masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {shortcode: languageharnic, masteryLevel: 31, skillBase: {value: 13}}
    - shortcode: script
      type: skill
      name: "Script: Runic"
      system: {masteryLevel: 81, skillBase: {value: 10}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevel: 81, skillBase: {value: 10}}
    - shortcode: sarajin
      type: skill
      system: {masteryLevel: 42, skillBase: {value: 14}, ritual: {piety: 15}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 66, skillBase: {value: 11}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 88, skillBase: {value: 11}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 108, skillBase: {value: 12}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 40, skillBase: {value: 8}}}
    - name: Round Shield
      type: skill
      system: {type: Combat, masteryLevel: 50, skillBase: {value: 10}}
    - {name: Shorkana, type: skill, system: {masteryLevel: 108, skillBase: {value: 12}}}
    - name: Broadsword
      type: skill
      system: {type: Combat, masteryLevel: 60, skillBase: {value: 10}}
    - {shortcode: fishing, type: skill, system: {masteryLevel: 36, skillBase: {value: 9}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 30, skillBase: {value: 10}}}
    - {shortcode: law, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 10, skillBase: {value: 10}}}
    - {shortcode: piloting, type: skill, system: {masteryLevel: 20, skillBase: {value: 10}}}
    - {shortcode: seamanship, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 22, skillBase: {value: 11}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {name: Back, type: miscgear, system: {quantity: 1}}
    - name: Lucky charm
      type: miscgear
      system: {quantity: 1, notes: Bracelet of human knucklebones}
    - {name: Usurer’s note in his left boot, type: miscgear, system: {quantity: 1, value: 480}}
    - {shortcode: ShrkThr, type: missilegear}
  system:
    species: human
    sunsign: tarael
    move: {base: 14}
    abilities:
      strength: {base: 15}
      stamina: {base: 10}
      dexterity: {base: 7}
      agility: {base: 11}
      intelligence: {base: 12}
      aura: {base: 11}
      will: {base: 8}
      eyesight: {base: 10}
      hearing: {base: 9}
      smell: {base: 10}
      voice: {base: 15}
      comeliness: {base: 10}
      morality: {base: 10}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 15}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 72}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 112}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 88}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 74}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 10}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 72}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 72}}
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
      system: {shortcode: langivinian, masteryLevelBase: 83}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 31}
    - model: commons-sohl-skill-script
      name: "Script: Runic"
      system: {shortcode: scriptrunic, masteryLevelBase: 81}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 81}
    - {model: commons-sohl-skill-fish, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-pilt, system: {masteryLevelBase: 20}}
    - {model: commons-sohl-skill-smsh, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 22}}
    - {model: commons-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Sarajin, type: affiliation, system: {shortcode: sarajin, subType: divine}}
    - name: Sarajin
      type: skill
      system:
        subType: mystical
        shortcode: sarajin
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 42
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
**Social Class**: Freeman (unguilded)
**Height**: 6 ft 0 in
**Frame**: Heavy
**Weight**: 187 lb
**Appearance**: Average
**Hair Colour**: Brown
**Eye Colour**: Brown
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Viking Warrior
**Apparent Wealth**: Some
**Weapons**: Battle axe, broadsword
**Armor**: Plate breastplate
**Companions**: Wulfric's Raiders
**Other obvious features**: Facial scars

# Dossier {#dossier}

**Title**: FFF 125-4 Huscarl
**Birthday**: 11 Halane (Tarael)
**Appearance**: Age 42, height 6’0”, frame heavy, weight 187 lb, average appearance, medium complexion, brown hair, brown eyes
**Medical/Psyche**: Worried about his curse
**Size**: 7
**Languages**: Ivinian 13/83, Hârnic 13/31
**Scripts**: Runic 10/81, Lakise 10/81
**Religion**: Ritual: Sarajin 14/42; Piety: 15
**Armor**: Plate ¾ helm, back and breastplate, quilt tunic, battle axe, broadsword, and dagger
**Other Equipment**: Lucky charm (bracelet of human knucklebones)
**Valuables**: 30d in silver in a money pouch, usurer’s note (worth £2) in his left boot.
**Notes**: The curse is not real. Wulfric is suffering from survivor's guilt and a crisis of confidence. He believes he should have spotted the trap and blames himself for the death of his men. This has started a self-reinforcing loop where he believes things will go wrong, so they do. Being blessed by a priest and earning a victory (no matter how small) will help break the cycle. Games Inc. Hârn Writers Guild

## Biography

Huscarl – Medium Foot

Wulfric is a lesser son of a large Seldenbaaler clan. He followed family
tradition and went to sea at a young age. He traveled to Rogna, Orbaal, and
finally Rethem. He prospered as a trader, a raider, and a mercenary, first with
the lords of Orbaal and later with quarrelsome Rethemi merchants and nobles.

His travels brought him to Golotha in 710TR and he joined Thorfinn of Zarainsen
and his company of marines. Wulfric became the second in command of the marines
as they prospered. His luck changed in 717 when he and Thorfinn had a drunken
argument. Neither man would back down and Wulfric left, taking his ship and crew
with him. Thorfinn swore revenge.

Leading his own company, Wulfric prospered from rich contracts with the Miner’s
Guild and from raiding petty lords along the Thard River. One such raid pit them
against the Cohorts of Gashang but Wulfric’s men were victorious, and the loot
made them rich. Part of his share was a rich breastplate, taken from the corpse
of a slain knight. Wulfric’s reputation soared.

Thorfinn had not forgiven Wulfric. Luring the Lightning to Ormaune, Thorfinn
arranged an ambush. His marines and a few knights of the Cohorts of Gashang
struck, mauling Wulfric’s company. The crew barely made it back to the
Lightning, but Wulfric carried a secret wound.

Since he was a boy, Wulfric has been very superstitious. He believes that one of
the ambushers, likely the richly dressed man he saw in the window of the manor,
cursed him, causing his luck to abandon him. Day by day, the curse seems more
obvious as once easy jobs become hampered by mishaps. He desperately seeks a way
to lift the curse, but he fears the search might be fruitless.

He looks to secure the future of his men and ship by putting his son Rollo in
the position to take over the band.

## Adventure Hooks

Bless me, please. Wulfric wants to find a cleric who can bless him and remove
the curse. He rules out any Agrikans, but finding a Sarajinian means going back
to Orbaal and dealing with anyone else would be treading on new ground.

The Face. During the chaos at Ormaune, Wulfric noticed someone in a manor house
window. The observer was richly dressed and had a large, ornate necklace that
reflected the light of the burning buildings. Wulfric’s instincts tell him that
this person knows something about his curse and finding him would lead to a
cure.

One last job. While Wulfric worries about himself, he knows that the crew need
to stay busy, especially after such a setback. An old contact tips him off about
a pirate camp on an island in the Boka Bay. It could be the job that keeps the
crew together - if his luck holds.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 22" on
Lythia.com (Writer: Joe Adams; Artist: Richard Luschek; Layout: Kerry Mould; Art
Sponsor: Anders Bersten), and is "fanon", a derivative work of copyrighted
material by Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgement: This illustration appears courtesy of Anders Bersten.
It is based on Erik Norén, who bears no similarity, except in appearance, to
this NPC.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 74 is the mean of the HM3 weapon skills Axe 108, Dagger 40.
- Ritual Sarajin 42 as a mystical skill, beside the Sarajin affiliation. Piety
  15 has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 112 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 96, Oratory
  26, Unarmed 88, Round Shield 50, Shorkana 108, Broadsword 60, Foraging 30,
  Weatherlore 60.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Back, Lucky charm,
  Usurer’s note in his left boot, Shorkana (thrown).
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
