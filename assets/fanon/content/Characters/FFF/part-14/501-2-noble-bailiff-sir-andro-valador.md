---
shortcode: sirandrovalador
name: {full: Sir Andro Valador}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [courtier]
  gender: male
  species: humanflk
  age: 33
  born: 687.254
  height: '5'' 11"'
  weight: 165 lbs
  frame: heavy
  appearance:
    eye_color: brown
    hair_color: brown
    skin_color: dark
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [larani]}
  packFolder: fffnobles
  occupation: Noble Bailiff
  items:
    - {key: crobe, model: commons-note-armorgear-crobe, hm3: {system: {isEquipped: false}}}
    - {key: cleg, model: commons-note-armorgear-cleg, hm3: {system: {isEquipped: false}}}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot, hm3: {system: {isEquipped: false}}}
    - {key: rhgntl, model: commons-note-armorgear-rhgntl, hm3: {system: {isEquipped: false}}}
    - key: brdswd
      model: commons-note-weapongear-brdswd
      hm3: {system: {assocSkill: "Broad (Sword)"}}
    - {key: dgr, model: commons-note-weapongear-dgr}
    - {key: qcwl, model: commons-note-armorgear-qcwl}
    - {key: gcoat, model: commons-note-armorgear-gcoat}
    - {key: qtrsr, model: commons-note-armorgear-qtrsr}
    - {key: mcwl, model: commons-note-armorgear-mcwl}
    - {key: mhbk, model: commons-note-armorgear-mhbk}
    - {key: mleg, model: commons-note-armorgear-mleg}
    - {key: mmtn, model: commons-note-armorgear-mmtn}
    - {key: plgthlm, model: commons-note-armorgear-plgthlm}
    - key: haxe
      model: commons-note-weapongear-haxe
      hm3: {system: {assocSkill: "Hand (Axe)", isEquipped: false}}
    - key: lnc
      model: commons-note-weapongear-lnc
      hm3: {system: {assocSkill: "Lance (Polearm)", isEquipped: false}}
    - key: knsh
      model: commons-note-weapongear-knsh
      hm3:
        system:
          assocSkill: "Knight (Shield)"
          isEquipped: false
          weaponQuality: 14
          blunt: 3
          piercing: -1
    - {key: gldcrwn, model: commons-note-miscgear-gldcrwn, data: {quantity: 5}}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 196}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 52, skillBase: {value: 12}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 68, skillBase: {value: 13}}}
    - {shortcode: dancing, type: skill, system: {masteryLevel: 44, skillBase: {value: 12}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 57, skillBase: {value: 12}}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 81, skillBase: {value: 13}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 46, skillBase: {value: 15}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 53, skillBase: {value: 12}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 56, skillBase: {value: 13}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 40, skillBase: {value: 13}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 35, skillBase: {value: 13}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 51, skillBase: {value: 16}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 43, skillBase: {value: 13}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 86, skillBase: {value: 16}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 84, skillBase: {value: 14}}
    - shortcode: larani
      type: skill
      system: {masteryLevel: 15, skillBase: {value: 15}, ritual: {piety: 11}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 92, skillBase: {value: 15}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 49, skillBase: {value: 12}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 67, skillBase: {value: 12}}}
    - shortcode: axe
      type: skill
      name: Hand (Axe)
      system: {masteryLevel: 62, skillBase: {value: 12}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 59, skillBase: {value: 11}}}
    - shortcode: polearm
      type: skill
      name: Lance (Polearm)
      system: {masteryLevel: 73, skillBase: {value: 12}}
    - shortcode: shield
      type: skill
      name: Knight (Shield)
      system: {masteryLevel: 73, skillBase: {value: 11}}
    - shortcode: sword
      type: skill
      name: Broad (Sword)
      system: {masteryLevel: 64, skillBase: {value: 11}}
    - {shortcode: agriculture, type: skill, system: {masteryLevel: 30, skillBase: {value: 13}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 54, skillBase: {value: 12}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 73, skillBase: {value: 14}}}
    - {shortcode: law, type: skill, system: {masteryLevel: 71, skillBase: {value: 16}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 32, skillBase: {value: 14}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 55, skillBase: {value: 12}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 32, skillBase: {value: 13}}}
  system:
    species: human
    sunsign: tai
    move: {base: 12}
    abilities:
      strength: {base: 13}
      stamina: {base: 11}
      dexterity: {base: 10}
      agility: {base: 12}
      intelligence: {base: 14}
      aura: {base: 7}
      will: {base: 16}
      eyesight: {base: 14}
      hearing: {base: 12}
      smell: {base: 12}
      voice: {base: 14}
      comeliness: {base: 10}
      morality: {base: 10}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 14}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 51}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 92}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 57}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 67}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-ridg, system: {masteryLevelBase: 81}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 43}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 46}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 55}}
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
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 86}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 84}
    - {model: commons-sohl-skill-agri, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 73}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 71}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-armorgear-gtnc}
    - {model: commons-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Larani, type: affiliation, system: {shortcode: larani, subType: divine}}
    - name: Larani
      type: skill
      system:
        subType: mystical
        shortcode: larani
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
**Apparent Age**: Mid thirties
**Culture**: Feudal
**Social Class**: Noble
**Height**: 5 ft 11 in
**Frame**: Medium
**Weight**: 165 lbs
**Appearance**: Average
**Hair Colour**: Brown
**Eye Colour**: Brown
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Knight
**Apparent Wealth**: Wealthy
**Weapons**: Sword, dagger
**Armor**: None worn
**Companions**: Wife, squire & several servants
**Other obvious features**: Moustache & goatee

# Dossier {#dossier}

**Title**: FFF 501-2 Noble Bailiff
**Birthday**: 14 Savor 687 (Tai)
**Appearance**: Age 33, height 5’ 11”, heavy frame, weight 165 lbs, size 6, average appearance, dark complexion, brown hair, brown eyes
**Medical/Psyche**: None
**Size**: 6
**Languages**: Hârnic 16/86
**Scripts**: Lakise 14/84
**Religion**: Ritual: Larani 15/15; Piety: 11
**Armor**: High quality cloth robe and leggings, leather calf boots and gauntlets; broadsword and dagger. Packed in a chest: Quilt cowl, gambeson and leggings, mail cowl, hauberk, leggings and mittens, great helm, handaxe. In the wagon: lance and knight shield
**Other Equipment**: None
**Valuables**: £5 in gold, 196d in silver in a money pouch
**Notes**: Sir Andro rides an expensive all white Lankum palfrey named Talyn; he rarely jousts and does not travel with his own warhorse. His squire, Rhys Drelican, youngest brother of Sir Kobar (commander of the Wyvern Guard), normally travels with him.

## Biography

Sir Andro Valador can trace his family tree back through fourteen generations of
nobility, to the Restoration in 406TR. His father, Sir Taral, remarried after
his first wife died; Sir Andro is the product of his second marriage. Lady
Ialny, wife of the Earl of Vemion, is his eldest half-sister; Sir Kaery,
clanhead and Lord of Zutlin Manor, is his eldest half-brother. Because he was
born to his father’s second wife, he has always felt insecure about his rank and
status. Sir Andro is quick to take offence to any perceived slight to his
mother, clan or honour.

In 708TR, Sir Andro married Lady Milycia. She was attractive, both physically
and for her noble lineage; she is the youngest sister of Sir Eris Karondal, Lord
of Hetheron manor and Sheriff of Balimshire. They have a son, Tellas, 10, and
two daughters, Henda, 8, and Perla, 7. Lady Milycia is as haughty and entitled
as Sir Andro; she relentlessly bullies her servants and patronizes lower ranking
nobles.

As a wedding gift, and to ensure his wife’s half-brother’s family would be well
provided for, the Earl appointed Sir Andro bailiff of Wynlis Manor, a large,
3000-acre manor in 3 ½ leagues southeast of Minarsas. Although Sir Andro is
somewhat younger than the Earl, they have much in common. He is a frequent and
welcome visitor to the castle and Sir Declaen’s close confidant.

In 717TR, the office of the constable of Zoben Keep became vacant. Sir Andro
assumed that he, the earl's most trusted friend and loyal liegeman, was the
obvious choice for the lucrative, powerful, and prestigious appointment.
Instead, the earl tossed the position, like a bone, to some jumped-up yeoman
without an ounce of noble blood. Sir Andro held his tongue, continuing to feign
loyalty and friendship, shrugging off his ambitions and claiming the office
would have been too much of a bother. Secretly, he nurses a deep, burning hatred
for earl. He bides his time, waiting for the opportune moment to exact his
revenge.

## Adventure Hooks

Arrogant Guest. At an important feast, a well-dressed knight arrives late and is
seated next to the PCs. He objects to the Chamberlain. “Do you know who I am?”
Unfortunately, all the other seats are taken. Sir Andro sulks and begins to
drink heavily. The drunker he gets, the more condescending and insulting he is
to the PCs.

Dangerous Patron. Sir Andro is powerful man with plenty of coin. He is looking
for hirelings he can trust to carry out some special tasks…discretely. At first,
the tasks are routine and pay well. Gradually, they become more and more morally
questionable. When Sir Andro has enough evidence to blackmail them into
submission, he draws them into his plot to kill and replace the earl.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 14" on
Lythia.com (Author & Layout: Kerry Mould; Artist: Richard Luschek; Art Sponsor:
Rob Barnes), and is "fanon", a derivative work of copyrighted material by
Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgement: This character is drawn from the personal campaign of
Rob Barnes and was previously partially detailed in CGI’s Minarsas article
(#5634) and HWG’s The Earl’s Progress adventure campaign (available for download
from Lythia.com). Used with permission.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 66 is the mean of the HM3 weapon skills Hand (Axe) 62, Dagger 59, Lance
  (Polearm) 73, Knight (Shield) 73, Broad (Sword) 64.
- Ritual Larani 15 as a mystical skill, beside the Larani affiliation. Piety 11
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 51 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 68, Oratory
  35, Unarmed 49, Foraging 54.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Leather Gauntlets.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
