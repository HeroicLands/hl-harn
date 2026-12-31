---
shortcode: caracdeadeye
name: {full: Carac ‘Dead-eye’}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [warrior]
  gender: male
  species: humanflk
  age: 31
  born: 688.293
  height: '5'' 10"'
  weight: 160 lbs
  frame: medium
  appearance:
    eye_color: hazel
    hair_color: black
    skin_color: dark
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [agrik]}
  packFolder: fffmilitary
  occupation: Man-at-Arms (CB)
  items:
    - {key: ctunic, model: commons-note-armorgear-ctunic}
    - {key: cleg, model: commons-note-armorgear-cleg}
    - {key: rbyr, model: commons-note-armorgear-rbyr}
    - {key: plhhelm, model: commons-note-armorgear-plhhelm}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - key: rndsh
      model: commons-note-weapongear-rndsh
      hm3: {system: {assocSkill: "Round (Shield)", piercing: -1}}
    - key: haxe
      model: commons-note-weapongear-haxe
      hm3: {system: {assocSkill: "Handaxe (Axe)"}}
    - {key: dgr, model: commons-note-weapongear-dgr}
    - key: falcn
      model: commons-note-weapongear-falcn
      hm3: {system: {assocSkill: "Falchion (Sword)", edged: 7}}
    - key: wcxbw80
      model: commons-note-weapongear-wcxbw80
      hm3: {system: {assocSkill: "Crossbow (Bow)"}}
    - key: bltstd
      model: commons-note-projectilegear-bltstd
      data: {quantity: 24}
      hm3: {system: {assocSkill: "Crossbow (Bow)"}}
    - {key: beltpouchl3, model: commons-note-containergear-beltpouchl3}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 80}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 61, skillBase: {value: 13}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 73, skillBase: {value: 13}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 68, skillBase: {value: 15}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 45, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 54, skillBase: {value: 12}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 57, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 39, skillBase: {value: 11}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 19, skillBase: {value: 9}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 43, skillBase: {value: 12}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 37, skillBase: {value: 10}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 71, skillBase: {value: 11}}
    - shortcode: agrik
      type: skill
      system: {masteryLevel: 10, skillBase: {value: 10}, ritual: {piety: 27}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 79, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 55, skillBase: {value: 13}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 88, skillBase: {value: 16}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 52, skillBase: {value: 12}}}
    - shortcode: axe
      type: skill
      name: Handaxe (Axe)
      system: {shortcode: handaxeaxe, masteryLevel: 64, skillBase: {value: 12}}
    - {shortcode: bow, type: skill, system: {masteryLevel: 66, skillBase: {value: 12}}}
    - shortcode: bow
      type: skill
      name: Crossbow (Bow)
      system: {shortcode: crossbowbow, masteryLevel: 92, skillBase: {value: 12}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 67, skillBase: {value: 12}}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 58, skillBase: {value: 11}}}
    - shortcode: shield
      type: skill
      name: Round (Shield)
      system: {shortcode: roundshield, masteryLevel: 76, skillBase: {value: 11}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 59, skillBase: {value: 11}}}
    - shortcode: sword
      type: skill
      name: Falchion (Sword)
      system: {shortcode: falchionsword, masteryLevel: 78, skillBase: {value: 11}}
    - {shortcode: fletching, type: skill, system: {masteryLevel: 51, skillBase: {value: 12}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 53, skillBase: {value: 11}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 30, skillBase: {value: 14}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 33, skillBase: {value: 13}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 46, skillBase: {value: 11}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 30, skillBase: {value: 12}}}
  system:
    species: human
    sunsign: skorus
    move: {base: 16}
    abilities:
      strength: {base: 12}
      stamina: {base: 14}
      dexterity: {base: 11}
      agility: {base: 16}
      intelligence: {base: 10}
      aura: {base: 11}
      will: {base: 13}
      eyesight: {base: 14}
      hearing: {base: 11}
      smell: {base: 12}
      voice: {base: 9}
      comeliness: {base: 8}
      morality: {base: 7}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 9}}
    - {model: commons-sohl-skill-archery, system: {masteryLevelBase: 79}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 57}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 61}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 43}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 79}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 88}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 37}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 46}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 54}}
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
      system: {shortcode: langharnic, masteryLevelBase: 71}
    - {model: commons-sohl-skill-fltch, system: {masteryLevelBase: 51}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-weapongear-wcxbw160}
    - {model: commons-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Agrik, type: affiliation, system: {shortcode: agrik, subType: divine}}
    - name: Agrik
      type: skill
      system:
        subType: mystical
        shortcode: agrik
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 10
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
**Apparent Age**: Middle aged
**Culture**: Feudal
**Social Class**: Freeman (unguilded)
**Height**: 5 ft 10 in
**Frame**: Medium
**Weight**: 160 lb
**Appearance**: Plain
**Hair Colour**: Black
**Eye Colour**: Hazel
**Voice**: Average
**Obvious Medical Traits**: None
**Apparent Occupation**: Man-at-arms
**Apparent Wealth**: Moderate
**Weapons**: Crossbow, axe, falchion and dagger
**Armor**: Plate half-helm, ring byrnie
**Companions**: Feudal lord
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 112-2 Man at Arms CB
**Birthday**: 23 Ilvin 688 (Skorus)
**Appearance**: Age 31, height 5’ 10”, medium frame, weight 160 lb, plain appearance, dark complexion, black hair, hazel eyes
**Medical/Psyche**: Portwine birthmark across his chest
**Size**: 6
**Languages**: Hârnic 11/71
**Religion**: Ritual: Agrik 10/10; Piety: 27
**Armor**: Rough cloth tunic and leggings, ring byrnie, plate half-helm, leather calf boots, round shield, hand axe, dagger, falchion, crossbow and 24 bolts
**Other Equipment**: Belt pouch
**Valuables**: 80d in silver in a money pouch
**Notes**:

## Biography

Named Yerid at birth, he grew up in and around the Northhaven Docks of Golotha.
His brother is self-appointed ‘alderman’ of the area. In his younger days, he
worked as one of his brother’s enforcers, beating up people and lording over
those who were afraid of him and his brother. Unfortunately, when he was 19, he
demanded money from the wrong man. It was strange; the man didn’t seem afraid of
him at all, but paid anyway.

The day after the encounter, a rumor flew around docks; the man Yerid had
extorted money from was the Gurim, the primate of the Morgathian church on Hârn.
A contract had been issued to the Lia-Kavair to bring him alive to the temple
where he would be tortured and then sacrificed. Terrified, Yerid grabbed what
money he had and ran. He didn’t stop running until his money ran out.

Yerid avoided using his own name. Eventually, needing work, he adopted the name
Carac. Fearing that criminal work would bring him to the attention of the
Lia-Kavair, and without much in the way of marketable skills, he was initially
reduced to working as a laborer. Tensions brought on by the Red Shadows seizure
of Themeson resulted in the Earl of Techen recruiting additional men-at-arms.
Carac signed up.

Carac was trained as a crossbowman. Although not a natural soldier, he has
worked hard to improve his skill, becoming an excellent shot. This earned him
the nickname ‘Dead-eye.’ Carac is now a member of the garrison at Senun Keep.
This new position once again allows him to lord over those with less power. He
skims a nice percentage off the tolls he collects. He has also become a member
of the Agrikan church, attending regularly. It has been 13 years since the
incident with the Gurim and he believes that he has outrun the Morgathians.

## Adventure Hooks

Looking For A New Master. The constable of Senun has discovered that Carac has
been skimming from the tolls and dismissed him. Carac is now looking for a new
master. He is tough, skilled and not burdened by morals.

The Hunted. The Morgathians never forget. Somehow, they have figured out that
Carac is actually Yerid. He managed to evade capture again, but they are close
on his tail. He volunteers to join the PCs without mentioning that Morgathians
and the Lia-Kavair are hunting him. The hunters will assume the PCs are in
league with Carac and try and capture the entire party to be sacrificed.

The Sniper. Details of the PCs latest mission into Rethem have been compromised.
They find out that the Earl of Techen’s best crossbowman has been dispatched to
try and kill them before they even reach their destination. Can they turn the
tables on him?

## Credits

This character is taken from "Friends, Foes, and Followers, Parts 17 and 18" on
Lythia.com (Writer: Kerry Mould; Artist: Richard Luschek; Layout: Kerry Mould;
Art Sponsor: Patrick Nilsson), and is "fanon", a derivative work of copyrighted
material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 65 is the mean of the HM3 weapon skills Axe 52, Handaxe (Axe) 64, Dagger
  67, Shield 58, Round (Shield) 76, Sword 59, Falchion (Sword) 78.
- Archery 79 is the mean of the HM3 bow skills Bow 66, Crossbow (Bow) 92.
- Ritual Agrik 10 as a mystical skill, beside the Agrik affiliation. Piety 27
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 43 as
  Discourse; Bow 66 as Archery; Crossbow (Bow) 92 as Archery.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 73, Oratory
  19, Unarmed 55, Foraging 53.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Bolt (Crossbow).
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
