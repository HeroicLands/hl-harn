---
shortcode: oonaofbeknyr
name: {full: Oona of Beknyr}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [commoner]
  gender: female
  species: humanflk
  age: 75
  born: 644.147
  height: '4'' 9"'
  weight: 115 lbs
  frame: medium
  appearance:
    eye_color: hazel
    hair_color: blonde
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [ilvir]}
  packFolder: fffunguilded
  occupation: Domestic
  items:
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - {key: beltpouchl3, model: commons-note-containergear-beltpouchl3}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 66}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 30, skillBase: {value: 8}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 50, skillBase: {value: 11}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 27, skillBase: {value: 7}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 29, skillBase: {value: 10}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 39, skillBase: {value: 10}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 47, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 50, skillBase: {value: 13}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 18, skillBase: {value: 11}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 49, skillBase: {value: 13}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 25, skillBase: {value: 10}}}
    - shortcode: language
      type: skill
      name: "Language: Jarinese"
      system: {masteryLevel: 63, skillBase: {value: 13}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {shortcode: languageharnic, masteryLevel: 53, skillBase: {value: 13}}
    - shortcode: ilvir
      type: skill
      system: {masteryLevel: 11, skillBase: {value: 11}, ritual: {piety: 77}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 51, skillBase: {value: 13}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 27, skillBase: {value: 8}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 29, skillBase: {value: 6}}}
    - shortcode: riding
      type: skill
      name: Mules (Riding)
      system: {masteryLevel: 37, skillBase: {value: 10}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 82, skillBase: {value: 13}}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 41, skillBase: {value: 13}}}
    - {shortcode: textilecraft, type: skill, system: {masteryLevel: 53, skillBase: {value: 10}}}
    - shortcode: textilecraft
      type: skill
      name: Needlecraft (Textilecraft)
      system: {shortcode: needlecrafttextilecraft, masteryLevel: 66, skillBase: {value: 10}}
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
    - {name: Gold rings, type: miscgear, system: {quantity: 2, notes: "92d & 104d"}}
    - {name: Jarin knotwork silver necklace, type: miscgear, system: {quantity: 1, value: 100}}
    - name: Buried in a cask in the back garden are several Clan Cysemet treasures worth £8+
      type: miscgear
      system: {quantity: 1}
  system:
    species: human
    sunsign: angberelius
    move: {base: 6}
    abilities:
      strength: {base: 9}
      stamina: {base: 7}
      dexterity: {base: 9}
      agility: {base: 6}
      intelligence: {base: 12}
      aura: {base: 10}
      will: {base: 16}
      eyesight: {base: 11}
      hearing: {base: 9}
      smell: {base: 15}
      voice: {base: 11}
      comeliness: {base: 10}
      morality: {base: 16}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 11}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 47}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 82}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 49}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 51}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 50}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 27}}
    - {model: commons-sohl-skill-melee, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 29}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, name: Mules (Riding), system: {masteryLevelBase: 37}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 25}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 29}}
    - {model: commons-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 39}}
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
      name: "Language: Jarinese"
      system: {shortcode: langjarinese, masteryLevelBase: 63}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 53}
    - {model: commons-sohl-skill-herb, system: {masteryLevelBase: 41}}
    - {model: commons-sohl-skill-txtl, system: {masteryLevelBase: 53}}
    - model: commons-sohl-skill-txtl
      name: Needlecraft (Textilecraft)
      system: {shortcode: txtlneedlecrafttextilecraft, masteryLevelBase: 66}
    - {model: commons-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Ilvir, type: affiliation, system: {shortcode: ilvir, subType: divine}}
    - name: Ilvir
      type: skill
      system:
        subType: mystical
        shortcode: ilvir
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 11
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
**Apparent Age**: Elderly
**Culture**: Feudal
**Social Class**: Freeman (unguilded)
**Height**: 4 ft 9 in
**Frame**: Medium
**Weight**: 115 lb
**Appearance**: Average
**Hair Colour**: Blonde
**Eye Colour**: Hazel
**Voice**: Average
**Obvious Medical Traits**: Arthritis
**Apparent Occupation**: Domestic
**Apparent Wealth**: Moderate
**Weapons**: None
**Armor**: None
**Companions**: Servant (Colum) and mule (Tyd)
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 417-6 Nursemaid
**Birthday**: 27 Larane 644 (Angberelius)
**Appearance**: Age 75, height 4’ 9”, medium frame, weight 115 lb, average appearance, medium complexion, blonde hair, hazel eyes
**Medical/Psyche**: Arthritis
**Size**: 5
**Languages**: Jarinese 13/63, Hârnic 13/53
**Religion**: Ritual: Ilvir 11/11; Piety: 77
**Armor**: Good quality cloth dress, leather shoes
**Other Equipment**: Belt pouch
**Valuables**: 66d in silver in a money pouch, two gold rings (92d & 104d), Jarin knotwork silver necklace (100d). Buried in a cask in the back garden are several Clan Cysemet treasures worth £8+
**Notes**: Oona has purchased a very gentle and well-trained mule named Tyd. He is equipped with a sidesaddle for her and large saddlebags for her supplies. A bedroll is tied over top. The Mistress of Acolytes of the Order of Sudelrynn recommended Colum, a sturdy teenager from a good Ilviran family, to act as her servant and lead her mule. The lad hopes to join the order as an acolyte when he returns. The salary from Oona will be a huge help to his family; he will get the opportunity to see Ilvir’s Pit. He has a wood axe for cutting firewood and protection.

## Biography

Oona is the second cousin of Leriel’s Trehaen. She arrived in mid-701 TR, alone
and seeking shelter with her distant relatives. Already in her fifties when she
arrived, Oona refuses to speak about her past with anyone outside the family.
She brought enough money to pay the couple for bed and board, with some to
spare. A bright, happy woman, her eyes betray a troubled past.

Based on when she arrived, the local gossips suggest that Oona is from Quimen;
they are correct. She was a nursemaid and domestic for Clan Cysemet. When word
reached the keep of the Order of the Crimson Dancer’s attack, she begged her
mistress for permission to go to be with her husband in Delmon. Fearful of what
was coming, the lady told her to go and flee with her husband into the hills.
She gave her several priceless clan treasures to take with her and protect.

Oona reached her home quickly. Her and her husband, Hynrae, quickly gathered
food and supplies and, with a few other families, headed into the mountains.
From a distance, they watched the fall of Quimen Keep and the murder of Clan
Cysemet. They were soon out of the reach of the Agrikans, but the crossing of
the Jahl Mountains was brutal. One by one, Ivashu, bears and wolves felled
members of their party. Her husband died fighting a rear guard to let them
escape a gargun hunting party. They finally reached the Fur Road near Fegyn.

As one of the last survivors of the keep in Quimen, Oona would be of great
interest to the Jarin Resistance and the Crimson Dancer. This is one of the
reasons she has kept her past a secret. She just wants to live out the rest of
her life in peace. A devout Ilviran, she is a regular parishioner at the temple
of Sudelrhynn.

## Adventure Hooks

Future of Jara. One of the treasures Oona took with her from Quimen was Brigyth
Cysemet, Rogryn’s infant daughter. She entrusted the baby to close friend, who
delivered her to an Uthriem Roliri woodsman and his wife to raise. Can the PCs
convince her to tell them what happened and where the girl is?

Final Pilgrimage. Oona wants to see Araka-Kalai before she dies. She has
purchased a mule and hired a sturdy servant to help her. She has enough funds to
buy herself a spot in the same caravan as the PCs. She gets to know them. An
excellent cook, she dotes on the PCs making sure they eat well.

Agents of Agrik. Crimson Dancer has discovered who Oona is and her connection to
the Cysemets. They have sent agents to kidnap her to extract the information.
The PCs see a feisty old woman trying (weakly) to fight off two evil-looking
younger women. Do they intervene?

## Credits

This character is taken from "Friends, Foes, and Followers, Parts 20-21" on
Lythia.com (Writers: Rob Barnes, Kerry Mould; Artist: Richard Luschek; Layout:
Kerry Mould; Art Sponsor: Rob Barnes), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgement: To the Columbia Games office manager, Penny Dalgliesh,
who bears no similarity, except in appearance, to this NPC.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Ritual Ilvir 11 as a mystical skill, beside the Ilvir affiliation. Piety 77
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 49 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 50, Oratory
  18, Unarmed 27.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Cloth Dress, Gold
  rings, Jarin knotwork silver necklace, Buried in a cask in the back garden are
  several Clan Cysemet treasures worth £8+.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
