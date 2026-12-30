---
shortcode: brigynequeldstar
name: {full: Brigynë Queldstar}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [warrior]
  gender: female
  species: humanflk
  age: 20
  born: 700.69
  height: '5'' 4"'
  weight: 123 lbs
  frame: light
  appearance:
    eye_color: hazel
    hair_color: black
    skin_color: dark
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [agrik]}
  packFolder: fffmilitary
  affiliations: {fffroughnecks: {rank: 1}}
  occupation: Skirmisher
  items:
    - {key: ctunic, model: commons-note-armorgear-ctunic}
    - {key: cleg, model: commons-note-armorgear-cleg}
    - {key: plhhelm, model: commons-note-armorgear-plhhelm}
    - {key: beltwaist, model: commons-note-miscgear-beltwaist}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - {key: rhgntl, model: commons-note-armorgear-rhgntl}
    - {key: dgr, model: commons-note-weapongear-dgr}
    - key: wdmce
      model: commons-note-weapongear-wdmce
      hm3: {system: {assocSkill: "Mace (Club)"}}
    - key: falcn
      model: commons-note-weapongear-falcn
      hm3: {system: {assocSkill: "Falchion (Sword)"}}
    - key: rndsh
      model: commons-note-weapongear-rndsh
      hm3: {system: {piercing: -1, assocSkill: "Round (Shield)"}}
    - {key: spr, model: commons-note-weapongear-spr}
    - {key: beltpouchl3, model: commons-note-containergear-beltpouchl3}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 21}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 36, skillBase: {value: 9}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 44, skillBase: {value: 11}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 26, skillBase: {value: 13}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 74, skillBase: {value: 14}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: agrik
      type: skill
      system: {masteryLevel: 13, skillBase: {value: 13}, ritual: {piety: 20}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 78, skillBase: {value: 13}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 66, skillBase: {value: 11}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 36, skillBase: {value: 6}}}
    - {shortcode: club, type: skill, system: {masteryLevel: 58, skillBase: {value: 14}}}
    - shortcode: club
      type: skill
      name: Mace (Club)
      system: {shortcode: maceclub, masteryLevel: 77, skillBase: {value: 14}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 61, skillBase: {value: 15}}}
    - shortcode: shield
      type: skill
      name: Round (Shield)
      system: {shortcode: roundshield, masteryLevel: 78, skillBase: {value: 15}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - shortcode: sword
      type: skill
      name: Falchion (Sword)
      system: {shortcode: falchionsword, masteryLevel: 80, skillBase: {value: 14}}
    - {name: Cooking, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 24, skillBase: {value: 12}}}
    - {shortcode: fishing, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: fletching, type: skill, system: {masteryLevel: 26, skillBase: {value: 13}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: hidework, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 36, skillBase: {value: 18}}}
    - name: Cloth Cowl
      type: armorgear
      system:
        material: Cloth
        locations: [Skull, Neck]
        protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    - name: Surcoat
      type: armorgear
      system:
        material: ""
        locations: [Shoulder, Thorax, Abdomen, Hip, Groin, Thigh]
        isEquipped: false
    - name: Bracers
      type: armorgear
      system: {material: "", locations: [Forearm], isEquipped: false}
  system:
    species: human
    sunsign: feniri
    move: {base: 10}
    abilities:
      strength: {base: 13}
      stamina: {base: 13}
      dexterity: {base: 15}
      agility: {base: 6}
      intelligence: {base: 13}
      aura: {base: 11}
      will: {base: 16}
      eyesight: {base: 10}
      hearing: {base: 10}
      smell: {base: 12}
      voice: {base: 13}
      comeliness: {base: 13}
      morality: {base: 9}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 13}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 78}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 56}}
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
      system: {shortcode: langharnic, masteryLevelBase: 74}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 83}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 24}}
    - {model: commons-sohl-skill-fish, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-fltch, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-skill-hide, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 36}}
    - {name: Agrik, type: affiliation, system: {shortcode: agrik, subType: divine}}
    - name: Agrik
      type: skill
      system:
        subType: mystical
        shortcode: agrik
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 13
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
**Social Class**: Freeman (unguilded)
**Height**: 5 ft 4 in
**Frame**: Light
**Weight**: 123 lb
**Appearance**: Attractive
**Hair Colour**: Black
**Eye Colour**: Hazel
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Skirmisher
**Apparent Wealth**: Little
**Weapons**: Mace, Falchion, Dagger
**Armor**: Leather
**Companions**: Roughnecks, baggage train
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 101-9 Fighting Order
**Birthday**: 9 Kelen 700 (Feniri)
**Appearance**: Age 20, height 5’4”, light frame, weight 123 lb, attractive appearance, dark complexion, black hair, hazel eyes
**Medical/Psyche**: Sterile/Pvaraphobia ((Fear of Peleahn Shek-Pvar) (Severe Will X1 (16))
**Size**: 5
**Languages**: Hârnic 14/74
**Scripts**: Lakise 13/83
**Religion**: Agrik Ritual: 13/13; Piety: 20
**Armor**: Woolen tunic, long Cowl, leggings, plate nasal half-helm; leather belt, calf boots, surcoat, bracers, and gauntlets. Dagger, mace, Falchion, round shield, and spear.
**Other Equipment**: Belt pouch
**Valuables**: 21d in coin
**Notes**:

## Biography

Copper Hook Laumak Skirmisher (LF)

Brigyne is the youngest of three. Her father, a gladiator from Pârthias Province
Ûmélria, died facing off with a renegade Peleahn Shek-Pvar in Pamesani arena in
Golotha. Her eldest sibling is Elzbeth of Zharhoff, a prominent singer, harper
and a Shenava Lyahvi Shek-Pvar. Her older brother Ranë Queldstar was a herald
for the Order of Demon Pameshlu the Insatiable. Brigynë and her brother grew up
in and around the Golotha Pamesani arena.

Brigynë wished to follow in her father’s footsteps as a gladiator; however, due
to her clumsy nature, she failed at becoming a gladiator. She performed menial
jobs around the arena. Brigynë’s brother Ranë made enemies within the Order of
the Octagonal Pit when his performances announcing matches' popularity exceeded
that of Mya of Risalsin [FFF 601-1], the Lieutenant to the Master of High
Discipline in the Order of the Octagonal Pit. In a fit of jealousy, Mya ordered
the murder of Ranë. Fortunately for Brigynë brother, despite having the same
clan’s name, they look nothing alike, and most forget their relationship. Thus,
Brigynë was unnoticed when the plans for Ranë’s murder were discussed within
earshot of her. She convinced her brother of the need to flee, so they both took
flight from the Order of Octagonal Pit, made their way to Hyen, and together
joined the fighting order of the Copper Hook.

Brigynë’s brother was accepted as a herald for the order and easily took up that
role. At the same time, Brigynë became one of the few females to enter the Order
of the Copper Hook. She had to earn and claw her way into acceptance as a sister
in the brotherhood of the order. She was trained as light foot infantry; she
excelled as a skirmisher. Her brother was assigned to the baggage train run by
Sergeant Rasczak, known as the Roughnecks, where he acts as scribe, bargains for
supplies, and keeps accounts for the baggage train. He used his small influence
to get his sister assigned to the roughnecks.

Brigynë is part of the ‘Ladies Square’ it’s composed of three of the four girls
in the Roughnecks and the squire Ryle Risalsin, whom they call ‘Dame Risalsin’.
Brigynë is an entirely accepted team member, and it is frequently whispered that
she is the more manly of the two siblings. Brigynë is blade sister to Izzy the
scout.

## Adventure Hooks

Ivashu Hunt. The Roughnecks take representatives of Golotha´s Pamesani games on
the Moor at Tesien. They want to capture Ivashu on the Moor and sell them to the
Octagonal Pit. The representatives are an old friend from the Order of Demon
Pameshlu the Insatiable, Ketta Renchasa, and her brother Ranë´s nemesis from the
Octagocal Pit, Mya of Risalsin.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 24" on
Lythia.com (Writer: Phil Calkins; Editor: Lauri Tuiskuharju, Joe Adams, Kerry
Mould; Artist: Richard Luschek; Layout: Kerry Mould; Art Sponsor: Phil & Hunter
Calkins), and is "fanon", a derivative work of copyrighted material by Columbia
Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 70 is the mean of the HM3 weapon skills Club 58, Mace (Club) 77, Dagger
  65, Shield 61, Round (Shield) 78, Spear 75, Sword 70, Falchion (Sword) 80.
- Ritual Agrik 13 as a mystical skill, beside the Agrik affiliation. Piety 20
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 42 as
  Discourse; Hidework 42 as Hideworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 75, Oratory
  26, Unarmed 66, Cooking 52, Foraging 52.
- HM3 gear with no SoHL counterpart, left off the sheet: Cloth Cowl, Surcoat,
  Bracers, Leather Gauntlets, Mace.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
