---
shortcode: ebonofvastin
name: {full: Ebon of Vastin}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [warrior]
  gender: female
  species: humanflk
  age: 25
  born: 695.84
  height: '6'' 1"'
  weight: 175 lbs
  frame: medium
  appearance:
    eye_color: hazel
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [naveh]}
  packFolder: fffmilitary
  affiliations: {fffbaggagetrain: {rank: 1}}
  occupation: "Laundress, tailor"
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 44, skillBase: {value: 11}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 36, skillBase: {value: 9}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: lovecraft, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 24, skillBase: {value: 12}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 72, skillBase: {value: 12}}
    - shortcode: naveh
      type: skill
      system: {masteryLevel: 12, skillBase: {value: 12}, ritual: {piety: 20}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: club, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 46, skillBase: {value: 12}}}
    - shortcode: dagger
      type: skill
      name: Knife (Dagger)
      system: {shortcode: knifedagger, masteryLevel: 53, skillBase: {value: 12}}
    - {shortcode: animalcraft, type: skill, system: {masteryLevel: 49, skillBase: {value: 14}}}
    - shortcode: animalcraft
      type: skill
      name: Oxcraft (Animalcraft)
      system: {shortcode: oxcraftanimalcraft, masteryLevel: 58, skillBase: {value: 14}}
    - {shortcode: brewing, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - shortcode: brewing
      type: skill
      name: Beer/ale (Brewing)
      system: {shortcode: beeralebrewing, masteryLevel: 60, skillBase: {value: 14}}
    - {shortcode: fishing, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 40, skillBase: {value: 10}}}
    - {shortcode: textilecraft, type: skill, system: {masteryLevel: 52, skillBase: {value: 10}}}
    - shortcode: textilecraft
      type: skill
      name: Sewing (Textilecraft)
      system: {shortcode: sewingtextilecraft, masteryLevel: 62, skillBase: {value: 10}}
    - shortcode: textilecraft
      type: skill
      name: Tailoring (Textilecraft)
      system: {shortcode: tailoringtextilecraft, masteryLevel: 65, skillBase: {value: 10}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 40, skillBase: {value: 10}}}
    - name: Cloth Dress
      type: armorgear
      system:
        material: Cloth
        locations:
          - Upper Arm
          - Shoulder
          - Thorax
          - Abdomen
          - Hip
          - Groin
          - Forearm
          - Elbow
          - Thigh
          - Knee
          - Calf
        protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    - {shortcode: LShirt, type: armorgear}
    - name: Cloth x4 Loincloth
      type: armorgear
      system:
        material: Cloth x4
        locations: [Groin]
        protection: {blunt: 2, edged: 4, piercing: 2, fire: 4}
        isEquipped: false
    - {shortcode: LLeg, type: armorgear}
    - {shortcode: LApn, type: armorgear}
    - {shortcode: LCap, type: armorgear}
    - {shortcode: LtShoe, type: armorgear}
    - {shortcode: Clb, type: weapongear, system: {piercing: -1}}
    - {shortcode: Kni, type: weapongear, system: {assocSkill: "Knife (Dagger)"}}
    - {shortcode: beltpouchl3, type: containergear}
    - {shortcode: pence, type: miscgear, system: {quantity: 163}}
  system:
    species: human
    sunsign: feniri
    move: {base: 11}
    abilities:
      strength: {base: 13}
      stamina: {base: 14}
      dexterity: {base: 15}
      agility: {base: 13}
      intelligence: {base: 12}
      aura: {base: 12}
      will: {base: 12}
      eyesight: {base: 5}
      hearing: {base: 10}
      smell: {base: 13}
      voice: {base: 13}
      comeliness: {base: 11}
      morality: {base: 8}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 15}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 8}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 8}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 13}}
    - {model: sohl-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 52}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 52}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 65}}
    - {model: sohl-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 44}}
    - {model: sohl-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: sohl-sohl-mysticalability-sprt}
    - model: sohl-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 72}
    - {model: sohl-sohl-skill-anmcft, system: {masteryLevelBase: 49}}
    - model: sohl-sohl-skill-anmcft
      name: Oxcraft (Animalcraft)
      system: {shortcode: anmcftoxcraftanimalcraft, masteryLevelBase: 58}
    - {model: sohl-sohl-skill-brew, system: {masteryLevelBase: 56}}
    - model: sohl-sohl-skill-brew
      name: Beer/ale (Brewing)
      system: {shortcode: brewbeeralebrewing, masteryLevelBase: 60}
    - {model: sohl-sohl-skill-fish, system: {masteryLevelBase: 33}}
    - {model: sohl-sohl-skill-herb, system: {masteryLevelBase: 40}}
    - {model: sohl-sohl-skill-txtl, system: {masteryLevelBase: 52}}
    - model: sohl-sohl-skill-txtl
      name: Sewing (Textilecraft)
      system: {shortcode: txtlsewingtextilecraft, masteryLevelBase: 62}
    - model: sohl-sohl-skill-txtl
      name: Tailoring (Textilecraft)
      system: {shortcode: txtltailoringtextilecraft, masteryLevelBase: 65}
    - {model: sohl-sohl-armorgear-lshirt}
    - {model: sohl-sohl-armorgear-lleg}
    - {model: sohl-sohl-armorgear-lapn}
    - {model: sohl-sohl-armorgear-lcap}
    - {model: sohl-sohl-armorgear-ltshoe}
    - {model: sohl-sohl-weapongear-clb}
    - {model: sohl-sohl-weapongear-kni}
    - {model: sohl-sohl-containergear-beltpouchl3}
    - {model: sohl-sohl-miscgear-pence, system: {quantity: 163}}
    - {name: Naveh, type: affiliation, system: {shortcode: naveh, subType: divine}}
    - name: Naveh
      type: skill
      system:
        subType: mystical
        shortcode: naveh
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
**Sex**: Female
**Apparent Age**: Adult
**Culture**: Feudal
**Social Class**: Free
**Height**: 6 ft 1 in
**Frame**: Medium
**Weight**: 175 lb
**Appearance**: Average
**Hair Colour**: Brown
**Eye Colour**: Hazel
**Voice**: Excellent
**Obvious Medical Traits**: Missing Right Eye
**Apparent Occupation**: Servant
**Apparent Wealth**: Moderate
**Weapons**: Club, Knife
**Armour**: Cloth gown, and apron
**Companions**: Baggage train, Roughnecks
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 199-1 Camp Follower Laundress
**Birthday**: 24 Kelen 695 (Feniri)
**Appearance**: Age 25, height 6’ 1”, medium frame, weight 175 lb, average appearance, medium complexion, brown hair, hazel eyes
**Medical/Psyche**: Missing right eye
**Size**: 7
**Languages**: Hârnic 12/72
**Religion**: Naveh Ritual: 12/12; Piety: 20
**Armor**: Woolen gown, linin shirt, drawers, hose, apron, coif; Leather shoes; Club, knife
**Other Equipment**: Belt pouch
**Valuables**: 163d in silver
**Notes**:

## Biography

Laundress/Tailor/Seamstress/Alewife

Ebon of Vastin is the daughter of a fisherman and his wife in Weseda, Rethem,
who could ill afford another mouth to feed. Ebon was sold to a slaver with
specific clients' needs at the earliest opportunity. Ebon served as a servant
and companion to those clients. She worked for Lia-Kavair and provided
information to its network, earning her way up the system and coming to the
attention of its boss, Avner of Gorth. He assigned her to the baggage train. She
is the laundress/tailor and sometimes alewife on the baggage train. Still, her
primary role is to look out for Avner's concerns about smuggling and other
illicit Lia-Kavair activities for her guild master.

Ebon "mothers" Dube the porter and Uthena of Lyrken to watch out for their
safety and ensure they follow the "rules" no matter how unwritten. Ebon holds on
to Dube's money to keep others from taking advantage of his dim-witted nature so
that he is not penniless. Ebon lost her eye to a cruel Ilviran master who wanted
to see the effects of summoning Vlasta. Ebon has had a dim view of Ivashu and
Ilvirans ever since.

Ebon is extraordinarily tall at 6’1“for a woman. She provides laundry, sewing,
tailoring, and seamstress services for the baggage train. She also brews an ale
that she sells to supported units of the baggage train when they are resupplied.
She fixes minor clothing and uniform blemishes and damages the Copper Hook
soldier uniforms and gear. She can estimate sizes accurately and provide uniform
exchanges or repair requirements for gear and apparel.

She drives her cart in the baggage train. Despite her looks and damaged eye,
Ebon has been known to turn the occasional trick for additional coin when the
opportunity presents itself. She has a good relationship with the rest of the
baggage train and T’kelen (Sergeant) Jean of Rasczak of the Roughnecks. Her ale
is significantly cheaper for the baggage train and the Roughnecks than for the
rank and file of supported units, as are her tailoring /seamstress and laundry
services.

## Adventure Hooks

Laundry: The PCs are offered laundry services and some “extras” from the
seamstress of the baggage train. Her feelings will be hurt if the PCs spurn her
advances.

Seamstress when needed: A formal ball has been announced, and Ebon has offered
her services to create an exquisite dress for the occasion.

Do not mess with my boy: Ebon brings to the attention of several Copper Hook
soldiers that Dube is unduly messed with by unworthy inebriated individuals.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 23" on
Lythia.com (Writer: Phil Calkins; Editors: Lauri Tuiskuharju, Joe Adams, Kerry
Mould; Artist: Richard Luschek; Layout: Kerry Mould; Art Sponsor: Phill & Hunter
Calkins), and is "fanon", a derivative work of copyrighted material by Columbia
Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 52 is the mean of the HM3 weapon skills Club 56, Dagger 46, Knife
  (Dagger) 53.
- Ritual Naveh 12 as a mystical skill, beside the Naveh affiliation. Piety 20
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 48 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 65,
  Lovecraft 60, Oratory 24, Unarmed 56, Weatherlore 40.
- HM3 gear with no SoHL counterpart, left off the sheet: Cloth Dress, Cloth x4
  Loincloth.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
