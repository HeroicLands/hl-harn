---
shortcode: obresofparda
name: {full: Obres of Parda}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [artisan]
  gender: male
  species: humanflk
  age: 20
  born: 700.7
  height: '5'' 10"'
  weight: 176 lbs
  frame: heavy
  appearance:
    eye_color: green
    hair_color: red
    skin_color: fair
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [sarajin]}
  packFolder: fffguilded
  affiliations: {fffbaggagetrain: {rank: 1}}
  occupation: Woodcrafter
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
    - {shortcode: condition, type: skill, system: {masteryLevel: 85, skillBase: {value: 17}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 64, skillBase: {value: 16}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 20, skillBase: {value: 10}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: language
      type: skill
      name: "Language: Orbaalese"
      system: {shortcode: languageorbaalese, masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: sarajin
      type: skill
      system: {masteryLevel: 14, skillBase: {value: 14}, ritual: {piety: 19}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 68, skillBase: {value: 17}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 45, skillBase: {value: 9}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 68, skillBase: {value: 18}}}
    - shortcode: axe
      type: skill
      name: Shorkana (Axe)
      system: {shortcode: shorkanaaxe, masteryLevel: 96, skillBase: {value: 18}}
    - {shortcode: club, type: skill, system: {masteryLevel: 95, skillBase: {value: 19}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 62, skillBase: {value: 16}}}
    - shortcode: dagger
      type: skill
      name: knife (Dagger)
      system: {shortcode: knifedagger, masteryLevel: 84, skillBase: {value: 16}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 70, skillBase: {value: 19}}}
    - shortcode: shield
      type: skill
      name: Roundshield (Shield)
      system: {shortcode: roundshieldshield, masteryLevel: 100, skillBase: {value: 19}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 95, skillBase: {value: 19}}}
    - {shortcode: whip, type: skill, system: {masteryLevel: 80, skillBase: {value: 19}}}
    - {shortcode: animalcraft, type: skill, system: {masteryLevel: 58, skillBase: {value: 13}}}
    - shortcode: animalcraft
      type: skill
      name: Oxcraft (Animalcraft)
      system: {shortcode: oxcraftanimalcraft, masteryLevel: 76, skillBase: {value: 13}}
    - {name: Sealing, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: seamanship, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: woodcraft, type: skill, system: {masteryLevel: 85, skillBase: {value: 17}}}
    - name: Cloth Shirt
      type: armorgear
      system:
        material: Cloth
        locations: [Forearm, Elbow, Upper Arm, Shoulder, Thorax, Abdomen]
        protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    - {shortcode: CLeg, type: armorgear}
    - {shortcode: LShirt, type: armorgear}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: LtShoe, type: armorgear, system: {isEquipped: false}}
    - {shortcode: Clb, type: weapongear, name: Spiked club}
    - {shortcode: Kni, type: weapongear, system: {assocSkill: "knife (Dagger)"}}
    - {shortcode: Shrkna, type: weapongear, system: {assocSkill: "Shorkana (Axe)"}}
    - {shortcode: beltpouchl3, type: containergear}
    - {shortcode: pence, type: miscgear, system: {quantity: 13}}
    - shortcode: RndSh
      type: weapongear
      system: {piercing: -1, assocSkill: "Roundshield (Shield)"}
    - {shortcode: Spr, type: weapongear}
    - {shortcode: Whp, type: weapongear}
    - {shortcode: ShrkThr, type: missilegear}
  system:
    species: human
    sunsign: ulandus
    move: {base: 7}
    abilities:
      strength: {base: 19}
      stamina: {base: 17}
      dexterity: {base: 17}
      agility: {base: 9}
      intelligence: {base: 12}
      aura: {base: 11}
      will: {base: 12}
      eyesight: {base: 13}
      hearing: {base: 13}
      smell: {base: 5}
      voice: {base: 15}
      comeliness: {base: 8}
      morality: {base: 10}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 18}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 17}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 17}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 5}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 8}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 15}}
    - {model: sohl-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 68}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 33}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 55}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 83}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 45}}
    - {model: sohl-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-ridg, system: {masteryLevelBase: 70}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 33}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 33}}
    - {model: sohl-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 64}}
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
    - model: sohl-sohl-skill-lang
      name: "Language: Orbaalese"
      system: {shortcode: langorbaalese, masteryLevelBase: 83}
    - {model: sohl-sohl-skill-anmcft, system: {masteryLevelBase: 58}}
    - model: sohl-sohl-skill-anmcft
      name: Oxcraft (Animalcraft)
      system: {shortcode: anmcftoxcraftanimalcraft, masteryLevelBase: 76}
    - {model: sohl-sohl-skill-smsh, system: {masteryLevelBase: 75}}
    - {model: sohl-sohl-skill-wood, system: {masteryLevelBase: 85}}
    - {model: sohl-sohl-armorgear-cleg}
    - {model: sohl-sohl-armorgear-lshirt}
    - {model: sohl-sohl-armorgear-ltcboot}
    - {model: sohl-sohl-armorgear-ltshoe}
    - {model: sohl-sohl-weapongear-clb, name: Spiked club}
    - {model: sohl-sohl-weapongear-kni}
    - {model: sohl-sohl-containergear-beltpouchl3}
    - {model: sohl-sohl-miscgear-pence, system: {quantity: 13}}
    - {model: sohl-sohl-weapongear-rndsh}
    - {model: sohl-sohl-weapongear-spr}
    - {model: sohl-sohl-weapongear-whp}
    - {name: Sarajin, type: affiliation, system: {shortcode: sarajin, subType: divine}}
    - name: Sarajin
      type: skill
      system:
        subType: mystical
        shortcode: sarajin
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
**Apparent Age**: Adult
**Culture**: Viking
**Social Class**: Freeman
**Height**: 5 ft 10 in
**Frame**: Heavy
**Weight**: 176 lb
**Appearance**: Plain
**Hair Colour**: Red
**Eye Colour**: Green
**Voice**: Pleasant
**Obvious Medical Traits**: Left-handed
**Apparent Occupation**: Woodcrafter
**Apparent Wealth**: Some
**Weapons**: Spiked club, knife, shorkana
**Armour**: None
**Companions**: Baggage Train
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 335-3 Woodcrafter
**Birthday**: 7 Nuzyael 700 (Ulandus)
**Appearance**: Age 20, height 5’ 10”, heavy frame, weight 176 lb, plain appearance, fair complexion, red hair, green eyes
**Medical/Psyche**: Left-handed, no mental disorders
**Size**: 7
**Languages**: Hârnic 13/83, Orbaalese 13/83
**Religion**: Sarajin Ritual: 14/14; Piety: 19
**Armor**: Wool long sleeve shirt,and pants, linen shirt and calf swaddle; Leather shoes; Spiked club, knife and shorkana
**Other Equipment**: Belt pouch
**Valuables**: 13d in silver
**Notes**:

## Biography

Teamster

Obres is the son of an Orbaalese pilot. He was born in Shostim, Rethem. He spent
his youth learning the sea and accompanied his father on whaling and seal hunts
and, when the opportunity presented itself, an occasional coastal raid. He is a
devout Sarajin despite being born and raised in Rethem while employed by the
Company of the Copper Hook. The third child was popular with members of his clan
before his disappearance overboard during a storm. He washed up in Kanday on the
coast of the Peris Moor, near the Rethem border. He got captured by members of
Green Owls, who figured Obres was a spy sent by Rethem. As they were preparing
to hang him, a formation of Copper Hook soldiers intervened and cut him from his
makeshift gallows after defeating the Green Owls.

Obres' woodworking skills led him to take on jobs with the baggage trains and
learn the woodcrafter's trade. He is a very effective warrior and would be a
welcome addition to the ranks of the Copper Hook. However, he is uninterested in
worshipping Agrik instead of Sarajin; he does, however, feel a life debt of
gratitude to the Copper Hook for saving him from the makeshift gallows. He was
saved by T'kelen (Sergeant) Rasczak, whose baggage train he later joined.
Rasczak appreciates his capabilities as a warrior and feats of strength, as he
has as many kills, if not more, than many of the Roughnecks themselves. His
woodworking abilities add to his usefulness; he has been instrumental in keeping
carts mobile. He is content to stay with the Copper Hook baggage train.

Obres is more comfortable with the Roughnecks than the other members of the
baggage train; he is, however, family to the baggage train and sees them the
same way. He watches out for the teamster “Folk the Loud,” the Mute, the cook,
and Dube. He is not particularly interested in bedding either of the camp
followers. Still, he does have his eye on some of the female Roughnecks,
particularly the Fuming Gate Chaplain Agnichari Hesta of Teklen, if he only had
to look at the pretty side of her face, and the Ivinian Laumak Fray
Olvinsdottir.

## Adventure Hooks

Cart crash: The PCs and their caravan have collided with another caravan's cart,
and repairs must be made. They have been informed that there is a strong man
with the knowledge, skills, and strength necessary to complete the repairs
quickly.

Cat calls on the road: A female PC or retinue member is on the receiving end of
an unwelcome verbal advance. She demands her honour be protected. When called to
respond, a huge and muscled man offers his answer. That answer seems to be two
large fists and a will to use them.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 23" on
Lythia.com (Writer: Phil Calkins; Editors: Lauri Tuiskuharju, Joe Adams, Kerry
Mould; Artist: Richard Luschek; Layout: Kerry Mould; Art Sponsor: Phil & Hunter
Calkins), and is "fanon", a derivative work of copyrighted material by Columbia
Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 83 is the mean of the HM3 weapon skills Axe 68, Shorkana (Axe) 96, Club
  95, Dagger 62, knife (Dagger) 84, Shield 70, Roundshield (Shield) 100, Spear
  95, Whip 80.
- Ritual Sarajin 14 as a mystical skill, beside the Sarajin affiliation. Piety
  19 has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 33 as
  Discourse; Woodcraft 85 as Woodworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 85, Oratory
  20, Unarmed 68, Sealing 45.
- Gear carried under its HM3 name on the nearest catalogue item: Spiked club as
  the catalogue's Club.
- HM3 gear with no SoHL counterpart, left off the sheet: Cloth Shirt, Shorkana,
  Shorkana (thrown).
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
