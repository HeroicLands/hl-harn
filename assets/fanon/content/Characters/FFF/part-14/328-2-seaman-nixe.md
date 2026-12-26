---
shortcode: nixe
name: {full: Nixe}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [mariner]
  gender: female
  species: humanflk
  age: 30
  born: 690.351
  height: '5'' 9"'
  weight: 157 lbs
  frame: medium
  appearance:
    eye_color: hazel
    hair_color: brown
    skin_color: dark
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [peoni]}
  packFolder: fffguilded
  occupation: Seaman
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 85, skillBase: {value: 14}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 59, skillBase: {value: 11}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 64, skillBase: {value: 14}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 57, skillBase: {value: 13}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 53, skillBase: {value: 16}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 57, skillBase: {value: 13}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 65, skillBase: {value: 10}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 95, skillBase: {value: 15}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 29, skillBase: {value: 11}}}
    - shortcode: rhetoric
      type: skill
      name: Command (Rhetoric)
      system: {masteryLevel: 80, skillBase: {value: 13}}
    - shortcode: rhetoric
      type: skill
      name: Intimidation (Rhetoric)
      system: {shortcode: intimidationrhetoric, masteryLevel: 78, skillBase: {value: 13}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 63, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 63, skillBase: {value: 13}}
    - shortcode: peoni
      type: skill
      system: {masteryLevel: 14, skillBase: {value: 14}, ritual: {piety: 21}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 81, skillBase: {value: 13}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 99, skillBase: {value: 16}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 79, skillBase: {value: 15}}}
    - {shortcode: club, type: skill, system: {masteryLevel: 82, skillBase: {value: 13}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 75, skillBase: {value: 14}}}
    - {shortcode: agriculture, type: skill, system: {masteryLevel: 38, skillBase: {value: 11}}}
    - shortcode: animalcraft
      type: skill
      name: Sheep (Animalcraft)
      system: {masteryLevel: 14, skillBase: {value: 13}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 49, skillBase: {value: 11}}}
    - {shortcode: fishing, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: piloting, type: skill, system: {masteryLevel: 54, skillBase: {value: 16}}}
    - {shortcode: seamanship, type: skill, system: {masteryLevel: 102, skillBase: {value: 17}}}
    - {shortcode: shipwright, type: skill, system: {masteryLevel: 37, skillBase: {value: 17}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - shortcode: negation
      type: psionic
      name: Negation (F3)
      system: {masteryLevel: 17, skillBase: {value: 17}}
    - shortcode: mentalbolt
      type: psionic
      name: Mental Bolt (F1)
      system: {masteryLevel: 69, skillBase: {value: 16}}
    - shortcode: prescience
      type: psionic
      name: Prescience (F2)
      system: {masteryLevel: 16, skillBase: {value: 16}}
    - shortcode: sensitivity
      type: psionic
      name: Sensitivity (F1)
      system: {masteryLevel: 16, skillBase: {value: 16}}
    - {shortcode: CTunic, type: armorgear}
    - {shortcode: CLeg, type: armorgear}
    - {shortcode: LtCloak, type: armorgear}
    - {shortcode: beltwaist, type: miscgear}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: Clb, type: weapongear, system: {piercing: -1}}
    - {shortcode: Dgr, type: weapongear}
    - {shortcode: Taburi, type: weapongear, system: {quantity: 2}}
    - {shortcode: pence, type: miscgear, system: {quantity: 71}}
    - {shortcode: beltpouchl3, type: containergear}
  system:
    species: human
    sunsign: lado
    move: {base: 15}
    abilities:
      strength: {base: 12}
      stamina: {base: 10}
      dexterity: {base: 15}
      agility: {base: 15}
      intelligence: {base: 14}
      aura: {base: 18}
      will: {base: 12}
      eyesight: {base: 11}
      hearing: {base: 11}
      smell: {base: 9}
      voice: {base: 13}
      comeliness: {base: 6}
      morality: {base: 11}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 15}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 15}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 6}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 18}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 17}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 13}}
    - {model: sohl-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 65}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 85}}
    - {model: sohl-sohl-skill-cmd, name: Intimidation (Rhetoric), system: {masteryLevelBase: 78}}
    - {model: sohl-sohl-skill-cook, system: {masteryLevelBase: 49}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, name: Command (Rhetoric), system: {masteryLevelBase: 80}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 81}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 95}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 64}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 78}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 79}}
    - {model: sohl-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 63}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 57}}
    - {model: sohl-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {masteryLevelBase: 53}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 57}}
    - {model: sohl-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: sohl-sohl-mysticalability-sprt}
    - model: sohl-sohl-skill-spirit
      name: Negation
      system: {shortcode: psinegation, masteryLevelBase: 17}
    - model: sohl-sohl-skill-spirit
      name: Mental Bolt
      system: {shortcode: psimentalbolt, masteryLevelBase: 69}
    - model: sohl-sohl-skill-spirit
      name: Prescience
      system: {shortcode: psiprescience, masteryLevelBase: 16}
    - model: sohl-sohl-skill-spirit
      name: Sensitivity
      system: {shortcode: psisensitivity, masteryLevelBase: 16}
    - model: sohl-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 63}
    - {model: sohl-sohl-skill-agri, system: {masteryLevelBase: 38}}
    - model: sohl-sohl-skill-anmcft
      name: Sheep (Animalcraft)
      system: {shortcode: anmcftsheepanimalcraft, masteryLevelBase: 14}
    - {model: sohl-sohl-skill-fish, system: {masteryLevelBase: 75}}
    - {model: sohl-sohl-skill-pilt, system: {masteryLevelBase: 54}}
    - {model: sohl-sohl-skill-smsh, system: {masteryLevelBase: 102}}
    - {model: sohl-sohl-skill-shpw, system: {masteryLevelBase: 37}}
    - {model: sohl-sohl-armorgear-ctunic}
    - {model: sohl-sohl-armorgear-cleg}
    - {model: sohl-sohl-armorgear-ltcloak}
    - {model: sohl-sohl-miscgear-beltwaist}
    - {model: sohl-sohl-armorgear-ltcboot}
    - {model: sohl-sohl-weapongear-clb}
    - {model: sohl-sohl-weapongear-dgr}
    - {model: sohl-sohl-weapongear-taburi, system: {quantity: 2}}
    - {model: sohl-sohl-miscgear-pence, system: {quantity: 71}}
    - {model: sohl-sohl-containergear-beltpouchl3}
    - {name: Peoni, type: affiliation, system: {shortcode: peoni, subType: divine}}
    - name: Peoni
      type: skill
      system:
        subType: mystical
        shortcode: peoni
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
**Sex**: Female
**Apparent Age**: Late twenties
**Culture**: Imperial
**Social Class**: Unguilded
**Height**: 5 ft 9 in
**Frame**: Medium
**Weight**: 157 lbs
**Appearance**: Plain
**Hair Colour**: Brown
**Eye Colour**: Hazel
**Voice**: Pleasant
**Obvious Medical Traits**: Scars, lice
**Apparent Occupation**: Seaman
**Apparent Wealth**: Average
**Weapons**: Club, dagger
**Armour**: Leather capelet & broad belt
**Companions**: 1 – 5 seamen
**Other obvious features**: Guild tattoo

# Dossier {#dossier}

**Title**: FFF 328-2 Seaman
**Birthday**: 21 Morgat 690 (Lado)
**Appearance**: Age 30, height 5’ 9”, medium frame, weight 157 lbs, size 6, plain appearance, dark complexion, brown hair, hazel eyes
**Medical/Psyche**: Parasites (lice), Scars (face), Theophobia (mild)
**Size**: 6
**Languages**: Hârnic 13/63
**Religion**: Ritual: Peoni 14/14; Piety: 21
**Psionics**: Negation 17/17, Mental Bolt 16/69, Prescience 16/16, Sensitivity 16/16
**Armor**: Average quality cloth tunic and leggings, leather hooded capelet (hood back for fighting), broad belt, and calf boots; club (belaying pin), dagger, and 2 taburi
**Other Equipment**: None
**Valuables**: 21d in silver in a belt pouch, 50d hidden in a hollow beam in the boat’s hold.
**Notes**: Nixe has her own boat, a 29 ft long talbar named Sturgeon. It is older, but well maintained. She has a permanent crew consisting of a bosun and four seamen. She commands with authority and is decisive in a crisis, earning her the trust, respect and loyalty of her crew. When necessary, she will hire up to eight additional sailors to row the oars.

## Biography

Myna was born to a poor cottar family, the youngest of three daughters. Her
father wanted a son; she grew up a tomboy and his favourite. They shared a
passion for fishing and would sneak down to the river together in his limited
free time. Their closeness made her mother jealous.

In 705 TR, her father suffered a heart attack and died. Her uncle, the clan
head, arranged marriages for her sisters and a job as a servant for her mother,
but disowned her; “No man wants a tomboy.” Her mother did nothing. Myra was an
outcast at age 15. Not even the lord of the manor cared whether she lived or
died.

Myna walked to the nearest town. Fast and smart, she survived by begging or
stealing food from the docks. It was Rylan, a warehouse owner, who finally
cornered her in an alley. She reminded him of his daughter, so he offered her a
deal. Rather than turning her over to the watch, and almost certain rape, she
could come work for him. Faced with losing a hand, or worse, she agreed.

Myna worked on the docks under Rylan’s tutelage for eight years, first as a
longshoreman and then a sailor. He nicknamed her Nixe, the water sprite, because
of her love for the river. Life on the docks is hard and unforgiving; she had to
learn to fight to survive. Nixe has gone toe-to-toe with many men and has the
scars to prove it.

Seven years ago, Rylan pulled in a favour to get her first job as a deckboy.
Nixe was grudgingly allowed to join the Seamans’ Guild only after proving her
abilities several times over. She has clawed her way up the ladder to
Able-bodied Seaman through natural ability and sheer determination. Nixe is now
a Captain and owns her own talbar.

Savvy and well connected, she is always three steps ahead of her rivals. Many
pilots and sailors don't like the idea of a female captain; she's had several
run-ins with those who want to see her fail. Self-assured, Nixe doesn't give a
rat's ass what they think about her being a woman. She’s never had much use for
relationships (male or female), but respects anyone who is capable and tough.

Since childhood, Nixe has guarded a secret. With a thought, she can cause
agonizing, debilitating headaches in others. Nixe gained more control over her
ability as she matured. When she needs an edge, she will first stun her
opponent, and then gut them like a fish.

## Adventure Hooks

I’m No Wench. The PCs are in a bar near the docks. One of them calls out to
Nixe, “Wench, bring us a round!” Blindly fast, she grabs the PC’s head; her
dagger presses against his throat. “Say that again, boy, and I will slice you
from ear to ear and drown you in your own blood.”

## Credits

This character is taken from "Friends, Foes, and Followers, Part 14" on
Lythia.com (Author & Layout: Kerry Mould; Contributors: Sonia Handforth-Kome &
Taren Scott; Artist: Richard Luschek; Art Sponsor & Editing: Rob Barnes), and is
"fanon", a derivative work of copyrighted material by Columbia Games Inc. and N.
Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 78 is the mean of the HM3 weapon skills Club 82, Dagger 75.
- Negation (HM3 psionic, ML 17) is carried as a copy of the Spirit skill at that
  mastery; SoHL has no psionic talents.
- Mental Bolt (HM3 psionic, ML 69) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Prescience (HM3 psionic, ML 16) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Sensitivity (HM3 psionic, ML 16) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Ritual Peoni 14 as a mystical skill, beside the Peoni affiliation. Piety 21
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Command (Rhetoric) 80
  as Discourse; Intimidation (Rhetoric) 78 as Command.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 59, Oratory
  29, Unarmed 99, Weatherlore 60.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
