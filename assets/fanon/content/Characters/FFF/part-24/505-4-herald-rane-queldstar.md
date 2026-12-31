---
shortcode: ranequeldstar
name: {full: Ranë Queldstar}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [courtier]
  gender: male
  species: humanflk
  age: 24
  born: 696.130
  height: '5'' 9"'
  weight: 157 lbs
  frame: medium
  appearance:
    eye_color: blue
    hair_color: blonde
    skin_color: dark
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [agrik]}
  packFolder: fffnobles
  affiliations: {fffroughnecks: {rank: 1}}
  occupation: Herald
  items:
    - {key: ctunic, model: commons-note-armorgear-ctunic}
    - {key: cleg, model: commons-note-armorgear-cleg}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - {key: ccap, model: commons-note-armorgear-ccap}
    - {key: gcoat, model: commons-note-armorgear-gcoat}
    - key: estc
      model: commons-note-weapongear-estc
      hm3: {system: {assocSkill: "Esctoc (Sword)"}}
    - {key: keltan, model: weapongear-keltan, hm3: {system: {assocSkill: "Keltan (Dagger)"}}}
    - key: wdmce
      model: commons-note-weapongear-wdmce
      hm3: {system: {assocSkill: "Mace (Club)"}}
    - {key: beltpouchl3, model: commons-note-containergear-beltpouchl3}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 132}}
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
    - {shortcode: condition, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: dancing, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: acting, type: skill, system: {masteryLevel: 48, skillBase: {value: 16}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - shortcode: musician
      type: skill
      name: Horn (Musician)
      system: {masteryLevel: 56, skillBase: {value: 14}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 80, skillBase: {value: 16}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 59, skillBase: {value: 15}}}
    - shortcode: rhetoric
      type: skill
      name: Bargaining (Rhetoric)
      system: {shortcode: bargainingrhetoric, masteryLevel: 78, skillBase: {value: 15}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 64, skillBase: {value: 16}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 85, skillBase: {value: 15}}
    - shortcode: language
      type: skill
      name: "Language: Urmech"
      system: {shortcode: languageurmech, masteryLevel: 65, skillBase: {value: 15}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 84, skillBase: {value: 14}}
    - shortcode: script
      type: skill
      name: "Script: Zerin"
      system: {shortcode: scriptzerin, masteryLevel: 64, skillBase: {value: 14}}
    - shortcode: agrik
      type: skill
      system: {masteryLevel: 16, skillBase: {value: 16}, ritual: {piety: 17}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: club, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - shortcode: club
      type: skill
      name: Mace (Club)
      system: {shortcode: maceclub, masteryLevel: 68, skillBase: {value: 13}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 85, skillBase: {value: 17}}}
    - shortcode: dagger
      type: skill
      name: Keltan (Dagger)
      system: {shortcode: keltandagger, masteryLevel: 90, skillBase: {value: 17}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 63, skillBase: {value: 17}}}
    - shortcode: sword
      type: skill
      name: Esctoc (Sword)
      system: {shortcode: esctocsword, masteryLevel: 86, skillBase: {value: 17}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 57, skillBase: {value: 14}}}
    - shortcode: mathematics
      type: skill
      name: Bookkeeping (Mathematics)
      system: {shortcode: bookkeepingmathematics, masteryLevel: 74, skillBase: {value: 14}}
    - shortcode: sensitivity
      type: psionic
      name: Sensitivity (F1)
      system: {masteryLevel: 28, skillBase: {value: 14}}
    - {shortcode: LtCBoot, type: armorgear, system: {shortcode: ltcboot2, isEquipped: false}}
  system:
    species: human
    sunsign: angberelius
    move: {base: 13}
    abilities:
      strength: {base: 12}
      stamina: {base: 15}
      dexterity: {base: 15}
      agility: {base: 15}
      intelligence: {base: 14}
      aura: {base: 14}
      will: {base: 14}
      eyesight: {base: 14}
      hearing: {base: 12}
      smell: {base: 11}
      voice: {base: 18}
      comeliness: {base: 15}
      morality: {base: 11}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 18}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 59}}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 74}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 64}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 56}}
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
      name: Sensitivity
      system: {shortcode: psisensitivity, masteryLevelBase: 28}
    - model: commons-sohl-skill-musc
      name: Horn (Musician)
      system: {shortcode: muschornmusician, masteryLevelBase: 56}
    - model: commons-sohl-skill-dscr
      name: Bargaining (Rhetoric)
      system: {shortcode: dscrbargainingrhetoric, masteryLevelBase: 78}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 85}
    - model: commons-sohl-skill-lang
      name: "Language: Urmech"
      system: {shortcode: langurmech, masteryLevelBase: 65}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 84}
    - model: commons-sohl-skill-script
      name: "Script: Zerin"
      system: {shortcode: scriptzerin, masteryLevelBase: 64}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 57}}
    - model: commons-sohl-skill-math
      name: Bookkeeping (Mathematics)
      system: {shortcode: mathbookkeepingmathematics, masteryLevelBase: 74}
    - {model: commons-sohl-armorgear-ltcboot, system: {shortcode: ltcboot2}}
    - {model: commons-sohl-armorgear-gtnc}
    - {name: Agrik, type: affiliation, system: {shortcode: agrik, subType: divine}}
    - name: Agrik
      type: skill
      system:
        subType: mystical
        shortcode: agrik
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 16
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
**Culture**: Feudal
**Social Class**: Noble
**Height**: 5 ft 9 in
**Frame**: Medium
**Weight**: 157 lb
**Appearance**: Attractive
**Hair Colour**: Blond
**Eye Colour**: Blue
**Voice**: Unearthly
**Obvious Medical Traits**: Left-Handed
**Apparent Occupation**: Herald
**Apparent Wealth**: Moderate
**Weapons**: Estoc, keltan, and mace
**Armor**: Quilt Gambeson
**Companions**: Copper Hook Roughnecks & baggage train
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 505-4 Herald
**Birthday**: 10 Larane 696 (Angberelius)
**Appearance**: Age 24, height 5’ 9”, medium frame, weight 157 lb, attractive appearance, dark complexion, blond hair, blue eyes
**Medical/Psyche**: Left-handed/ Mysophobia (fear of dirt/filth) Mild Will x5 (70)
**Size**: 6
**Languages**: Hârnic 15/85, Urmech 15/65
**Scripts**: Lakise 14/84, Zerin 14/64
**Religion**: Ritual: Agrik 16/16; Piety: 17
**Psionics**: Sensitivity 14/28
**Armor**: Fine cloth tunic and leggings, leather calf boots, cloth cap, leather calf boots, quilt gambeson, Estoc, keltan, and mace
**Other Equipment**: Belt pouch
**Valuables**: 132d in silver
**Notes**:

## Biography

Copper Hook Herald

Ranë is the second child of three, and the only boy. His father was a gladiator
from Pârthias Province Ûmélria. He died facing off with a renegade Peleahn
Shek-Pvar in Pamesani arena in Golotha. His older sister is the prominent
singer/harper Elzbeth of Zharhoff, also a Shenava Lyahvi Shek-Pvar. His younger
sister, Brigynë Queldstar, is a failed gladiator due to her clumsy nature. Ranë
and Brigynë fled the Order of Octagonal Pit, eventually joining the fighting
order of the Copper Hook.

Ranë grew up around the Pamesani arena in Golotha and travelled to other arenas
in Rethem and Tharda. His father was a renowned gladiator and doted on his only
son. After retiring, he found a way to get his son a sponsorship to Manse of the
Sanguine Saltire, Rethem's Herald's College. For a time, he worked as a herald
for the Order of Demon Pameshlu the Insatiable.

Ranë ran afoul of Mya of Risalsin [FFF 601-1], the Lieutenant to the Master of
High Discipline in the Order of the Octagonal Pit (the sponsoring religious
order of the fighting order of Demon Pameshlu the Insatiable). Mya was jealous,
as their voices competed with hers for the crowd’s reaction, his masculine voice
versus her feminine. Although her singing was far better than his, his oratory
had a better effect on the crowd. She wanted to have Ranë murdered in the arena.
Had it not been for his younger sister, he would have been killed. Though they
share the same clan’s name, they look nothing alike, so others tend to forget
their relationship. Brigynë overheard Mya plotting against her brother. She
warned Ranë and convinced him to flee for his life, taking her with him.

They fled to Hyen and the Order of the Copper Hook. Ranë gained employment as a
herald for the company. Ranë is an astute bargainer, which brought him to the
attention of the Quartermaster Sir Rihan Jemel. He added Ranë and his sister to
one of his logistical baggage trains. Rasczak's Roughnecks work extensively in
the Tesien Moor. Ranë’s role is to bargain for supplies, keep tight accountancy
books, and act as an honest scribe for the baggage train.

## Adventure Hooks

Ivashu Hunt. The Roughnecks and their baggage train have been tasked with taking
representatives of Golotha’s Pamesani games onto the Moor at Tesien. They are
looking to capture Ivashu on the Moor. The representatives are an old friend
from the Order of Demon Pameshlu the Insatiable, Ketta Renchasa, and Ranë’s
Nemesis from the Order of Octagonal Pit, Mya of Risalsin.

A Watchful Eye. Avner of Gorth seems to skim more than agreed upon for smuggled
contraband.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 24" on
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
- Melee 74 is the mean of the HM3 weapon skills Club 52, Mace (Club) 68, Dagger
  85, Keltan (Dagger) 90, Sword 63, Esctoc (Sword) 86.
- Sensitivity (HM3 psionic, ML 28) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Ritual Agrik 16 as a mystical skill, beside the Agrik affiliation. Piety 17
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Acting 48 as
  Theatrics; Rhetoric 59 as Discourse; Bargaining (Rhetoric) 78 as Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 70, Oratory
  80, Unarmed 56.
- HM3 gear with no SoHL counterpart, left off the sheet: Keltan, Mace.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
