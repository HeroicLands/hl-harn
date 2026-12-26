---
shortcode: bredokorde
name: {full: Bredok Orde}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [warrior]
  gender: male
  species: humanflk
  age: 18
  born: 700.35
  height: '6'' 0"'
  weight: 170 lbs
  frame: medium
  appearance:
    eye_color: brown
    hair_color: blonde
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [halea, agrik]}
  packFolder: fffnobles
  occupation: Squire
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 68, skillBase: {value: 17}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: dancing, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 44, skillBase: {value: 11}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 28, skillBase: {value: 14}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: halea
      type: skill
      system: {masteryLevel: 14, skillBase: {value: 14}, ritual: {piety: 0}}
    - shortcode: agrik
      type: skill
      system: {masteryLevel: 14, skillBase: {value: 14}, ritual: {piety: 17}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 68, skillBase: {value: 17}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - shortcode: axe
      type: skill
      name: Hand (Axe)
      system: {masteryLevel: 64, skillBase: {value: 16}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - shortcode: polearm
      type: skill
      name: Lance (Polearm)
      system: {masteryLevel: 85, skillBase: {value: 17}}
    - shortcode: shield
      type: skill
      name: Kite (Shield)
      system: {masteryLevel: 85, skillBase: {value: 17}}
    - shortcode: sword
      type: skill
      name: Broad (Sword)
      system: {masteryLevel: 64, skillBase: {value: 16}}
    - shortcode: animalcraft
      type: skill
      name: Horses (Animalcraft)
      system: {masteryLevel: 80, skillBase: {value: 13}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 13, skillBase: {value: 13}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 26, skillBase: {value: 13}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 51, skillBase: {value: 17}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 30, skillBase: {value: 15}}}
    - {shortcode: CRobe, type: armorgear, system: {isEquipped: false}}
    - {shortcode: CLeg, type: armorgear, system: {isEquipped: false}}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: LtGntl, type: armorgear}
    - {shortcode: BrdSwd, type: weapongear, system: {assocSkill: "Broad (Sword)"}}
    - {shortcode: Dgr, type: weapongear}
    - {shortcode: QCwl, type: armorgear}
    - {shortcode: QGmb, type: armorgear}
    - {shortcode: QLeg, type: armorgear}
    - {shortcode: MByr, type: armorgear}
    - {shortcode: PlHHelm, type: armorgear}
    - {shortcode: HAxe, type: weapongear, system: {assocSkill: "Hand (Axe)", isEquipped: false}}
    - shortcode: JPole
      type: weapongear
      system:
        assocSkill: "Lance (Polearm)"
        isEquipped: false
        weaponQuality: 11
        blunt: 4
        piercing: 8
    - shortcode: KiSh
      type: weapongear
      system: {assocSkill: "Kite (Shield)", isEquipped: false, piercing: -1}
    - {shortcode: pence, type: miscgear, system: {quantity: 50}}
    - {shortcode: beltpouchl3, type: containergear}
  system:
    species: human
    sunsign: aralius/ulandus
    move: {base: 13}
    abilities:
      strength: {base: 16}
      stamina: {base: 11}
      dexterity: {base: 16}
      agility: {base: 13}
      intelligence: {base: 13}
      aura: {base: 15}
      will: {base: 12}
      eyesight: {base: 11}
      hearing: {base: 12}
      smell: {base: 11}
      voice: {base: 14}
      comeliness: {base: 16}
      morality: {base: 7}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 16}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 16}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 16}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 15}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 15}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 7}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 14}}
    - {model: sohl-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 44}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 68}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {masteryLevelBase: 52}}
    - {model: sohl-sohl-skill-dnce, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 39}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 60}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 39}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 71}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 65}}
    - {model: sohl-sohl-skill-pysn, system: {masteryLevelBase: 26}}
    - {model: sohl-sohl-skill-ridg, system: {masteryLevelBase: 70}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 39}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-srvl, system: {masteryLevelBase: 51}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 56}}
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
      system: {shortcode: langharnic, masteryLevelBase: 83}
    - model: sohl-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 83}
    - model: sohl-sohl-skill-anmcft
      name: Horses (Animalcraft)
      system: {shortcode: anmcfthorsesanimalcraft, masteryLevelBase: 80}
    - {model: sohl-sohl-skill-hrld, system: {masteryLevelBase: 13}}
    - {model: sohl-sohl-skill-wpnc, system: {masteryLevelBase: 30}}
    - {model: sohl-sohl-armorgear-crobe}
    - {model: sohl-sohl-armorgear-cleg}
    - {model: sohl-sohl-armorgear-ltcboot}
    - {model: sohl-sohl-weapongear-brdswd}
    - {model: sohl-sohl-weapongear-dgr}
    - {model: sohl-sohl-armorgear-qcwl}
    - {model: sohl-sohl-armorgear-gtnc}
    - {model: sohl-sohl-armorgear-qtrsr}
    - {model: sohl-sohl-armorgear-mbyr}
    - {model: sohl-sohl-armorgear-plhhelm}
    - {model: sohl-sohl-weapongear-haxe}
    - {model: sohl-sohl-weapongear-jpole}
    - {model: sohl-sohl-weapongear-kish}
    - {model: sohl-sohl-miscgear-pence, system: {quantity: 50}}
    - {model: sohl-sohl-containergear-beltpouchl3}
    - {name: Halea, type: affiliation, system: {shortcode: halea, subType: divine}}
    - name: Halea
      type: skill
      system:
        subType: mystical
        shortcode: halea
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 14
    - {name: Agrik, type: affiliation, system: {shortcode: agrik, subType: divine}}
    - name: Agrik
      type: skill
      system:
        subType: mystical
        shortcode: agrik
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 14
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
**Apparent Age**: About twenty
**Culture**: Imperial
**Social Class**: Noble
**Height**: 6 ft 0 in
**Frame**: Medium
**Weight**: 170 lbs
**Appearance**: Handsome
**Hair Colour**: Blonde
**Eye Colour**: Brown
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Squire
**Apparent Wealth**: Wealthy
**Weapons**: Sword, dagger
**Armour**: None worn
**Companions**: Knight
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 504-3 Squire
**Birthday**: 5 Peonu 700 (Aralius / Ulandus)
**Appearance**: Age 18, height 6’ 0”, medium frame, weight 170 lbs, size 7, handsome appearance, medium complexion, blonde hair, brown eyes
**Medical/Psyche**: Color blind (reduced eyesight from 14 to 11), bi-sexual
**Size**: 7
**Languages**: Hârnic 13/83
**Scripts**: Lakise 13/83
**Religion**: Ritual: Halea 14/14, Agrik 14/14; Piety: 0/17
**Armor**: High quality cloth robe and leggings, leather calf boots and gauntlets; broadsword and dagger. Carried on his master’s warhorse: Quilt cowl, gambeson and leggings, mail byrne, plate ½ helm, handaxe, jousting pole, kite shield
**Other Equipment**: None
**Valuables**: 50d in silver in his belt pouch.
**Notes**: He rides an average palfrey named Gyn. He leads his master’s powerful (and very expensive) gray Reksyni charger named Shamsi. Shamsi is only used for jousting. The warhorse carries Bredok and his master’s weapons and armor when they are travelling.

## Biography

A minor branch of Clan Orde, Bredok’s family holds only a single manor. His
father, a staunch Agrikan, always treated him more harshly than his three older
brothers. Discipline was strict and punishments brutal. Bredok was often forced
to fight his brothers just to earn his dinner. He grew up hating his father with
a passion.

One day, Bredok’s father took him to Agrikan temple in Coranan. “Today, the
Cohorts of Gashang are selecting new pages. It is trial by combat. If you win,
you will have a place here. If you lose, you are no son of mine. Don’t come
back.” Grim but determined, the seven year old turned and entered the temple
alone. The fights were vicious, but he drew first blood on all four opponents.
This drew the attention of Sir Jellic Betts, chapter commander, who decided to
take Bretok to be his own page. The veteran knight demanded instant and absolute
obedience, but the boy proved loyal and a quick study. He learned to anticipate
Sir Jellic’s every need and was an enthusiastic participant in several depraved
"rituals."

In 714 TR, one of his master’s friends, Sir Horik Jeredosta, got into serious
political trouble and was to be sent into exile. Not wanting his friend to
travel alone (and wanting to keep tabs on a future asset), Sir Jellic promoted
Bredok to squire and assign him to accompany Sir Horik. Over the past six years,
Bredok has continued his training under Sir Horik’s capable, and deadly,
tutelage.

The pair has been on the road for four years, posing as a Halean knight and his
squire. They have travelled extensively throughout the west of Hârn,
participating in almost every major and minor tournament, some several times.
Bredok lacks his master’s skill in intrigue and subterfuge, and he knows it, so
he says very little and tries to blend into the background like a good squire.
Very handsome, he does have considerable success with the ladies (and the
occasional young man) and this has been quite helpful in gathering additional
intelligence for his master.

## Adventure Hooks

Unwanted Suitor. A PC is interested in a young lady and intends to woo her.
After the feast, she disappears with a foreign squire, returning an hour later
flushed, dishevelled and totally uninterested in the PC. Any action against the
squire may draw his master into the fray.

Seeking Service. Bredok’s master was killed in a joust. The winner claimed his
horses, weapons, armour and treasure, leaving the squire penniless and far from
home. Bredok is looking for short-term employment to put food on the table, with
a long-term goal of returning to Coranan. New employers might be shocked when it
is revealed he is a member of the Cohorts of Gashang.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 14" on
Lythia.com (Author & Layout: Kerry Mould; Artist: Richard Luschek; Art Sponsor:
Rob Barnes), and is "fanon", a derivative work of copyrighted material by
Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 71 is the mean of the HM3 weapon skills Hand (Axe) 64, Dagger 56, Lance
  (Polearm) 85, Kite (Shield) 85, Broad (Sword) 64.
- Ritual Halea 14 as a mystical skill, beside the Halea affiliation. Piety 0 has
  no SoHL counterpart.
- Ritual Agrik 14 as a mystical skill, beside the Agrik affiliation. Piety 17
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 39 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 65, Oratory
  28, Unarmed 68, Foraging 45.
- HM3 gear with no SoHL counterpart, left off the sheet: Leather Gauntlets.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
