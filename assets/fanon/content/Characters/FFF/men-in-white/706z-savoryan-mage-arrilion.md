---
shortcode: arrilion
name: {full: Arrilion}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [mage]
  gender: male
  species: sindarinflk
  height: '5'' 9"'
  weight: 126 lbs
  frame: scant
  appearance:
    eye_color: violet
    hair_color: white
    skin_color: fair
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [siem]}
  packFolder: fffmages
  occupation: Shek Pvar (Savorya)
  items:
    - {key: lkni, model: commons-note-weapongear-lkni, hm3: {system: {assocSkill: "Longknife"}}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 95, skillBase: {value: 19}}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 85, skillBase: {value: 17}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 80, skillBase: {value: 16}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Sindarin"
      system: {masteryLevel: 96, skillBase: {value: 16}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {shortcode: languageharnic, masteryLevel: 80, skillBase: {value: 16}}
    - shortcode: language
      type: skill
      name: "Language: Khuzan"
      system: {shortcode: languagekhuzan, masteryLevel: 80, skillBase: {value: 16}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 87, skillBase: {value: 17}}
    - shortcode: script
      type: skill
      name: "Script: Runic"
      system: {shortcode: scriptrunic, masteryLevel: 87, skillBase: {value: 17}}
    - shortcode: script
      type: skill
      name: "Script: Selenian"
      system: {shortcode: scriptselenian, masteryLevel: 87, skillBase: {value: 17}}
    - shortcode: siem
      type: skill
      system: {masteryLevel: 36, skillBase: {value: 18}, ritual: {piety: 100}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 44, skillBase: {value: 11}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - name: Longknife
      type: skill
      system: {type: Combat, masteryLevel: 55, skillBase: {value: 11}}
    - name: Heartbow
      type: skill
      system: {type: Combat, masteryLevel: 70, skillBase: {value: 14}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 105, skillBase: {value: 21}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 100, skillBase: {value: 20}}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 90, skillBase: {value: 18}}}
    - {shortcode: runecraft, type: skill, system: {masteryLevel: 115, skillBase: {value: 23}}}
    - {shortcode: tarotry, type: skill, system: {masteryLevel: 100, skillBase: {value: 20}}}
    - {shortcode: hidework, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: inkcraft, type: skill, system: {masteryLevel: 95, skillBase: {value: 1922}}}
    - {shortcode: lyahvi, type: skill, system: {masteryLevel: 66, skillBase: {value: 22}}}
    - {shortcode: neutral, type: skill, system: {masteryLevel: 80, skillBase: {value: 20}}}
    - {shortcode: odivshe, type: skill, system: {masteryLevel: 57, skillBase: {value: 19}}}
    - {shortcode: savorya, type: skill, system: {masteryLevel: 120, skillBase: {value: 24}}}
    - shortcode: pyrokinesis
      type: psionic
      name: Pyrokinesis (F3)
      system: {masteryLevel: 40, skillBase: {value: 20}}
    - shortcode: transmutation
      type: psionic
      name: Transmutation (F4)
      system: {masteryLevel: 42, skillBase: {value: 21}}
    - shortcode: prescience
      type: psionic
      name: Prescience (F2)
      system: {masteryLevel: 42, skillBase: {value: 21}}
    - shortcode: sensitivity
      type: psionic
      name: Sensitivity (F1)
      system: {masteryLevel: 42, skillBase: {value: 21}}
    - shortcode: healing
      type: psionic
      name: Healing (F2)
      system: {masteryLevel: 80, skillBase: {value: 20}}
    - shortcode: telepathy
      type: psionic
      name: Telepathy (F3)
      system: {masteryLevel: 42, skillBase: {value: 21}}
    - shortcode: telekinesis
      type: psionic
      name: Telekinesis (F3)
      system: {masteryLevel: 40, skillBase: {value: 20}}
    - shortcode: mentalbolt
      type: psionic
      name: Mental Bolt (F1)
      system: {masteryLevel: 60, skillBase: {value: 20}}
    - shortcode: hex
      type: psionic
      name: Hex (F2)
      system: {masteryLevel: 40, skillBase: {value: 20}}
    - {name: "Hiri-Delyn* [18]", type: miscgear, system: {quantity: 1, notes: Vest}}
    - {name: Badge of office, type: miscgear, system: {quantity: 1}}
    - {name: White crystal visor, type: miscgear, system: {quantity: 1}}
    - {name: "Periapt of Essential Wizardry [30]", type: miscgear, system: {quantity: 1}}
    - {name: "Turantan Cakes [10]", type: miscgear, system: {quantity: 1}}
    - {name: Focus, type: miscgear, system: {quantity: 1, notes: "24"}}
    - {name: Amulet, type: miscgear, system: {quantity: 1, notes: "Artifact of Negation [18]"}}
    - {name: "Cone of Esoteric Insight [18]", type: miscgear, system: {quantity: 1}}
    - {name: "Periapt of the Gift of Tongues [30]", type: miscgear, system: {quantity: 1}}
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
    - name: Hartbow
      type: weapongear
      system: {assocSkill: Heartbow, weight: 2, weaponQuality: 17, blunt: 1}
  system:
    species: sindarin
    sunsign: tai
    move: {base: 12}
    abilities:
      strength: {base: 12}
      stamina: {base: 14}
      dexterity: {base: 10}
      agility: {base: 12}
      intelligence: {base: 18}
      aura: {base: 22}
      will: {base: 18}
      eyesight: {base: 20}
      hearing: {base: 10}
      smell: {base: 11}
      voice: {base: 13}
      comeliness: {base: 15}
      morality: {base: 17}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 13}}
    - {model: commons-sohl-skill-archery, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 80}}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 90}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 105}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 95}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 70}}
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
      system: {shortcode: psimentalconflict, masteryLevelBase: 85}
    - model: commons-sohl-skill-spirit
      name: Pyrokinesis
      system: {shortcode: psipyrokinesis, masteryLevelBase: 40}
    - model: commons-sohl-skill-spirit
      name: Transmutation
      system: {shortcode: psitransmutation, masteryLevelBase: 42}
    - model: commons-sohl-skill-spirit
      name: Prescience
      system: {shortcode: psiprescience, masteryLevelBase: 42}
    - model: commons-sohl-skill-spirit
      name: Sensitivity
      system: {shortcode: psisensitivity, masteryLevelBase: 42}
    - model: commons-sohl-skill-spirit
      name: Healing
      system: {shortcode: psihealing, masteryLevelBase: 80}
    - model: commons-sohl-skill-spirit
      name: Telepathy
      system: {shortcode: psitelepathy, masteryLevelBase: 42}
    - model: commons-sohl-skill-spirit
      name: Telekinesis
      system: {shortcode: psitelekinesis, masteryLevelBase: 40}
    - model: commons-sohl-skill-spirit
      name: Mental Bolt
      system: {shortcode: psimentalbolt, masteryLevelBase: 60}
    - model: commons-sohl-skill-spirit
      name: Hex
      system: {shortcode: psihex, masteryLevelBase: 40}
    - model: commons-sohl-skill-lang
      name: "Language: Sindarin"
      system: {shortcode: langsindarin, masteryLevelBase: 96}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 80}
    - model: commons-sohl-skill-lang
      name: "Language: Khuzan"
      system: {shortcode: langkhuzan, masteryLevelBase: 80}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 87}
    - model: commons-sohl-skill-script
      name: "Script: Runic"
      system: {shortcode: scriptrunic, masteryLevelBase: 87}
    - model: commons-sohl-skill-script
      name: "Script: Selenian"
      system: {shortcode: scriptselenian, masteryLevelBase: 87}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 100}}
    - {model: commons-sohl-mysticalability-runecft, system: {masteryLevelBase: 115}}
    - {model: commons-sohl-mysticalability-tarot, system: {masteryLevelBase: 100}}
    - {model: commons-sohl-skill-hide, system: {masteryLevelBase: 60}}
    - {name: Siem, type: affiliation, system: {shortcode: siem, subType: divine}}
    - name: Siem
      type: skill
      system:
        subType: mystical
        shortcode: siem
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 36
    - {name: Lyahvi, type: affiliation, system: {shortcode: lyahvi, subType: arcane}}
    - name: Lyahvi
      type: skill
      system:
        subType: mystical
        shortcode: lyahvi
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 66
    - {name: Neutral, type: affiliation, system: {shortcode: neutral, subType: arcane}}
    - name: Neutral
      type: skill
      system:
        subType: mystical
        shortcode: neutral
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 80
    - {name: Odivshe, type: affiliation, system: {shortcode: odivshe, subType: arcane}}
    - name: Odivshe
      type: skill
      system:
        subType: mystical
        shortcode: odivshe
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 57
    - {name: Savorya, type: affiliation, system: {shortcode: savorya, subType: arcane}}
    - name: Savorya
      type: skill
      system:
        subType: mystical
        shortcode: savorya
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 120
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

**Species**: Human?
**Sex**: Male
**Apparent Age**: Thirtysomething
**Culture**: Feudal
**Social Class**: Guildsman
**Height**: 5 ft 9 in
**Frame**: Scant
**Weight**: 126 lb
**Appearance**: Handsome
**Hair Colour**: White
**Eye Colour**: Violet
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Lexigrapher
**Apparent Wealth**: Moderate
**Weapons**: None
**Armor**: None
**Companions**: None
**Other obvious features**: Talisman
**Notes**:

# Dossier {#dossier}

**Title**: FFF 706Z Savoryan Mage
**Birthday**: unknown (Tai)
**Appearance**: Age unknown, 5’ 9”, 126 lb, scant frame (size 5), handsome appearance, fair complexion, white hair, violet eyes
**Medical/Psyche**: Mysophobia (fear of dirt/filth) [Mild] / 90
**Size**: 5
**Languages**: Sindarin 16/96, Hârnic 16/80, Khuzan 16/80
**Scripts**: Lakise 17/87, Runic 17/87, Selenian 17/87
**Religion**: Ritual: Siem 18/36; Piety: 100
**Convocations**: Lyahvi 22/66, Neutral 20/80, Odivshe 19/57, Savorya 24/120 (5 stars)
**Spells**: Savorya: All; Neutral: All, Lyahvi: All (4th level or lower); Odivshe All (4th level or lower).
**Psionics**: Pyrokinesis, 20/40, Transmutation 21/42, Prescience 21/42, Sensitivity 21/42, Healing 20/80, Telepathy 21/42, Telekinesis 20/40, Mental Bolt 20/60, Hex 20/40
**Armor**: Cloth tunic, surcoat, leggings, and hooded robe (+1/[E2]); Leather calf boots (+4/[E4]); Hiri-Delyn* (vest) [18]. Longknife, hartbow.
**Other Equipment**: Badge of office, white linen hooded robe (Cape of Turentan), white surcoat (Artifact of Anasiron [36 ELs]), white linen calf boots (Boots of Turentan), white crystal visor, Periapt of Essential Wizardry [30], Turantan Cakes [10], Focus (24), amulet (Artifact of Negation [18]), Cone of Esoteric Insight [18], and Periapt of the Gift of Tongues [30]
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

Shenava (master) Savoryan Shek-Pvar/White Hand. Journeyman Lexigrapher.

Arrilion left the Shava Forest more than 1,000 years ago. His time in the
Sindarin lands has long since been forgotten. He left his life there because he
could not face the grief of a personal tragedy he has tried to forget. He is a
powerful Savoryan and his memory has been altered by arcane means, perhaps by
his own doing. Silan believes Arrilion to have lost much arcane lore when he
left his past behind.

Arrilion has been with the White Hand since the organization was established. As
the leader of his wheel, he sees himself responsible for all the members of his
party and is fond of each of them, even Khâl, with whom he regularly disagrees.

Arrilion is obsessed with cleanliness and does not tolerate dirt or filth in any
of his or his team members’ equipment or lodgings.

He constantly has a scroll in his hand and always seems to have the answer at
his fingertips, regardless of the question being asked.

## Adventure Hooks

Remembrances: An encounter stirs up long-hidden memories of his life with the
Sindarin and the tragedy too devastating to bear. Can Arrilion reconcile his
grief or will he be driven to madness by dark and arcane lore?

Wand of Blessed Forgetfulness: EGO: 10; PURPOSE: protect the secret; POWERS:
Ward; Fount [12], Resurge, Vessel of Illadin: (Forget/6; Memory Pool/6; Phantom
Memory/6; & Remember/6; Chain/1)].

## Credits

This character is taken from "Friends, Foes, and Followers, The Men in White" on
Lythia.com (Author: Patrick McDonald; Editor: Brent Bailey; Artist: Richard
Luschek; Art Sponsor: Patrick McDonald), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgment: To my good friend, Jeremy Baker, HârnCon supporter and
publisher extraordinaire, who bears a distinct similarity to this character in
(at least) appearance.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 55 is the mean of the HM3 weapon skills Longknife 55.
- Archery 70 is the mean of the HM3 bow skills Heartbow 70.
- Mental Conflict (HM3 psionic, ML 85) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Pyrokinesis (HM3 psionic, ML 40) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Transmutation (HM3 psionic, ML 42) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Prescience (HM3 psionic, ML 42) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Sensitivity (HM3 psionic, ML 42) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Healing (HM3 psionic, ML 80) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Telepathy (HM3 psionic, ML 42) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Telekinesis (HM3 psionic, ML 40) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Mental Bolt (HM3 psionic, ML 60) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Hex (HM3 psionic, ML 40) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Ritual Siem 36 as a mystical skill, beside the Siem affiliation. Piety 100 has
  no SoHL counterpart.
- Convocation Lyahvi 66 as a mystical skill, beside the Lyahvi affiliation.
- Convocation Neutral 80 as a mystical skill, beside the Neutral affiliation.
- Convocation Odivshe 57 as a mystical skill, beside the Odivshe affiliation.
- Convocation Savorya 120 as a mystical skill, beside the Savorya affiliation.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 80 as
  Discourse; Hidework 60 as Hideworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 70, Oratory
  60, Unarmed 44, Inkcraft 95.
- HM3 gear with no SoHL counterpart, left off the sheet: Hiri-Delyn* [18], Badge
  of office, White crystal visor, Periapt of Essential Wizardry [30], Turantan
  Cakes [10], Focus, Amulet, Cone of Esoteric Insight [18], Periapt of the Gift
  of Tongues [30], Cloth tunic, White surcoat, Cloth leggings, Hooded robe of
  white linen, White leather calf boots, Khuzan crowns, Hartbow.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
