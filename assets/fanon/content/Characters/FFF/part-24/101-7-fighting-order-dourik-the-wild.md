---
shortcode: dourikthewild
name: {full: Dourik the Wild}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [warrior]
  gender: male
  species: humanflk
  age: 20
  born: 700.213
  height: '5'' 8"'
  weight: 138 lbs
  frame: light
  appearance:
    eye_color: brown
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [agrik]}
  packFolder: fffmilitary
  affiliations: {fffroughnecks: {rank: 1}}
  occupation: Infantry MF
  items:
    - {key: ctunic, model: commons-note-armorgear-ctunic}
    - {key: cleg, model: commons-note-armorgear-cleg}
    - {key: mhbk, model: commons-note-armorgear-mhbk}
    - {key: mcwl, model: commons-note-armorgear-mcwl}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - {key: rhgntl, model: commons-note-armorgear-rhgntl, hm3: {system: {isEquipped: false}}}
    - {key: plhhelm, model: commons-note-armorgear-plhhelm}
    - key: kish
      model: commons-note-weapongear-kish
      hm3: {system: {piercing: -1, assocSkill: "Kite (Shield)"}}
    - key: wfl
      model: commons-note-weapongear-wfl
      name: "Spiked war flail"
      hm3: {system: {assocSkill: "War Flail (Flail)"}}
    - {key: skl, model: commons-note-weapongear-skl, hm3: {system: {assocSkill: "Sickle (Axe)"}}}
    - {key: beltpouchl3, model: commons-note-containergear-beltpouchl3}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 29}}
    - {key: dgr, model: commons-note-weapongear-dgr}
    - {key: spr, model: commons-note-weapongear-spr, hm3: {system: {assocSkill: "Spear (Spear)"}}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 56, skillBase: {value: 15}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 64, skillBase: {value: 16}}}
    - {shortcode: legerdemain, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 64, skillBase: {value: 16}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 22, skillBase: {value: 11}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 60, skillBase: {value: 10}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 74, skillBase: {value: 14}}
    - shortcode: agrik
      type: skill
      system: {masteryLevel: 36, skillBase: {value: 12}, ritual: {piety: 32}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 26, skillBase: {value: 13}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 66, skillBase: {value: 15}}}
    - shortcode: axe
      type: skill
      name: Sickle (Axe)
      system: {shortcode: sickleaxe, masteryLevel: 92, skillBase: {value: 15}}
    - {shortcode: club, type: skill, system: {masteryLevel: 66, skillBase: {value: 14}}}
    - shortcode: club
      type: skill
      name: Mace (Club)
      system: {shortcode: maceclub, masteryLevel: 92, skillBase: {value: 14}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: flail, type: skill, system: {masteryLevel: 68, skillBase: {value: 16}}}
    - shortcode: flail
      type: skill
      name: War Flail (Flail)
      system: {shortcode: warflailflail, masteryLevel: 96, skillBase: {value: 16}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 57, skillBase: {value: 15}}}
    - shortcode: shield
      type: skill
      name: Kite (Shield)
      system: {shortcode: kiteshield, masteryLevel: 75, skillBase: {value: 15}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 62, skillBase: {value: 14}}}
    - shortcode: spear
      type: skill
      name: Spear (Spear)
      system: {shortcode: spearspear, masteryLevel: 84, skillBase: {value: 14}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 64, skillBase: {value: 15}}}
    - shortcode: sword
      type: skill
      name: Falchion (Sword)
      system: {shortcode: falchionsword, masteryLevel: 89, skillBase: {value: 15}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 24, skillBase: {value: 12}}}
    - {name: Horsecraft, type: skill, system: {masteryLevel: 22, skillBase: {value: 11}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 26, skillBase: {value: 13}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
  system:
    species: human
    sunsign: hirin-tarael cusp
    move: {base: 11}
    abilities:
      strength: {base: 15}
      stamina: {base: 16}
      dexterity: {base: 16}
      agility: {base: 15}
      intelligence: {base: 12}
      aura: {base: 10}
      will: {base: 9}
      eyesight: {base: 14}
      hearing: {base: 14}
      smell: {base: 13}
      voice: {base: 10}
      comeliness: {base: 8}
      morality: {base: 8}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 10}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 64}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-skill-ridg, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 64}}
    - {model: commons-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: commons-sohl-mysticalability-sprt}
    - {model: commons-sohl-skill-lgdm, system: {masteryLevelBase: 60}}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 60}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 74}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 24}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 39}}
    - {name: Agrik, type: affiliation, system: {shortcode: agrik, subType: divine}}
    - name: Agrik
      type: skill
      system:
        subType: mystical
        shortcode: agrik
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 36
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
**Social Class**: Freeman (unguilded)
**Height**: 5 ft 8 in
**Frame**: Light
**Weight**: 138 lb
**Appearance**: Plain
**Hair Colour**: Brown
**Eye Colour**: Brown
**Voice**: Average
**Obvious Medical Traits**: None
**Apparent Occupation**: Medium Infantry
**Apparent Wealth**: Some
**Weapons**: Flail, Sickle
**Armor**: Mail Haubrerk, Mail cowl
**Companions**: Roughnecks
**Other obvious features**: Moustache, Big ears

# Dossier {#dossier}

**Title**: FFF 101-7 Fighting Order
**Birthday**: 03 Halane 700 (Hirin-Tarael cusp)
**Appearance**: Age 20, height 5’ 8”, light frame, weight 138 lb, plain appearance, medium complexion, brown hair, brown eyes
**Medical/Psyche**: Big ears, none
**Size**: 6
**Languages**: Hârnic 10/60
**Scripts**: Lakise 14/74
**Religion**: Agrik Ritual: 12/36; Piety: 32
**Armor**: Cloth tunic and pants, mail hauberk and cowl, leather calf boots and gauntlets, plate half-helm; kite shield, spiked war flail and sickle
**Other Equipment**: Belt pouch
**Valuables**: 29d in silver
**Notes**:

## Biography

Infantry Medium foot

Dourik the Wild was raised on the streets of Golotha. Orphaned at an early age,
he does not remember any family. He survived as part of the gangs of lost
children. He was hardened by the gutters of the dark city, where he be-came
familiar with the Agrikan faith. Caught red-handed trying to steal a dagger from
a Copper Hook Laumak, the soldier grabbed 15-year-old Dourik, attempting to
restrain him. Other Copper Hook knights watched from down the street. They
assuming the trained soldier would have no problem, but Dourik got the upper
hand, getting atop the soldier and giving him a beating. Laughing soldiers
pulled the urchin off their comrade; they were amused and impressed. T’kelen
Zimm, the leader of the group, saw something in the frothing wild kid and
dragged him back to the Fuming Gate temple where he was severely punished for
attacking one of the faithful. It had little effect on his attitude but he was
put on a new path. The beating was followed by training in the Agrikan faith.

The priests trained him for over a year, and he took to the faith faster than
anyone expected. While he needed to be broken and tamed, Dourik was quickly
built into a pious Agrikan. The priests recognized that he would make a better
soldier than a priest and he was sent to Hyen. In Hyen, he brought his new
religious fervour to his training in the Copper Hook. The temple officers saw
his potential but recognized he was like a wild dog that would be hard to
control. When pointed at the enemy, he fought like a demon. While he not a
tactical genius, he ran fearlessly into a fight, ignoring wounds in battle, but
would often have to be ordered to stop smashing his victims with his bladed
flail.

He’s not comfortable on horseback and struggles to ride. He often jumps from
horseback to run to a fight. On foot, his swift and wild movements gain him an
advantage. His wild nature got him assigned to T’kelen Rasczak’s Roughnecks and
their baggage train. He was made a blade brother to Joun of Rigo, Ainlaumak
(Corporal) of the Roughnecks. Rasczak and Rigo keep Dourik under close
supervision and on a short leash, demanding more discipline.

He recently gained a lot of notice when, on a raid, he was able to pull the
leader of a Checkered Shield patrol from his horse and beat him to death.

## Adventure Hooks

The pull of the streets. Recruits who arrive in Hyen know Dourik from the roads,
they think they’ll continue their criminal activities in the hook with his
support

Revenge. A wealthy Kandian family is one of his headless victims who hire PCs to
attempt to retrieve the head and the family sword from Dourik by any means.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 24" on
Lythia.com (Writer: Richard Luschek, Phil Calkins; Editors: Lauri Tuiskuharju,
Joe Adams, Kerry Mould; Artist: Richard Luschek; Layout: Kerry Mould; Art
Sponsor: Phil & Hunter Calkins), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 75 is the mean of the HM3 weapon skills Axe 66, Sickle (Axe) 92, Club
  66, Mace (Club) 92, Dagger 70, Flail 68, War Flail (Flail) 96, Shield 57, Kite
  (Shield) 75, Spear 62, Spear (Spear) 84, Sword 64, Falchion (Sword) 89.
- Ritual Agrik 36 as a mystical skill, beside the Agrik affiliation. Piety 32
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 33 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 65, Oratory
  22, Unarmed 56, Foraging 52, Horsecraft 22.
- Gear carried under its HM3 name on the nearest catalogue item: Spiked war
  flail as the catalogue's Warflail.
- HM3 gear with no SoHL counterpart, left off the sheet: Leather Gauntlets.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
