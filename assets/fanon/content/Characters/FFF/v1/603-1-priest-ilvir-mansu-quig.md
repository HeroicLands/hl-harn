---
shortcode: mansuquig
name: {full: Mansu Quig}
type: being
subType: character
tags: []
data:
  icon: image-fff6031tok
  templatePriority: 1
  archetypes: [cleric, scholar]
  gender: male
  species: humanflk
  age: 52
  born: 667.163
  height: 5' 5"
  weight: 150 lbs
  frame: medium
  appearance:
    eye_color: hazel
    hair_color: "graying_red"
    skin_color: fair
    complexion: [clear]
    extra_features: []
  harnworld: {realm: "", ritual: [ilvir]}
  packFolder: fffclergy
  occupation: Ilviran Priest
  items:
    - {key: pursebuckram, model: commons-note-containergear-pursebuckram}
    - {key: dgr, model: commons-note-weapongear-dgr}
    - {key: bgun, model: commons-note-weapongear-bgun}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - {key: lrobe, model: commons-note-armorgear-lrobe}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 19}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 54, skillBase: {value: 12}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 60, skillBase: {value: 11}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 60, skillBase: {value: 16}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 80, skillBase: {value: 14}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 40, skillBase: {value: 14}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 49, skillBase: {value: 13}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 80, skillBase: {value: 14}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 65, skillBase: {value: 12}}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 50, skillBase: {value: 13}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 50, skillBase: {value: 10}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 45, skillBase: {value: 11}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 27, skillBase: {value: 9}}}
    - shortcode: language
      type: skill
      name: "Language: Jarinese"
      system: {masteryLevel: 81, skillBase: {value: 11}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {shortcode: languageharnic, masteryLevel: 65, skillBase: {value: 11}}
    - shortcode: language
      type: skill
      name: "Language: Ivashi"
      system: {shortcode: languageivashi, masteryLevel: 80, skillBase: {value: 11}}
    - shortcode: script
      type: skill
      name: "Script: Khruni"
      system: {masteryLevel: 83, skillBase: {value: 13}}
    - {shortcode: ilvir, type: skill, system: {masteryLevel: 60, skillBase: {value: 10}}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 96, skillBase: {value: 15}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 39, skillBase: {value: 12}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 80, skillBase: {value: 17}}}
    - {shortcode: blowgun, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 60, skillBase: {value: 16}}}
    - {shortcode: agriculture, type: skill, system: {masteryLevel: 30, skillBase: {value: 11}}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 70, skillBase: {value: 9}}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 80, skillBase: {value: 13}}}
    - shortcode: animalcraft
      type: skill
      name: Ivashucraft (Animalcraft)
      system: {masteryLevel: 85, skillBase: {value: 13}}
    - {shortcode: law, type: skill, system: {masteryLevel: 28, skillBase: {value: 11}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 66, skillBase: {value: 13}}}
    - {shortcode: tarotry, type: skill, system: {masteryLevel: 40, skillBase: {value: 12}}}
    - {shortcode: ilvirbaptism, type: invocation}
    - {shortcode: ilvirblessing, type: invocation}
    - {shortcode: ilvircommune, type: invocation}
    - {shortcode: ilvirliturgy, type: invocation}
    - {shortcode: ilvirmarriage, type: invocation}
    - {shortcode: ilvirpassageofthesoul, type: invocation}
    - name: Labour of Chuchlaen
      type: invocation
      data: {icon: harn-none-icon-ilvir}
      system: {diety: Ilvir, circle: 2}
    - {shortcode: vlastatears, type: invocation}
    - {shortcode: bellowoftheaklash, type: invocation}
    - {shortcode: ivashusong, type: invocation}
    - {shortcode: ilvirdivination, type: invocation}
    - name: Succour of Bakyn
      type: invocation
      data: {icon: harn-none-icon-ilvir}
      system: {diety: Ilvir, circle: 4}
  system:
    species: human
    sunsign: nadai
    move: {base: 12}
    abilities:
      strength: {base: 7}
      stamina: {base: 11}
      dexterity: {base: 13}
      agility: {base: 17}
      intelligence: {base: 9}
      aura: {base: 12}
      will: {base: 14}
      eyesight: {base: 16}
      hearing: {base: 10}
      smell: {base: 15}
      voice: {base: 9}
      comeliness: {base: 12}
      morality: {base: 11}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 9}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 80}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 54}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook}
    - {model: commons-sohl-skill-dnce}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 96}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 80}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-ridg}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 27}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 80}}
    - {model: commons-sohl-skill-srvl}
    - {model: commons-sohl-skill-spirit}
    - {model: commons-sohl-skill-swim, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-thtcs}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 49}}
    - {model: commons-sohl-skill-bflkbite}
    - {model: commons-sohl-skill-bflkgrab}
    - {model: commons-sohl-skill-bflkheadbutt}
    - {model: commons-sohl-skill-bflkkick}
    - {model: commons-sohl-skill-limbblock}
    - {model: commons-sohl-skill-press}
    - {model: commons-sohl-skill-bflkpunch}
    - {model: commons-sohl-skill-trip}
    - {model: commons-sohl-mysticalability-sprt}
    - {model: commons-sohl-skill-lang, name: "Language: Ivashi", system: {masteryLevelBase: 80}}
    - model: commons-sohl-skill-lang
      name: "Language: Jarinese"
      system: {shortcode: languagejarinese, masteryLevelBase: 81}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: languageharnic, masteryLevelBase: 65}
    - {model: commons-sohl-skill-script, name: "Script: Khruni", system: {masteryLevelBase: 83}}
    - {model: commons-sohl-skill-agri, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-herb, system: {masteryLevelBase: 80}}
    - model: commons-sohl-skill-anmcft
      name: Ivashucraft (Animalcraft)
      system: {masteryLevelBase: 85}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-mysticalability-tarot, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {name: Ilvir, type: affiliation, system: {shortcode: ilvir, subType: divine}}
    - name: Ilvir
      type: skill
      system:
        subType: mystical
        shortcode: ilvir
        skillBaseFormula: sb(attr.wil, attr.rea)
        masteryLevelBase: 60
    - name: Baptism
      type: mysticalability
      system:
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
        levelBase: 2
    - name: Blessing
      type: mysticalability
      system:
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
        levelBase: 2
    - name: Commune
      type: mysticalability
      system:
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
        levelBase: 2
    - name: Liturgy
      type: mysticalability
      system:
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
        levelBase: 2
    - name: Marriage
      type: mysticalability
      system:
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
        levelBase: 2
    - name: Passage of the Soul
      type: mysticalability
      system:
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
        levelBase: 2
    - name: Vlasta Tears
      type: mysticalability
      system:
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
        levelBase: 2
    - name: Bellow of the Aklash
      type: mysticalability
      system:
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
        levelBase: 3
    - name: Ivashu Song
      type: mysticalability
      system:
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
        levelBase: 3
    - name: Divination
      type: mysticalability
      system:
        subType: divineincantation
        assocSkillCode: ilvir
        assocAffiliationCode: ilvir
        levelBase: 4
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
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 3
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Upper Arm
            shortcode: rupaloc
            bodyPartCode: rarmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Elbow
            shortcode: relbloc
            bodyPartCode: rarmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Forearm
            shortcode: rfraloc
            bodyPartCode: rarmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Hand
            shortcode: rhandloc
            bodyPartCode: rarmpart
            bleedingSusceptibility: none
            amputability: high
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Shoulder
            shortcode: lshldloc
            bodyPartCode: larmpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 3
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Upper Arm
            shortcode: lupaloc
            bodyPartCode: larmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Elbow
            shortcode: lelbloc
            bodyPartCode: larmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Forearm
            shortcode: lfraloc
            bodyPartCode: larmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Hand
            shortcode: lhandloc
            bodyPartCode: larmpart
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
            bleedingSusceptibility: medium
            amputability: low
            shockValue: 3
            probWeight: 40
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Knee
            shortcode: rkneeloc
            bodyPartCode: rlegpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Calf
            shortcode: rcalfloc
            bodyPartCode: rlegpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Foot
            shortcode: rfootloc
            bodyPartCode: rlegpart
            bleedingSusceptibility: none
            amputability: medium
            shockValue: 2
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Thigh
            shortcode: lthghloc
            bodyPartCode: llegpart
            bleedingSusceptibility: medium
            amputability: low
            shockValue: 3
            probWeight: 40
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Knee
            shortcode: lkneeloc
            bodyPartCode: llegpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Calf
            shortcode: lcalfloc
            bodyPartCode: llegpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Foot
            shortcode: lfootloc
            bodyPartCode: llegpart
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

![[fff6031|Mansu Quig]]{float=top-left}

**Apparent Age**: Elderly
**Culture**: Jarin
**Social Class**: Freeman (unguilded)
**Height**: 5 ft 5 in
**Frame**: Medium
**Weight**: 150 lb
**Appearance**: Average
**Hair Colour**: Red and gray
**Eye Colour**: Hazel
**Voice**: Average
**Obvious Medical Traits**: Left handed
**Apparent Occupation**: Ilviran Priest
**Apparent Wealth**: Little
**Weapons**: None
**Armor**: None
**Companions**: None
**Other obvious features**: Musty smell

# Dossier {#dossier}

**Title**: FFF 603-1 Priest Ilvir
**Birthday**: 13 Agrazhar 667
**Appearance**: Age 52, height 5' 5", medium frame, weight 150 lb, size 6, average appearance, fair complexion, red & grey hair, hazel eyes
**Medical/Psyche**: None
**Size**: 6
**Armor**: Leather sandals, cloth robes, Dagger, concealed short blowgun and darts.
**Other Equipment**:
**Valuables**: 19d in silver in a money pouch
**Notes**:

## Biography

Esoterica: Amulet of Truthsense—as the Common Invocation III Truthsense, always as CS result (20 charges remaining). Belt of Tave—a belt made from giant snakeskin gathered in the pit of Araka-Kalai. When worn next to the wearer's skin, this belt provides a +5 to Endurance. The wearer always has a musty odour.

Glik-Lar: Once destined for the Pamesani games, Glik-Lar is PolanTekek freed by Mansu Quig. Since then, the creature has aided him by making Ivashu hunting parties disappear. Modify Polan-Tekek as follows: Awareness 90, Stealth 70, Initiative 70, Dodge 65, Club 80, Broadsword 80. Add leather over torso, legs and arms, from wearing animal hides.

There are many clerics of Ilvir wandering throughout Harn. Mansu Quig appears to be a typical member of the lot, poor, slightly crazy and prone to ranting. In his more lucid moments he claims to be a member of the Order of the Yellow Hand and searches through the records of other temples for obscure references. Few pay any attention to him. The truth is more sinister indeed. Mansu Quig did start as a member of the Order of the Yellow Hand, but has not been in Tashal for over 20 years. In 699, he left on a pilgrimage to Araka-Kalai and never returned. During his time at Araka-Kalai, Mansu became a disciple of Tave and joined the Dark Order [see ArakaKalai page 24]. He descended into the Pit of Ilvir in 703.

In 715, Mansu secretly emerged from the pit and travelled to western Harn. He is a "missionary", the Dark Order's main agent in the area. He is directly responsible for the various attacks on the "slavers" who capture Ivashu for the Pamesani games. Skilled at making a number of herbal poisons, Mansu favours the use of such on his blowgun darts.

Mansu uses his cover to visit the Ilviran temples in Shiran, Coranan, and Golotha to gather information regarding expeditions to capture Ivashu. He also receives information from other members of the Dark Order still working near Araka-Kalai. Mansu uses this information to arrange ambushes, "accidents" and liberate captured ivashu. Sometimes he participates directly, but his usual method is to act through intermediaries such as the PolanTekek, whom he rescued in 716. Currently, Mansu is coordinating a large operation designed to cause a major disruption to the Pamesani games in all three of its main venues (Golotha, Coranan and Shiran).

## Adventure Hooks

Day of the Vlasta. Mansu arranges the release of over twenty vlasta into the stands during the Coranan games, directly into the senatorial box. The PCs are chosen to find the culprit(s).

Counter Terrorists. Annoyed by the disruption in the games, the Agrikans give an ultimatum to the Orders of Seafarer Ibenis and Pia-Gardith. Deliver the ones responsible or have your temples burned to the ground. The PCs are hired by the desperate temples to find and stop the culprits. Sympathisers may warn Mansu.

The Hunters. A rare Polan-Tekek has been spotted in the woods nearby. The PCs are sent to capture the creature for the games. After the PCs spot the creature, an eyrie song fills the woods. Then it becomes a matter of who is hunting whom.

## Credits

This character is taken from "Friends, Foes, and Followers, Vol. 1" on Lythia.com (<https://www.lythia.com/game_aides/friends-foes-followers-volume-1/>), by Kerry Mould, with illustrations by Richard Luscheck and Juha Makkonen, and is "fanon", a derivative work of copyrighted material by Columbia Games Inc. and N. Robin Crossby.
