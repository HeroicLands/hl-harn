---
shortcode: korbin
name: {full: Korbin}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [mage]
  gender: male
  species: humanflk
  age: 38
  height: '5'' 4"'
  weight: 137 lbs
  frame: medium
  appearance:
    eye_color: hazel
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [saveknor]}
  packFolder: fffmages
  occupation: Shek-Pvar (Peleahn)
  items:
    - {key: taburi, model: weapongear-taburi}
    - {key: dgr, model: commons-note-weapongear-dgr}
    - {key: slng, model: commons-note-weapongear-slng}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 50, skillBase: {value: 10}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 80, skillBase: {value: 16}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: language
      type: skill
      name: "Language: Scripts: Lakise"
      system: {shortcode: languagescriptslakise, masteryLevel: 82, skillBase: {value: 12}}
    - shortcode: saveknor
      type: skill
      system: {masteryLevel: 24, skillBase: {value: 12}, ritual: {piety: 26}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 80, skillBase: {value: 16}}}
    - {shortcode: sling, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: alchemy, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 40, skillBase: {value: 10}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: metalcraft, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: timbercraft, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: woodcraft, type: skill, system: {masteryLevel: 64, skillBase: {value: 16}}}
    - {shortcode: jmorvi, type: skill, system: {masteryLevel: 51, skillBase: {value: 17}}}
    - {shortcode: lyahvi, type: skill, system: {masteryLevel: 51, skillBase: {value: 17}}}
    - {shortcode: neutral, type: skill, system: {masteryLevel: 68, skillBase: {value: 17}}}
    - {shortcode: peleahn, type: skill, system: {masteryLevel: 100, skillBase: {value: 18}}}
    - shortcode: charm
      type: psionic
      name: Charm (F1)
      system: {masteryLevel: 36, skillBase: {value: 18}}
    - shortcode: disembodiment
      type: psionic
      name: Disembodiment (F2)
      system: {masteryLevel: 36, skillBase: {value: 18}}
    - shortcode: hex
      type: psionic
      name: Hex (F2)
      system: {masteryLevel: 34, skillBase: {value: 17}}
    - shortcode: healing
      type: psionic
      name: Healing (F2)
      system: {masteryLevel: 68, skillBase: {value: 17}}
    - shortcode: medium
      type: psionic
      name: Medium (F1)
      system: {masteryLevel: 51, skillBase: {value: 17}}
    - shortcode: mentalbolt
      type: psionic
      name: Mental Bolt (F1)
      system: {masteryLevel: 51, skillBase: {value: 17}}
    - shortcode: negation
      type: psionic
      name: Negation (F3)
      system: {masteryLevel: 34, skillBase: {value: 17}}
    - shortcode: pyrokinesis
      type: psionic
      name: Pyrokinesis (F3)
      system: {masteryLevel: 38, skillBase: {value: 18}}
    - {name: "Hiri-Delyn* [18]", type: miscgear, system: {quantity: 1, notes: Vest}}
    - name: Badge of office
      type: miscgear
      system: {quantity: 1, notes: White hand on a field of white}
    - {name: White crystal visor, type: miscgear, system: {quantity: 1}}
    - {name: "Periapt of Essential Wizardry [30]", type: miscgear, system: {quantity: 1}}
    - {name: "Turentan Cakes [10]", type: miscgear, system: {quantity: 1}}
    - {name: Focus, type: miscgear, system: {quantity: 1, notes: "24"}}
    - {name: "Silken Boots of Juraya [10]", type: miscgear, system: {quantity: 1}}
    - {name: "Orbs of Sislana [6]", type: miscgear, system: {quantity: 1, notes: Smoke}}
    - {name: "Chandela’s Bowl [10]", type: miscgear, system: {quantity: 1}}
    - {name: "Eye of Xaral-Akyr [100]", type: miscgear, system: {quantity: 1}}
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
    sunsign: nadai
    move: {base: 13}
    abilities:
      strength: {base: 14}
      stamina: {base: 13}
      dexterity: {base: 16}
      agility: {base: 13}
      intelligence: {base: 11}
      aura: {base: 18}
      will: {base: 15}
      eyesight: {base: 9}
      hearing: {base: 9}
      smell: {base: 12}
      voice: {base: 13}
      comeliness: {base: 13}
      morality: {base: 12}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 13}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 50}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 80}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {masteryLevelBase: 70}}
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
      system: {shortcode: psimentalconflict, masteryLevelBase: 80}
    - model: commons-sohl-skill-spirit
      name: Charm
      system: {shortcode: psicharm, masteryLevelBase: 36}
    - model: commons-sohl-skill-spirit
      name: Disembodiment
      system: {shortcode: psidisembodiment, masteryLevelBase: 36}
    - model: commons-sohl-skill-spirit
      name: Hex
      system: {shortcode: psihex, masteryLevelBase: 34}
    - model: commons-sohl-skill-spirit
      name: Healing
      system: {shortcode: psihealing, masteryLevelBase: 68}
    - model: commons-sohl-skill-spirit
      name: Medium
      system: {shortcode: psimedium, masteryLevelBase: 51}
    - model: commons-sohl-skill-spirit
      name: Mental Bolt
      system: {shortcode: psimentalbolt, masteryLevelBase: 51}
    - model: commons-sohl-skill-spirit
      name: Negation
      system: {shortcode: psinegation, masteryLevelBase: 34}
    - model: commons-sohl-skill-spirit
      name: Pyrokinesis
      system: {shortcode: psipyrokinesis, masteryLevelBase: 38}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 83}
    - model: commons-sohl-skill-lang
      name: "Language: Scripts: Lakise"
      system: {shortcode: langscriptslakise, masteryLevelBase: 82}
    - {model: commons-sohl-skill-slng, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-mysticalability-alch, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-mtlc, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-timb, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-wood, system: {masteryLevelBase: 64}}
    - {name: "Save-K'nor", type: affiliation, system: {shortcode: saveknor, subType: divine}}
    - name: "Save-K'nor"
      type: skill
      system:
        subType: mystical
        shortcode: saveknor
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 24
    - {name: Jmorvi, type: affiliation, system: {shortcode: jmorvi, subType: arcane}}
    - name: Jmorvi
      type: skill
      system:
        subType: mystical
        shortcode: jmorvi
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 51
    - {name: Lyahvi, type: affiliation, system: {shortcode: lyahvi, subType: arcane}}
    - name: Lyahvi
      type: skill
      system:
        subType: mystical
        shortcode: lyahvi
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 51
    - {name: Neutral, type: affiliation, system: {shortcode: neutral, subType: arcane}}
    - name: Neutral
      type: skill
      system:
        subType: mystical
        shortcode: neutral
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 68
    - {name: Peleahn, type: affiliation, system: {shortcode: peleahn, subType: arcane}}
    - name: Peleahn
      type: skill
      system:
        subType: mystical
        shortcode: peleahn
        skillBaseFormula: "sb(attr.aur, attr.rea)"
        masteryLevelBase: 100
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
**Apparent Age**: Late Thirties
**Culture**: Feudal
**Social Class**: Guildsman
**Height**: 5 ft 4 in
**Frame**: Medium
**Weight**: 137 lb
**Appearance**: Attractive
**Hair Colour**: Brown
**Eye Colour**: Hazel
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Charcoaler
**Apparent Wealth**: Moderate
**Weapons**: None
**Armor**: None
**Companions**: Arrilion, Danin, Gaerin, Khâl, and Silan
**Other obvious features**: None
**Notes**:

# Dossier {#dossier}

**Title**: FFF 702Z Peleahn Mage
**Birthday**: 15 Agrazhar (Nad)
**Appearance**: Age 38, 5’4”, 137 lb, medium frame (size 6), attractive appearance, medium complexion, brown hair, hazel eyes
**Medical/Psyche**: Sex mania (foot fetish) [Mild]/75
**Size**: 6
**Languages**: Hârnic 13/83 Scripts: Lakise 12/82
**Religion**: Ritual: Save-K’nor 12/24; Piety: 26
**Convocations**: Jmorvi 17/51, Lyahvi 17/51, Neutral 17/68, Peleahn 18/100 (5 stars).
**Spells**: Peleahn: all, Neutral: all, Jmorvi: any up to level III, Lyahvi: Any up to level III.
**Psionics**: Charm 18/36, Disembodiment 18/36, Hex 17/34, Healing 17/68, Medium 17/51, Mental Bolt 17/51, Negation 17/34, Pyrokinesis 18/38
**Armor**: Cloth tunic, surcoat, leggings, and hooded robe (+1/[E2]); Leather calf boots (+4/[E4]); Hiri-Delyn* (vest) [18]. Taburi (2), dagger, and sling.
**Other Equipment**: Badge of office (white hand on a field of white), hooded robe of white linen (Cape of Turentan), white surcoat (Artifact of Anasiron [36 ELs]), white leather calf boots (Boots of Turentan), white crystal visor, Periapt of Essential Wizardry [30], Turentan Cakes [10], Focus (24), Silken Boots of Juraya [10], Orbs of Sislana (smoke) [6], Chandela’s Bowl [10], Eye of Xaral-Akyr [100].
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

Shenava (master) Shek Pvar Peleahn/White Hand. Journeyman Charcoaler.

Korbin was raised in a Peonian orphanage but found the austere lifestyle both
difficult and confining. He began to act out at an early age. More disturbing to
the priestesses were the frequency and destructive nature of the psionic
episodes that occurred around him. The abbess soon decided that an
apprenticeship for Korbin in the Guild of Arcane Lore would benefit him and the
other residents of the temple orphanage.

Korbin was recruited into the White Hand after he disrupted a Morgathian cult
and morvrin colony in the kingdom of Chybisa.

Korbin almost always has a flame source at hand; while his hands are black with
smoke and ash, he seems to never suffer from burns.

## Adventure Hooks

Bad Habit to Break: Korbin must escort an attractive young Peonian priestess
(with beautiful, delicate feet) out of Rethem to safety in Kanday. The priestess
is already questioning her vows. Can Korbin complete his mission or will he
succumb to temptation.

Spittin’ Image: While visiting a castle, Korbin notices a painting of a nobleman
whose facial features are strikingly similar to his own. Is there noble blood in
Korbin’s veins?

## Credits

This character is taken from "Friends, Foes, and Followers, The Men in White" on
Lythia.com (Author: Patrick McDonald; Editor: Brent Bailey; Artist: Richard
Luschek; Art Sponsor: Patrick McDonald), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgment: To my good friend, Kerry Mould, HârnCon supporter
prolific Hârn writer, who bears a distinct similarity in appearance to this
character.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 80 is the mean of the HM3 weapon skills Dagger 80.
- Mental Conflict (HM3 psionic, ML 80) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Charm (HM3 psionic, ML 36) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Disembodiment (HM3 psionic, ML 36) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Hex (HM3 psionic, ML 34) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Healing (HM3 psionic, ML 68) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Medium (HM3 psionic, ML 51) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Mental Bolt (HM3 psionic, ML 51) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Negation (HM3 psionic, ML 34) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Pyrokinesis (HM3 psionic, ML 38) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Ritual Save-K'nor 24 as a mystical skill, beside the Save-K'nor affiliation.
  Piety 26 has no SoHL counterpart.
- Convocation Jmorvi 51 as a mystical skill, beside the Jmorvi affiliation.
- Convocation Lyahvi 51 as a mystical skill, beside the Lyahvi affiliation.
- Convocation Neutral 68 as a mystical skill, beside the Neutral affiliation.
- Convocation Peleahn 100 as a mystical skill, beside the Peleahn affiliation.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 52 as
  Discourse; Woodcraft 64 as Woodworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 70, Oratory
  36, Unarmed 70.
- HM3 gear with no SoHL counterpart, left off the sheet: Hiri-Delyn* [18], Badge
  of office, White crystal visor, Periapt of Essential Wizardry [30], Turentan
  Cakes [10], Focus, Silken Boots of Juraya [10], Orbs of Sislana [6],
  Chandela’s Bowl [10], Eye of Xaral-Akyr [100], Cloth tunic, White surcoat,
  Cloth leggings, Hooded robe of white linen, White leather calf boots, Khuzan
  crowns.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
