---
shortcode: svendgormson
name: {full: Svend Gormson}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [skirmisher]
  gender: male
  species: humanflk
  age: 18
  born: 701.303
  height: '5'' 9"'
  weight: 157 lbs
  frame: medium
  appearance:
    eye_color: green
    hair_color: red
    skin_color: light
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [sarajin]}
  packFolder: fffmilitary
  affiliations: {fffwulfricsraiders: {rank: 1}}
  occupation: Viking Clansman (MF)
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 57, skillBase: {value: 14}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 67, skillBase: {value: 13}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 59, skillBase: {value: 14}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 41, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 61, skillBase: {value: 15}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 55, skillBase: {value: 13}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 38, skillBase: {value: 12}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 23, skillBase: {value: 11}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 37, skillBase: {value: 12}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 39, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Ivinian"
      system: {masteryLevel: 73, skillBase: {value: 11}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {shortcode: languageharnic, masteryLevel: 46, skillBase: {value: 11}}
    - shortcode: sarajin
      type: skill
      system: {masteryLevel: 13, skillBase: {value: 11}, ritual: {piety: 13}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 69, skillBase: {value: 13}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 65, skillBase: {value: 16}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 71, skillBase: {value: 14}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 57, skillBase: {value: 14}}}
    - shortcode: axe
      type: skill
      name: Battleaxe (Axe)
      system: {shortcode: battleaxeaxe, masteryLevel: 72, skillBase: {value: 14}}
    - shortcode: axe
      type: skill
      name: Shorkana (Axe)
      system: {shortcode: shorkanaaxe, masteryLevel: 62, skillBase: {value: 14}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 64, skillBase: {value: 15}}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 52, skillBase: {value: 15}}}
    - shortcode: shield
      type: skill
      name: Roundshield (Shield)
      system: {shortcode: roundshieldshield, masteryLevel: 64, skillBase: {value: 15}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 58, skillBase: {value: 14}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 50, skillBase: {value: 12}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 35, skillBase: {value: 16}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 36, skillBase: {value: 16}}}
    - {shortcode: piloting, type: skill, system: {masteryLevel: 32, skillBase: {value: 15}}}
    - {shortcode: seamanship, type: skill, system: {masteryLevel: 49, skillBase: {value: 15}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 56, skillBase: {value: 13}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 29, skillBase: {value: 14}}}
    - {shortcode: CTunic, type: armorgear}
    - {shortcode: CLeg, type: armorgear}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: SHaub, type: armorgear}
    - {shortcode: Pl34Hlm, type: armorgear}
    - {shortcode: BAxe, type: weapongear, system: {piercing: -1, assocSkill: "Battleaxe (Axe)"}}
    - {shortcode: Shrkna, type: weapongear, system: {quantity: 2, assocSkill: "Shorkana (Axe)"}}
    - {shortcode: ShrtSwd, type: weapongear}
    - {shortcode: Dgr, type: weapongear}
    - name: Cloth Cloak
      type: armorgear
      system:
        material: Cloth
        locations: [Upper Arm, Shoulder, Thorax, Abdomen, Hip]
        protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
        isEquipped: false
    - {shortcode: LiteBdrl, type: miscgear}
    - {shortcode: pence, type: miscgear, system: {quantity: 36}}
    - {shortcode: pursebuckram, type: containergear, name: Coin purse}
    - shortcode: RndSh
      type: weapongear
      system: {piercing: -1, assocSkill: "Roundshield (Shield)"}
    - {shortcode: ShrkThr, type: missilegear}
  system:
    species: human
    sunsign: masara-skorus cusp
    move: {base: 14}
    abilities:
      strength: {base: 13}
      stamina: {base: 14}
      dexterity: {base: 15}
      agility: {base: 14}
      intelligence: {base: 10}
      aura: {base: 10}
      will: {base: 13}
      eyesight: {base: 16}
      hearing: {base: 12}
      smell: {base: 10}
      voice: {base: 11}
      comeliness: {base: 11}
      morality: {base: 10}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 15}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 11}}
    - {model: sohl-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 55}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 57}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 37}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 69}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 38}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 59}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 61}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 71}}
    - {model: sohl-sohl-skill-pysn, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 39}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 41}}
    - {model: sohl-sohl-skill-srvl, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 61}}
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
      name: "Language: Ivinian"
      system: {shortcode: langivinian, masteryLevelBase: 73}
    - model: sohl-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 46}
    - {model: sohl-sohl-skill-hrld, system: {masteryLevelBase: 35}}
    - {model: sohl-sohl-skill-pilt, system: {masteryLevelBase: 32}}
    - {model: sohl-sohl-skill-smsh, system: {masteryLevelBase: 49}}
    - {model: sohl-sohl-skill-wpnc, system: {masteryLevelBase: 29}}
    - {model: sohl-sohl-armorgear-ctunic}
    - {model: sohl-sohl-armorgear-cleg}
    - {model: sohl-sohl-armorgear-ltcboot}
    - {model: sohl-sohl-armorgear-shaub}
    - {model: sohl-sohl-armorgear-pl34hlm}
    - {model: sohl-sohl-weapongear-baxe}
    - {model: sohl-sohl-weapongear-shrtswd}
    - {model: sohl-sohl-weapongear-dgr}
    - {model: sohl-sohl-miscgear-litebdrl}
    - {model: sohl-sohl-miscgear-pence, system: {quantity: 36}}
    - {model: sohl-sohl-containergear-pouchbuckram, name: Coin purse}
    - {model: sohl-sohl-weapongear-rndsh}
    - {name: Sarajin, type: affiliation, system: {shortcode: sarajin, subType: divine}}
    - name: Sarajin
      type: skill
      system:
        subType: mystical
        shortcode: sarajin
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
**Sex**: Male
**Apparent Age**: Young Adult
**Culture**: Viking
**Social Class**: Freeman (unguilded)
**Height**: 5 ft 9 in
**Frame**: Medium
**Weight**: 157 lb
**Appearance**: Average
**Hair Colour**: Red
**Eye Colour**: Green
**Voice**: Average
**Obvious Medical Traits**: None
**Apparent Occupation**: Viking Clansman
**Apparent Wealth**: Some
**Weapons**: Battleaxe, dagger
**Armour**: Scale hauberk
**Companions**: Wulfric's Raiders
**Other obvious features**: Clean shaven

# Dossier {#dossier}

**Title**: FFF 124-3 Viking Clansman
**Birthday**: 3 Navek 701 (Masara-Skorus cusp)
**Appearance**: Age 18, height 5’ 9”, Medium frame, weight 157 lb, Average appearance, Light complexion, Red hair, Green eyes
**Medical/Psyche**: None
**Size**: 6
**Languages**: Ivinian 11/73, Hârnic 11/46
**Religion**: Ritual: Sarajin 11/13; Piety: 13
**Armor**: Cloth tunic and leggings, leather calf boots, scale hauberk (size 7), plate 3/4 helm; battleaxe, two shorkana, shortsword, and dagger
**Other Equipment**: wool travel cloak, bedroll
**Valuables**: 36d in silver in a money pouch
**Notes**:

## Biography

Viking Clansman (MF)

Arne Gormson was a huscarl from Menglana; he travelled to Keiren in Orbaal to
fight for Clan Galbart, bringing his little brother Svend with him. Their father
had died and mother remarried, so Svend would have been alone. When there was no
action in Keiren, Arne carried on further to Golotha. There, he joined up with a
local Ivinian mercenary company named Thorfinn's Marines. Young Svend became the
company's unofficial mascot.

When Wulfric, the second-in-command announced he was starting his own company
and heading upriver, Arne and Svend joined him. During the fighting, Svend
mostly stayed with the pilot, Vige [FFF 325-4], a fellow Menglanan. In their off
hours, Arne trained Svend to be a warrior. For three years, they took mercenary
contracts along the Thard River. Svend worked as a sentry and general deckhand.

Six months ago, Wulfric's enemies lured the company to Ormaune Manor in Cohorts
of Gashang territory. Arne joined the other members of Wulfric's Raiders and
went ashore. It was an ambush. The others saw Arne fall, presumed dead. Svend
screamed in anguish as they were forced to cast off without him, leaving Svend
an orphan in a foreign land.

Vige has stepped up and looks out for the kid. One of the other huscarls,
Troels, made it back but died a few hours later. Wulfric gave Svend his scale
hauberk and battleaxe. The armour is big on him but he is pretty good with the
axe. He still has a lot to prove. Of all the remaining members of Wulfric's
Raiders, his hatred for Thorfinn is second only to Wulfric's. If he survives the
next few years, Svend will be a formidable warrior.

## Adventure Hooks

Word From Home. A new immigrant from Menglana brings word, Svend's mother is
ill. She has asked to see Arne and Svend one more time. Svend is looking for a
ship and crew heading in that direction. He has sold Arne's scale hauberk for
the money to pay for passage.

Arne Is Alive! Thorfinn has sent proof that Arne not only survived the ambush at
Ormaune Manor, but he has recovered. Svend is looking for skilled warriors to
help him rescue his brother. He doesn't have much money, but he promises whoever
helps him will be able to loot Thorfinn's business.

(Young) Mercenary For Hire. For whatever reason, Svend has left Wulfric's
Raiders. He is looking urgently for work as he only has enough coin to last him
a tenday or so. He actually has more experience than his age implies. Svend will
work for cheap and be very loyal to anyone who shows him kindness. He is alone
in the world.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 22" on
Lythia.com (Writers: Rob Barnes Kerry Mould; Artist: Richard Luschek; Layout:
Kerry Mould; Art Sponsor: Anders Bersten), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgement: This illustration appears courtesy of Anders Bersten.
It is based on Robert Pedersen, who bears no similarity, except in appearance,
to this NPC.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 61 is the mean of the HM3 weapon skills Axe 57, Battleaxe (Axe) 72,
  Shorkana (Axe) 62, Dagger 64, Shield 52, Roundshield (Shield) 64, Sword 58.
- Ritual Sarajin 13 as a mystical skill, beside the Sarajin affiliation. Piety
  13 has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 37 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 67, Oratory
  23, Unarmed 65, Foraging 50.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Shorkana, Cloth Cloak,
  Shorkana (thrown).
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
