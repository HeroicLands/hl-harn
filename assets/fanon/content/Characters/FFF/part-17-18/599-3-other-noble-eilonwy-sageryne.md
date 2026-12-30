---
shortcode: eilonwysageryne
name: {full: Eilonwy Sageryne}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [courtier]
  gender: female
  species: humanflk
  age: 15
  born: 704.249
  height: '5'' 6"'
  weight: 116 lbs
  frame: scant
  appearance:
    eye_color: hazel
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [larani]}
  packFolder: fffnobles
  occupation: Young noble
  items:
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - {key: dgr, model: commons-note-weapongear-dgr, hm3: {system: {weaponQuality: 13, edged: 3}}}
    - key: shrtswd
      model: commons-note-weapongear-shrtswd
      hm3: {system: {weaponQuality: 18, blunt: 3, edged: 6, piercing: 6}}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 36}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - {shortcode: dancing, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: acting, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 30, skillBase: {value: 15}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 48, skillBase: {value: 16}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 86, skillBase: {value: 16}}
    - shortcode: language
      type: skill
      name: "Language: Emela"
      system: {shortcode: languageemela, masteryLevel: 65, skillBase: {value: 16}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 85, skillBase: {value: 15}}
    - shortcode: script
      type: skill
      name: "Script: Khruni"
      system: {shortcode: scriptkhruni, masteryLevel: 85, skillBase: {value: 15}}
    - shortcode: larani
      type: skill
      system: {masteryLevel: 15, skillBase: {value: 15}, ritual: {piety: 12}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: bow, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: agriculture, type: skill, system: {masteryLevel: 22, skillBase: {value: 11}}}
    - {shortcode: astrology, type: skill, system: {masteryLevel: 28, skillBase: {value: 14}}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 28, skillBase: {value: 14}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 68, skillBase: {value: 17}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: law, type: skill, system: {masteryLevel: 32, skillBase: {value: 16}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 19, skillBase: {value: 19}}}
    - {shortcode: textilecraft, type: skill, system: {masteryLevel: 46, skillBase: {value: 13}}}
    - shortcode: textilecraft
      type: skill
      name: Needlecraft (Textilecraft)
      system: {shortcode: needlecrafttextilecraft, masteryLevel: 52, skillBase: {value: 13}}
    - name: Cloth Dress
      type: armorgear
      system:
        material: Cloth
        locations:
          - Upper Arm
          - Shoulder
          - Thorax
          - Abdomen
          - Hip
          - Groin
          - Forearm
          - Elbow
          - Thigh
          - Knee
          - Calf
        protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    - {name: Enchanted, type: miscgear, system: {quantity: 1}}
    - name: Copy of the Shiran Handbook
      type: miscgear
      system: {quantity: 1, notes: "See Tomes & Scrolls"}
    - {name: Silver earrings with 8ct quartz, type: miscgear, system: {quantity: 1, value: 650}}
    - {name: Silver ring with 6ct carnelian, type: miscgear, system: {quantity: 1, value: 930}}
  system:
    species: human
    sunsign: tai
    move: {base: 13}
    abilities:
      strength: {base: 9}
      stamina: {base: 10}
      dexterity: {base: 14}
      agility: {base: 13}
      intelligence: {base: 16}
      aura: {base: 10}
      will: {base: 15}
      eyesight: {base: 12}
      hearing: {base: 11}
      smell: {base: 10}
      voice: {base: 14}
      comeliness: {base: 14}
      morality: {base: 12}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 14}}
    - {model: commons-sohl-skill-archery, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 48}}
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
    - model: commons-sohl-skill-lang
      name: "Language: Emela"
      system: {shortcode: langemela, masteryLevelBase: 65}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 85}
    - model: commons-sohl-skill-script
      name: "Script: Khruni"
      system: {shortcode: scriptkhruni, masteryLevelBase: 85}
    - {model: commons-sohl-skill-agri, system: {masteryLevelBase: 22}}
    - {model: commons-sohl-mysticalability-astr, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 19}}
    - {model: commons-sohl-skill-txtl, system: {masteryLevelBase: 46}}
    - model: commons-sohl-skill-txtl
      name: Needlecraft (Textilecraft)
      system: {shortcode: txtlneedlecrafttextilecraft, masteryLevelBase: 52}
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
**Sex**: Female
**Apparent Age**: Youth
**Culture**: Feudal
**Social Class**: Noble
**Height**: 5 ft 6 in
**Frame**: Scant
**Weight**: 116 lb
**Appearance**: Attractive
**Hair Colour**: Brown
**Eye Colour**: Hazel
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Young noblewoman
**Apparent Wealth**: Wealthy
**Weapons**: Dagger
**Armor**: None
**Companions**: Family and servants
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 599-3 Other Noble
**Birthday**: 9 Savor 704 (Tai)
**Appearance**: Age 15, height 5’ 6”, scant frame, weight 116 lb, attractive appearance, medium complexion, brown hair, hazel eyes
**Medical/Psyche**: None
**Size**: 5
**Languages**: Hârnic 16/86, Emela 16/65
**Scripts**: Lakise 15/85, Khruni 15/85
**Religion**: Ritual: Larani 15/15; Piety: 12
**Armor**: Superior quality cloth dress, superior quality leather shoes, fine quality dagger. Enchanted, Jarin-made short sword (Nimhre, WQ18, +10 AML/DML, B3/E6/P6)
**Other Equipment**: Copy of the Shiran Handbook (see Tomes & Scrolls)
**Valuables**: Silver earrings with 8ct quartz (650d), silver ring with 6ct carnelian (930d), purse with 36d
**Notes**: Nimhre is the spirit of a long-dead Jarin princess bound to the short sword by a powerful spell/curse. It possesses a limited ability to send telepathic messages to an attuned user, via their dreams. At the GM’s discretion, Nimhre may possess other powers and abilities.

## Biography

Eilonwy’s father is Sir Arlin Sageryne, the bailiff of Erthen manor, one of the
holdings of the Earl of Vemion. Her mother, Lady Arwyn, died ten years ago, and
Sir Arlin remarried to Lady Nerys the following year later. Eilonwy’s older
brother, Alric, is a squire with a neighbouring knight. Her older sister, Alis,
was married last summer to Sir Garin Sharanth, the eldest son of the lord of
Larwedin manor in Atressa Hundred.

At fourteen, Eilonwy is tall and gangly – skinny, all elbows and knees. She has
a pretty face, but generally ignores her appearance. She is as likely as not to
be dishevelled, with leaves in her hair, grass stains on her dress (or her dress
hitched under her waistband to make trousers), a smudge on her nose or forehead.

Her father is busy managing the Earl of Vemion’s holding and was quite content
to leave the running of the household to Lady Nerys. She openly disapproves of
many of Eilonwy’s interests and makes it clear that she feels a lot of work
needs to be done to groom her into a “proper lady, suitable for a fine lord.” To
Eilonwy, it seems clear that her stepmother is on a mission to make her life
miserable.

Eilonwy is as curious as a cat and likes getting into things. She does not think
that her status as a noble makes her better than anyone else – an attitude
supported by her father, but frowned on by Lady Nerys. She’s fairly trusting and
starts out liking people on general principles; you must earn her dislike or
distrust. She is smart, wilful, and has a pretty sharp tongue on her. She’s good
at arguing and knows just enough law to be dangerous. She’s not a know-it-all,
she loves to learn things for the sheer joy of it, but not so that she can know
more than other people.

As a result of recent events of the past months, Eilonwy has hardened, both
physically and mentally. She is now wiry instead of gangly and is generally very
mindful of how she appears to others, adopting personas, outfits and
personalities both male and female as the situation warrants. The exception to
this is when she is with her good friends – with them, she is still silly,
sarcastic, impulsive and occasionally carefree. She protects her friends, and
those that she considers innocents, fiercely and relentlessly.

## Adventure Hooks

Curiosity Killed the Cat: Maid Eilonwy’s enchanted short sword begins exerting
subtle influence over her dreams. It guides her to new adventures, but to what
end?

I’m Not Afraid of You: Maid Eilonwy intervenes when a noble treats a PC
unfairly. She successfully stands up for them, but may expect their help on one
of her adventures as repayment.

## Credits

This character is taken from "Friends, Foes, and Followers, Parts 17 and 18" on
Lythia.com (Writer: Sonia Handforth-Kome Rob Barnes; Artist: Richard Luschek;
Layout: Kerry Mould; Art Sponsor: Rob Barnes), and is "fanon", a derivative work
of copyrighted material by Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgement from Rob Barnes: To Sonia Handforth-Kome, a long time
friend and player in my Lynnfana campaign.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 44 is the mean of the HM3 weapon skills Dagger 52, Sword 36.
- Archery 36 is the mean of the HM3 bow skills Bow 36.
- Ritual Larani 15 as a mystical skill, beside the Larani affiliation. Piety 12
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Acting 45 as
  Theatrics; Rhetoric 48 as Discourse; Bow 36 as Archery.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 55, Oratory
  30, Unarmed 48.
- HM3 gear with no SoHL counterpart, left off the sheet: Cloth Dress, Enchanted,
  Copy of the Shiran Handbook, Silver earrings with 8ct quartz, Silver ring with
  6ct carnelian.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
