---
shortcode: gaerin
name: {full: Gaerin}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [mage]
  gender: male
  species: humanflk
  age: 36
  height: '5'' 9"'
  weight: 173 lbs
  frame: heavy
  appearance:
    eye_color: blue
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [saveknor]}
  packFolder: fffmages
  occupation: Shek-Pvar (Fyvria)
  items:
    - key: stf
      model: commons-note-weapongear-stf
      hm3: {system: {assocSkill: "Staff", weaponQuality: 15}}
    - {key: dgr, model: commons-note-weapongear-dgr, hm3: {system: {weaponQuality: 15}}}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 68}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 96, skillBase: {value: 16}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 80, skillBase: {value: 16}}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 90, skillBase: {value: 18}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 40, skillBase: {value: 8}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 93, skillBase: {value: 13}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 80, skillBase: {value: 10}}
    - shortcode: saveknor
      type: skill
      system: {masteryLevel: 22, skillBase: {value: 11}, ritual: {piety: 30}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 80, skillBase: {value: 16}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 90, skillBase: {value: 10}}}
    - {name: Staff, type: skill, system: {type: Combat, masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: agriculture, type: skill, system: {masteryLevel: 85, skillBase: {value: 17}}}
    - {shortcode: alchemy, type: skill, system: {masteryLevel: 80, skillBase: {value: 16}}}
    - shortcode: animalcraft
      type: skill
      name: Horses (Animalcraft)
      system: {masteryLevel: 70, skillBase: {value: 14}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 85, skillBase: {value: 10}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 90, skillBase: {value: 18}}}
    - {shortcode: fyvria, type: skill, system: {masteryLevel: 105, skillBase: {value: 21}}}
    - {shortcode: jmorvi, type: skill, system: {masteryLevel: 54, skillBase: {value: 18}}}
    - {shortcode: neutral, type: skill, system: {masteryLevel: 72, skillBase: {value: 18}}}
    - {shortcode: odivshe, type: skill, system: {masteryLevel: 48, skillBase: {value: 16}}}
    - shortcode: charm
      type: psionic
      name: Charm (F1)
      system: {masteryLevel: 36, skillBase: {value: 18}}
    - shortcode: clairvoyance
      type: psionic
      name: Clairvoyance (F1)
      system: {masteryLevel: 36, skillBase: {value: 18}}
    - shortcode: medium
      type: psionic
      name: Medium (F1)
      system: {masteryLevel: 36, skillBase: {value: 18}}
    - shortcode: mentalbolt
      type: psionic
      name: Mental Bolt (F1)
      system: {masteryLevel: 36, skillBase: {value: 18}}
    - shortcode: negation
      type: psionic
      name: Negation (F3)
      system: {masteryLevel: 36, skillBase: {value: 18}}
    - shortcode: psychometry
      type: psionic
      name: Psychometry (F3)
      system: {masteryLevel: 54, skillBase: {value: 18}}
    - shortcode: telekinesis
      type: psionic
      name: Telekinesis (F3)
      system: {masteryLevel: 36, skillBase: {value: 18}}
    - {name: "Hiri-Delyn* [18]", type: miscgear, system: {quantity: 1, notes: Vest}}
    - name: Badge of office
      type: miscgear
      system: {quantity: 1, notes: White hand on a field of white}
    - {name: White crystal visor, type: miscgear, system: {quantity: 1}}
    - {name: "Periapt of Essential Wizardry [30]", type: miscgear, system: {quantity: 1}}
    - {name: "Turantan Cakes [10]", type: miscgear, system: {quantity: 1}}
    - {name: "Focus Boots of Amberthan [24]", type: miscgear, system: {quantity: 1, notes: "24"}}
    - {name: "Decanter of Marvelous Elixer [12]", type: miscgear, system: {quantity: 1}}
    - {name: "Mantle of Everlasting Balm [100]", type: miscgear, system: {quantity: 1}}
    - name: Cloth tunic
      type: armorgear
      system:
        material: Cloth
        locations: [Shoulder, Upper Arm, Thorax, Abdomen, Hip, Groin]
        protection: {blunt: 4, edged: 4, piercing: 4, fire: 4}
        notes: "Enchanted [E2], +1."
    - name: White surcoat
      type: armorgear
      system:
        material: Cloth
        locations: [Shoulder, Thorax, Abdomen, Hip, Groin, Thigh]
        protection: {blunt: 4, edged: 4, piercing: 4, fire: 4}
        notes: "Artifact of Anasiron [36 ELs]. Enchanted [E2], +1."
    - name: Cloth leggings
      type: armorgear
      system:
        material: Cloth
        locations: [Hip, Groin, Thigh, Knee, Calf, Foot]
        protection: {blunt: 4, edged: 4, piercing: 4, fire: 4}
        notes: "Enchanted [E2], +1."
    - name: Hooded robe of white linen
      type: armorgear
      system:
        material: Cloth
        locations:
          - Skull
          - Neck
          - Shoulder
          - Upper Arm
          - Elbow
          - Forearm
          - Thorax
          - Abdomen
          - Hip
          - Groin
          - Thigh
        protection: {blunt: 4, edged: 4, piercing: 4, fire: 4}
        notes: "Cape of Turentan. Enchanted [E2], +1."
    - name: White leather calf boots
      type: armorgear
      system:
        material: Leather
        locations: [Calf, Foot]
        protection: {blunt: 8, edged: 12, piercing: 10, fire: 10}
        notes: "Boots of Turentan. Enchanted [E4], +4."
    - {name: Khuzan crowns, type: miscgear, system: {quantity: 15, notes: Worth £20.}}
  system:
    species: human
    sunsign: ulandus
    move: {base: 12}
    abilities:
      strength: {base: 14}
      stamina: {base: 10}
      dexterity: {base: 10}
      agility: {base: 12}
      intelligence: {base: 12}
      aura: {base: 18}
      will: {base: 18}
      eyesight: {base: 9}
      hearing: {base: 9}
      smell: {base: 18}
      voice: {base: 8}
      comeliness: {base: 15}
      morality: {base: 12}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 8}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 80}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 80}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 82}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 85}}
    - {model: commons-sohl-skill-ridg, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {masteryLevelBase: 55}}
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
    - model: commons-sohl-skill-spirit
      name: Mental Conflict
      system: {shortcode: psimentalconflict, masteryLevelBase: 90}
    - model: commons-sohl-skill-spirit
      name: Charm
      system: {shortcode: psicharm, masteryLevelBase: 36}
    - model: commons-sohl-skill-spirit
      name: Clairvoyance
      system: {shortcode: psiclairvoyance, masteryLevelBase: 36}
    - model: commons-sohl-skill-spirit
      name: Medium
      system: {shortcode: psimedium, masteryLevelBase: 36}
    - model: commons-sohl-skill-spirit
      name: Mental Bolt
      system: {shortcode: psimentalbolt, masteryLevelBase: 36}
    - model: commons-sohl-skill-spirit
      name: Negation
      system: {shortcode: psinegation, masteryLevelBase: 36}
    - model: commons-sohl-skill-spirit
      name: Psychometry
      system: {shortcode: psipsychometry, masteryLevelBase: 54}
    - model: commons-sohl-skill-spirit
      name: Telekinesis
      system: {shortcode: psitelekinesis, masteryLevelBase: 36}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 93}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 80}
    - {model: commons-sohl-skill-agri, system: {masteryLevelBase: 85}}
    - {model: commons-sohl-mysticalability-alch, system: {masteryLevelBase: 80}}
    - model: commons-sohl-skill-anmcft
      name: Horses (Animalcraft)
      system: {shortcode: anmcfthorsesanimalcraft, masteryLevelBase: 70}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-trak, system: {masteryLevelBase: 90}}
    - {name: "Save-K'nor", type: affiliation, system: {shortcode: saveknor, subType: divine}}
    - name: "Save-K'nor"
      type: skill
      system:
        subType: mystical
        shortcode: saveknor
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 22
    - {name: Fyvria, type: affiliation, system: {shortcode: fyvria, subType: arcane}}
    - name: Fyvria
      type: skill
      system:
        subType: mystical
        shortcode: fyvria
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 105
    - {name: Jmorvi, type: affiliation, system: {shortcode: jmorvi, subType: arcane}}
    - name: Jmorvi
      type: skill
      system:
        subType: mystical
        shortcode: jmorvi
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 54
    - {name: Neutral, type: affiliation, system: {shortcode: neutral, subType: arcane}}
    - name: Neutral
      type: skill
      system:
        subType: mystical
        shortcode: neutral
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 72
    - {name: Odivshe, type: affiliation, system: {shortcode: odivshe, subType: arcane}}
    - name: Odivshe
      type: skill
      system:
        subType: mystical
        shortcode: odivshe
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 48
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
**Apparent Age**: Mid Thirties
**Culture**: Feudal
**Social Class**: Guildsman
**Height**: 5 ft 9 in
**Frame**: Heavy
**Weight**: 173 lb
**Appearance**: Attractive
**Hair Colour**: Brown
**Eye Colour**: Blue
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Physician
**Apparent Wealth**: Moderate
**Weapons**: None
**Armor**: None
**Companions**: Arrilion, Danin, Gaerin, Korbin, and Silan
**Other obvious features**: None
**Notes**:

# Dossier {#dossier}

**Title**: FFF 704Z Fyvrian Mage
**Birthday**: ? (Ula)
**Appearance**: Age 36, 5’9”, 173 lb, heavy frame (size 7), attractive appearance, medium complexion, brown hair, blue eyes
**Medical/Psyche**: Hypochondria (imagined illness) [Mild] 90
**Size**: 7
**Languages**: Hârnic 13/93
**Scripts**: Lakise 10/80
**Religion**: Ritual: Save-K’nor 11/22; Piety: 30
**Convocations**: Fyvria 21/105 (5 stars), Jmorvi 18/54, Neutral 18/72, Odivshe 16/48
**Spells**: Fyvria: All; Neutral: All, Jmorvi/Odivshe: All (3rd level or lower)
**Psionics**: Charm 18/36, Clairvoyance 18/36, Medium 18/36, Mental Bolt 18/36, Negation 18/36, Psychometry 18/54, Telekinesis 18/36.
**Armor**: Cloth tunic, surcoat, leggings, and hooded robe (+1/[E2]); Leather calf boots (+4/[E4]); Hiri-Delyn* (vest) [18]. Staff, dagger.
**Other Equipment**: Badge of office (white hand on a field of white), hooded robe of white linen (Cape of Turentan), white surcoat (Artifact of Anasiron [36 ELs]), white leather calf boots (Boots of Turentan), white crystal visor, Periapt of Essential Wizardry [30], Turantan Cakes [10], Focus (24) Boots of Amberthan [24], Decanter of Marvelous Elixer [12], and Mantle of Everlasting Balm [100]
**Valuables**: £20 (15 Khuzan Crowns) and 68d in silver coin
**Notes**: * Hiri Delyn is an impenetrable vest of Earthmaster origin that stops any physical blow. Each strike expends one charge.

## Biography

The humans of Kethira are not ready for the reality of their world.
Approximately 720 years ago, coinciding with the founding of Emelrene and
Melderyn, much magic and arcana was driven underground. The existence of most
magical or extraordinary beasts faded from human consciousness with the
exception of a few species of creatures too large in number to be totally
forgotten, including the gargun, ivashu, dragons, fey, and the odd chimera.

All creatures, races, and magical beasts were allowed to join polite human
society provided they suitably disguise themselves as ordinary humans and
register as outsiders with the Melderyn or Emelrene Registry of Arcana.

This secret is the most jealously guarded knowledge of the Ancient and Esoteric
Order of the Gentle White Hand. Few outsiders know that all that stands between
their simple world and the chaos of the abyss are the Men in White!

Shenava (master) Fyvrian Shek-Pvar. Journeyman Physician.

Gaerin never knew his parents and was raised by a wealthy guildsman in Emelrene.
While apprenticed to a Fyvrian mage/physician, his family was slaughtered by a
Lia-Kavair gang. At the end of his apprenticeship, Gaerin ruthlessly hunted down
and poisoned or slit the throat of each member of the gang.

His dogged determination attracted the attention of the White Hand, which he
joined in 710.

Gaerin is a skeptic who rarely smiles. He has a dour personality and is
difficult to get to know. Arrilion finds Gaerin’s blood-stained smock
troublesome and would rather he keep it clean.

An exceptionally capable alchemist, Gaerin can concoct most any potion or
medicine provided the right materials are at hand. He is a hypochondriac but his
ever-present medicine bag usually has what he needs to treat whatever ailment he
is suffering from at the moment.

A cracked and rust-pitted surgeon’s knife always hangs at his side. Gaerin uses
it with remarkable efficiency whether performing surgery or an assassination.

## Adventure Hooks

The Last Dragon: While walking through the market, Gaerin catches a glimpse of
the dragon tattoo that symbolized the Lia-Kavair gang that killed his family. He
now knows he has at least one more murderer on whom to wreak vengeance.

## Credits

This character is taken from "Friends, Foes, and Followers, The Men in White" on
Lythia.com (Author: Patrick McDonald; Editor: Brent Bailey; Artist: Richard
Luschek; Art Sponsor: Patrick McDonald), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgment: To my good friend, Ken Snellings, HârnCon supporter,
exquisite cartographer, and all around hero, who bears no similarity, except a
vague similarity in appearance, to this character.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 82 is the mean of the HM3 weapon skills Dagger 90, Staff 75.
- Mental Conflict (HM3 psionic, ML 90) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Charm (HM3 psionic, ML 36) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Clairvoyance (HM3 psionic, ML 36) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Medium (HM3 psionic, ML 36) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Mental Bolt (HM3 psionic, ML 36) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Negation (HM3 psionic, ML 36) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Psychometry (HM3 psionic, ML 54) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Telekinesis (HM3 psionic, ML 36) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Ritual Save-K'nor 22 as a mystical skill, beside the Save-K'nor affiliation.
  Piety 30 has no SoHL counterpart.
- Convocation Fyvria 105 as a mystical skill, beside the Fyvria affiliation.
- Convocation Jmorvi 54 as a mystical skill, beside the Jmorvi affiliation.
- Convocation Neutral 72 as a mystical skill, beside the Neutral affiliation.
- Convocation Odivshe 48 as a mystical skill, beside the Odivshe affiliation.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 52 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 96, Oratory
  36, Unarmed 75, Foraging 75.
- HM3 gear with no SoHL counterpart, left off the sheet: Hiri-Delyn* [18], Badge
  of office, White crystal visor, Periapt of Essential Wizardry [30], Turantan
  Cakes [10], Focus Boots of Amberthan [24], Decanter of Marvelous Elixer [12],
  Mantle of Everlasting Balm [100], Cloth tunic, White surcoat, Cloth leggings,
  Hooded robe of white linen, White leather calf boots, Khuzan crowns.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
