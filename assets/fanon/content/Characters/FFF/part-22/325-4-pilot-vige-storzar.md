---
shortcode: vigestorzar
name: {full: Vige Storzar}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [mariner]
  gender: male
  species: humanflk
  age: 33
  born: 686.4
  height: '5'' 8"'
  weight: 153 lbs
  frame: medium
  appearance:
    eye_color: green
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [sarajin]}
  packFolder: fffguilded
  affiliations: {fffwulfricsraiders: {rank: 1}}
  occupation: Pilot
  items:
    - {key: ctunic, model: commons-note-armorgear-ctunic}
    - {key: cleg, model: commons-note-armorgear-cleg}
    - {key: rbyr, model: commons-note-armorgear-rbyr}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - key: haxe
      model: commons-note-weapongear-haxe
      hm3: {system: {piercing: -1, assocSkill: "Handaxe (Axe)"}}
    - {key: dgr, model: commons-note-weapongear-dgr}
    - key: rndsh
      model: commons-note-weapongear-rndsh
      hm3: {system: {blunt: -1, edged: 2, piercing: -1, assocSkill: "Roundshield (Shield)"}}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 14}}
    - {key: pursebuckram, model: commons-note-containergear-pursebuckram, name: "Coin purse"}
    - {key: sbw, model: commons-note-weapongear-sbw, hm3: {system: {assocSkill: "Shortbow (Bow)"}}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 65, skillBase: {value: 16}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 62, skillBase: {value: 12}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 52, skillBase: {value: 12}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 58, skillBase: {value: 11}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 46, skillBase: {value: 15}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 61, skillBase: {value: 15}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 51, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 37, skillBase: {value: 11}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 27, skillBase: {value: 13}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 37, skillBase: {value: 12}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36, skillBase: {value: 11}}}
    - shortcode: language
      type: skill
      name: "Language: Ivinian"
      system: {masteryLevel: 72, skillBase: {value: 12}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {shortcode: languageharnic, masteryLevel: 64, skillBase: {value: 12}}
    - shortcode: script
      type: skill
      name: "Script: Runic"
      system: {masteryLevel: 85, skillBase: {value: 15}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevel: 60, skillBase: {value: 15}}
    - shortcode: sarajin
      type: skill
      system: {masteryLevel: 15, skillBase: {value: 14}, ritual: {piety: 17}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 57, skillBase: {value: 11}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 68, skillBase: {value: 16}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 64, skillBase: {value: 12}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 63, skillBase: {value: 14}}}
    - shortcode: axe
      type: skill
      name: Handaxe (Axe)
      system: {shortcode: handaxeaxe, masteryLevel: 86, skillBase: {value: 14}}
    - {shortcode: bow, type: skill, system: {masteryLevel: 65, skillBase: {value: 15}}}
    - shortcode: bow
      type: skill
      name: Shortbow (Bow)
      system: {shortcode: shortbowbow, masteryLevel: 90, skillBase: {value: 15}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 68, skillBase: {value: 16}}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 63, skillBase: {value: 17}}}
    - shortcode: shield
      type: skill
      name: Roundshield (Shield)
      system: {shortcode: roundshieldshield, masteryLevel: 86, skillBase: {value: 17}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 51, skillBase: {value: 16}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 68, skillBase: {value: 16}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 30, skillBase: {value: 14}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 39, skillBase: {value: 12}}}
    - {shortcode: piloting, type: skill, system: {masteryLevel: 91, skillBase: {value: 18}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 33, skillBase: {value: 15}}}
    - {shortcode: seamanship, type: skill, system: {masteryLevel: 71, skillBase: {value: 17}}}
    - {shortcode: shipwright, type: skill, system: {masteryLevel: 35, skillBase: {value: 17}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 32, skillBase: {value: 14}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 71, skillBase: {value: 14}}}
    - {name: Oiled wool cape, type: miscgear, system: {quantity: 1}}
    - {name: Wrist guard, type: miscgear, system: {quantity: 1}}
    - {shortcode: quiversmsh, type: miscgear}
    - {shortcode: ArwSbw, type: missilegear, system: {quantity: 24}}
    - {name: Personal rutter, type: miscgear, system: {quantity: 1}}
  system:
    species: human
    sunsign: ulandus/lado
    move: {base: 12}
    abilities:
      strength: {base: 13}
      stamina: {base: 8}
      dexterity: {base: 17}
      agility: {base: 12}
      intelligence: {base: 13}
      aura: {base: 8}
      will: {base: 11}
      eyesight: {base: 15}
      hearing: {base: 10}
      smell: {base: 11}
      voice: {base: 12}
      comeliness: {base: 13}
      morality: {base: 7}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 12}}
    - {model: commons-sohl-skill-archery, system: {masteryLevelBase: 78}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 51}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 37}}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 51}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 57}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 37}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 73}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 64}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 58}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {masteryLevelBase: 46}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 61}}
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
      system: {shortcode: langivinian, masteryLevelBase: 72}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 64}
    - model: commons-sohl-skill-script
      name: "Script: Runic"
      system: {shortcode: scriptrunic, masteryLevelBase: 85}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 60}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-pilt, system: {masteryLevelBase: 91}}
    - {model: commons-sohl-skill-smsh, system: {masteryLevelBase: 71}}
    - {model: commons-sohl-skill-shpw, system: {masteryLevelBase: 35}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-containergear-quiversmsh}
    - {model: commons-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Sarajin, type: affiliation, system: {shortcode: sarajin, subType: divine}}
    - name: Sarajin
      type: skill
      system:
        subType: mystical
        shortcode: sarajin
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 15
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
**Height**: 5 ft 8 in
**Frame**: Medium
**Weight**: 153 lb
**Appearance**: Attractive
**Hair Colour**: Brown
**Eye Colour**: Brown
**Voice**: Average
**Obvious Medical Traits**: None
**Apparent Occupation**: Pilot
**Apparent Wealth**: Little
**Weapons**: Handaxe, dagger and shortbow
**Armor**: Leather wrist guard
**Companions**: Wulfric's Raiders
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 325-4 Pilot
**Birthday**: 4 Nuzyael 686 (Ulandus/Lado)
**Appearance**: Age 33, height 5’ 8”, medium frame, weight 153 lb, attractive appearance, medium complexion, brown hair, green eyes
**Medical/Psyche**: None
**Size**: 6
**Languages**: Ivinian 12/72, Hârnic 12/64
**Scripts**: Runic 15/85, Lakise 15/60
**Religion**: Ritual: Sarajin 14/15; Piety: 17
**Armor**: Cloth tunic and leggings, ring byrnie (under his tunic), oiled wool cape, leather shoes and wrist guard; handaxe, dagger and. shortbow, quiver w/24 arrows. Roundshield on the ship
**Other Equipment**: Personal rutter
**Valuables**: 14d in a money pouch
**Notes**:

## Biography

Ivinian Pilot

Vige is from Froyaheim in Menglana. He left home in 702 TR, making his way to
Golotha where he met Wulfric. He was recruited as pilot of Njehu's Teeth, the
warboat of Thorfinn's Marines. Vige quickly realised that Captain Thorfinn was a
pig. Disgust changed to fear when he learned Thorfinn's brother was a senior
priest in the Morgathian church. He encouraged Wulfric to leave and form his own
mercenary company. Vige pilots Wulfric's ship, Lightning. Thorfinn wants Vige
back, voluntarily or not.

Vige prefers ranged combat over hand-to-hand. He hangs back, carefully
identifying and targeting the leaders of opposing forces with his shortbow, all
while still manning the tiller. Vige wears a ring byrnie under his tunic. This
ruse and his melee skills have surprised more than one opponent who thought he
was a helpless bowman. He likes it when people underestimate him.

Vige played a pivotal role in saving the survivors of the raid on Ormaune Manor.
He, Ulkettil [FFF 329-3] and Svend [FFF 124-3] had stayed with the ship. When
they heard the fighting, they pushed off and swung parallel to the shore. When
the survivors arrive, they hauled them aboard, cast off and caught the current.
Piloting by moonlight, memory and sheer instinct, Vige slipped into the night.
For a week, they played hide-and-seek with Njehu's Teeth. His extensive
knowledge of the marshes, sloughs, and streams of the Thard River was
invaluable.

Vige is Wulfric's paymaster and scribe. He can read and write Runic and Lakise,
and is decent at math. He prepares contracts. Wulfric trusts him to hold the
company's coin. He is painfully aware of their precarious lack of funds. This
has led to a number of run-ins with Rollo. He is loose and free with money when
he is hunting a deal. Even though his deals bring in coin, he is far too liberal
with spent the profits on women and wine. Vige sees Rollo as a libertine and
unworthy heir to Wulfric.

## Adventure Hooks

Clan Loyalty. Vige is the cousin of Valhakar Erling Storzar, Lord of Froyaheim.
A merchant has recently brought news that Froyaheim is threatened by an army
from Ibanvaal. He is looking for a ship heading back to Menglana, or at least as
far as Orbaal.

Looking For Work. If Wulfric's Raiders falls apart, Vige will be looking for new
employment. He is both a skilled pilot and fighter. He drives a hard bargain,
but given his skills he would be a valuable retainer.

River Guide. The PCs need a guide on the Thard River; Vige comes highly
recommended. He knows his stuff. As you pass Golotha, a warboat comes out of
inlet. It seems intent on catching your ship. Vige seems worried but stays calm.
He asks you to hide him.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 22" on
Lythia.com (Writer: Kerry Mould; Artist: Richard Luschek; Layout: Kerry Mould;
Art Sponsor: Anders Bersten), and is "fanon", a derivative work of copyrighted
material by Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgement: To Anders Bersten, thank you for commissioning these
illustrations many years ago and for generously sharing them to be developed
into new FFF characters for all Hârn fans to use.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 73 is the mean of the HM3 weapon skills Axe 63, Handaxe (Axe) 86, Dagger
  68, Shield 63, Roundshield (Shield) 86.
- Archery 78 is the mean of the HM3 bow skills Bow 65, Shortbow (Bow) 90.
- Ritual Sarajin 15 as a mystical skill, beside the Sarajin affiliation. Piety
  17 has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 37 as
  Discourse; Bow 65 as Archery; Shortbow (Bow) 90 as Archery.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 62, Oratory
  27, Unarmed 68, Foraging 68, Weatherlore 71.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Oiled wool cape, Wrist
  guard, Arrow (Shortbow), Personal rutter, Shortbow.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
