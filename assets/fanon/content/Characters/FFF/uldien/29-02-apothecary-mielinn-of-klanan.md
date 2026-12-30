---
shortcode: mielinnofklanan
name: {full: Mielinn of Klanan}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [healer]
  gender: female
  species: humanflk
  height: '5'' 4"'
  weight: 137 lbs
  frame: medium
  appearance: {eye_color: brown, hair_color: white, complexion: [], extra_features: []}
  harnworld: {realm: "", ritual: [peoni]}
  packFolder: fffguilded
  occupation: Apothecary
  items:
    - {key: wdress, model: commons-note-armorgear-wdress}
    - {key: wclk, model: commons-note-armorgear-wclk}
    - {key: lcowl, model: commons-note-armorgear-lcowl}
    - {key: kni, model: commons-note-weapongear-kni}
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
    - {shortcode: jumping, type: skill, system: {masteryLevel: 45, skillBase: {value: 9}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 44, skillBase: {value: 11}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 28, skillBase: {value: 14}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 85, skillBase: {value: 15}}
    - shortcode: language
      type: skill
      name: "Language: Emela"
      system: {shortcode: languageemela, masteryLevel: 45, skillBase: {value: 15}}
    - shortcode: language
      type: skill
      name: "Language: Taelda"
      system: {shortcode: languagetaelda, masteryLevel: 60, skillBase: {value: 15}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 98, skillBase: {value: 14}}
    - shortcode: script
      type: skill
      name: "Script: Khruni"
      system: {shortcode: scriptkhruni, masteryLevel: 84, skillBase: {value: 14}}
    - shortcode: peoni
      type: skill
      system: {masteryLevel: 30, skillBase: {value: 15}, ritual: {piety: 245}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 45, skillBase: {value: 9}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: alchemy, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - shortcode: lore
      type: skill
      name: Arcane (Lore)
      system: {masteryLevel: 30, skillBase: {value: 15}}
    - {shortcode: brewing, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 84, skillBase: {value: 14}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 85, skillBase: {value: 17}}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 90, skillBase: {value: 18}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - shortcode: textilecraft
      type: skill
      name: Sewing (Textilecraft)
      system: {masteryLevel: 42, skillBase: {value: 14}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {name: Undergarments, type: miscgear, system: {quantity: 1}}
    - {name: Large herb-collecting bag, type: miscgear, system: {quantity: 1}}
    - {name: Medical supplies, type: miscgear, system: {quantity: 1}}
  system:
    species: human
    sunsign: ulandus
    move: {base: 8}
    abilities:
      strength: {base: 8}
      stamina: {base: 15}
      dexterity: {base: 13}
      agility: {base: 10}
      intelligence: {base: 15}
      aura: {base: 14}
      will: {base: 16}
      eyesight: {base: 14}
      hearing: {base: 9}
      smell: {base: 15}
      voice: {base: 13}
      comeliness: {base: 13}
      morality: {base: 15}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 13}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 84}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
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
      system: {shortcode: langharnic, masteryLevelBase: 85}
    - model: commons-sohl-skill-lang
      name: "Language: Emela"
      system: {shortcode: langemela, masteryLevelBase: 45}
    - model: commons-sohl-skill-lang
      name: "Language: Taelda"
      system: {shortcode: langtaelda, masteryLevelBase: 60}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 98}
    - model: commons-sohl-skill-script
      name: "Script: Khruni"
      system: {shortcode: scriptkhruni, masteryLevelBase: 84}
    - {model: commons-sohl-mysticalability-alch, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-brew, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-herb, system: {masteryLevelBase: 90}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 60}}
    - model: commons-sohl-skill-txtl
      name: Sewing (Textilecraft)
      system: {shortcode: txtlsewingtextilecraft, masteryLevelBase: 42}
    - {name: Peoni, type: affiliation, system: {shortcode: peoni, subType: divine}}
    - name: Peoni
      type: skill
      system:
        subType: mystical
        shortcode: peoni
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 30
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

**Name**: Mielinn of Klanan
**Species**: Human
**Sex**: Female
**Apparent Age**: Early sixties
**Culture**: Feudal
**Nationality (or Tribe)**: Kaldoric
**Social Class**: Guildsman
**Height**: 5 ft 4 in
**Frame**: Average
**Weight**: 137 lbs
**Appearance**: Attractive
**Hair Colour**: White
**Eye Colour**: Brown
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Apothecary
**Apparent Wealth**: Well-off
**Weapons**: Knife
**Armor**: None
**Companions**: None
**Other obvious features**: Smiles a lot

# Dossier {#dossier}

**Title**: FFF 29-02 Apothecary
**Sunsign**: Ulandus
**Languages**: Hârnic 15/85, Emela 15/45, Taelda 15/60
**Scripts**: Lakise 14/98, Khruni 14/84
**Religion**: Ritual: Peoni 15/30, Piety: 245
**Armor**: Sturdy woolen dress & cloak, linen hood & undergarments, large herb-collecting bag, medical supplies; knife

## Biography

Old Mielinn is a welcome sight throughout the Barony of Uldien. She regularly
walks her rounds collecting herbs to use in her medicines – and the locals know
that her concoctions are the best. Quite often she even lowers her prices for
the poor and needy who could not otherwise afford the expensive balms. The
children also are very happy to see her, because the kind old lady always has
some of her home-made herbal candies for them.

The devout Peonian's charity does not sit well with everyone, though. The
Mangai, especially the apothecaries in Shebra, Fisen, and Getha are angry with
her discounts and fear that their own business might suffer. Only the support of
Crinnida of Bassill, the apothecary of Kiban and syndic of Balimshire, who
shares her charitable views, has saved Mielinn from guild censure so far. She
feels dutibound to ease the suffering all around and would not desist anyway.
Her relationship with the Peoni temple in Uldien is strong though, and Baroness
Serli Ubael also supports the old apothecary, whose medicines have often
mitigated her own pains.

Mielinn also has some other unusual allies. Fifteen years ago, she was woken in
the middle of the night by cloaked and hooded strangers who had stealthily
invaded her bedchamber. They were fenlanders (see the article by Peter Leitch at
<http://www.lythia.com/2008/01/fenlanders/>) sent by their village to ask for her
help. Their valkar (village reeve) was suffering from a strange illness and was
feared to die soon. Not hesitating for a single moment, Mielinn grabbed her
medical bag and followed the strangers into the fens. Luckily for them, she
recognized the tell-tale signs of an outbreak of Anoth Plague, and together with
a Peonian Ebasethe ministering to the fenlanders, was able to quell the plague
in its initial stages before it could spread throughout the community. Since
then she has kept up her clandestine relations with the reclusive outlaws,
visiting the fens several times a year to help out with her medicine and
receiving rare herbs collected by the fenlanders in return. Many of them see her
as their saviour and would go to great lengths to protect her. Woe to anyone who
messes with the kind old lady...

## Adventure Hooks

Pssst! Over here! While walking in the vicinity of Uldien town, the PCs are
hailed by strange men dressed in hides and leather, hiding in a bush. They are
fenlanders once again sent to Mielinn with a call for help, but cannot approach
her apothecary unseen since Sir Selvos has doubled the patrols to safeguard
against brigands. They want the PCs to pass a message to Mielinn to come to them
with her medical supplies and would be very grateful for their help. This might
be a good chance to introduce the reclusive fenlanders to the PCs and allow them
to make some new friends.

A gentle reminder: While traveling through the woods near Uldien, the PCs hear
nasty laughter and insults, mixed in with an old woman's gentle voice praying to
Peoni for help. If they investigate the noise, they come upon two hoodlums hired
by the apothecary of Shebra to deliver a not so gentle warning to Mielinn. They
are just about to rough her up and this would be a good chance to save the
well-respected apothecary and garner the goodwill of many locals (on both banks
of the Nephen river).

## Credits

This character is taken from "Friends, Foes, and Followers, Uldien" on
Lythia.com (Author: Bernhard Bihler; Artist: Bernhard Bihler), and is "fanon", a
derivative work of copyrighted material by Columbia Games Inc. and N. Robin
Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 39 is the mean of the HM3 weapon skills Dagger 39.
- Ritual Peoni 30 as a mystical skill, beside the Peoni affiliation. Piety 245
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 60 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Oratory 28, Unarmed
  36, Arcane (Lore) 30, Foraging 85, Weatherlore 60.
- HM3 gear with no SoHL counterpart, left off the sheet: Undergarments, Large
  herb-collecting bag, Medical supplies.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
