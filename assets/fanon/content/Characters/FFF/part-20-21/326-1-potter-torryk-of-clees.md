---
shortcode: torrykofclees
name: {full: Torryk of Clees}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [artisan]
  gender: male
  species: humanflk
  age: 42
  born: 577.1
  height: '6'' 2"'
  weight: 198 lbs
  frame: heavy
  appearance:
    eye_color: green
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [ilvir]}
  packFolder: fffguilded
  occupation: Potter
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 50, skillBase: {value: 12}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 57, skillBase: {value: 11}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 52, skillBase: {value: 11}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 42, skillBase: {value: 11}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 60, skillBase: {value: 13}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 54, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 34, skillBase: {value: 10}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 26, skillBase: {value: 10}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 35, skillBase: {value: 10}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 35, skillBase: {value: 10}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 70, skillBase: {value: 10}}
    - shortcode: ilvir
      type: skill
      system: {masteryLevel: 10, skillBase: {value: 10}, ritual: {piety: 25}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 42, skillBase: {value: 10}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 65, skillBase: {value: 14}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 68, skillBase: {value: 12}}}
    - {shortcode: bow, type: skill, system: {masteryLevel: 54, skillBase: {value: 13}}}
    - shortcode: bow
      type: skill
      name: Shortbow (Bow)
      system: {shortcode: shortbowbow, masteryLevel: 68, skillBase: {value: 13}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 62, skillBase: {value: 15}}}
    - shortcode: dagger
      type: skill
      name: Knife (Dagger)
      system: {shortcode: knifedagger, masteryLevel: 84, skillBase: {value: 15}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 57, skillBase: {value: 13}}}
    - shortcode: sword
      type: skill
      name: Shortsword (Sword)
      system: {shortcode: shortswordsword, masteryLevel: 74, skillBase: {value: 13}}
    - {shortcode: ceramics, type: skill, system: {masteryLevel: 78, skillBase: {value: 15}}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 56, skillBase: {value: 12}}}
    - {shortcode: glassworking, type: skill, system: {masteryLevel: 35, skillBase: {value: 13}}}
    - {shortcode: hunting, type: skill, system: {masteryLevel: 51, skillBase: {value: 11}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 49, skillBase: {value: 12}}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 38, skillBase: {value: 11}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 60, skillBase: {value: 13}}}
    - {shortcode: WTunic, type: armorgear}
    - {shortcode: WLeg, type: armorgear}
    - {shortcode: LtShoe, type: armorgear}
    - {shortcode: Kni, type: weapongear, system: {assocSkill: "Knife (Dagger)"}}
    - {shortcode: LtCap, type: armorgear}
    - {shortcode: LtVest, type: armorgear}
    - {shortcode: ShrtSwd, type: weapongear, system: {assocSkill: "Shortsword (Sword)"}}
    - {shortcode: SBw, type: weapongear, system: {assocSkill: "Shortbow (Bow)"}}
    - {shortcode: quiversmsh, type: miscgear}
    - {shortcode: ArwSbw, type: missilegear, system: {assocSkill: "Shortbow (Bow)", quantity: 24}}
    - {shortcode: beltpouchl3, type: containergear}
    - {shortcode: pence, type: miscgear, system: {quantity: 1469}}
    - {shortcode: pursebuckram, type: containergear, name: Coin purse}
  system:
    species: human
    sunsign: lado
    move: {base: 12}
    abilities:
      strength: {base: 10}
      stamina: {base: 14}
      dexterity: {base: 15}
      agility: {base: 12}
      intelligence: {base: 11}
      aura: {base: 11}
      will: {base: 9}
      eyesight: {base: 14}
      hearing: {base: 11}
      smell: {base: 10}
      voice: {base: 9}
      comeliness: {base: 9}
      morality: {base: 13}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 15}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 7}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 9}}
    - {model: sohl-sohl-skill-archery, system: {masteryLevelBase: 61}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 54}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 50}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 35}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 42}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 34}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 52}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 69}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 68}}
    - {model: sohl-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 35}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 42}}
    - {model: sohl-sohl-skill-srvl, system: {masteryLevelBase: 49}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 60}}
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
      system: {shortcode: langharnic, masteryLevelBase: 70}
    - {model: sohl-sohl-skill-cmcs, system: {masteryLevelBase: 78}}
    - {model: sohl-sohl-skill-glas, system: {masteryLevelBase: 35}}
    - {model: sohl-sohl-skill-trak, system: {masteryLevelBase: 38}}
    - {model: sohl-sohl-armorgear-wtunic}
    - {model: sohl-sohl-armorgear-wleg}
    - {model: sohl-sohl-armorgear-ltshoe}
    - {model: sohl-sohl-weapongear-kni}
    - {model: sohl-sohl-armorgear-ltcap}
    - {model: sohl-sohl-armorgear-ltvest}
    - {model: sohl-sohl-weapongear-shrtswd}
    - {model: sohl-sohl-containergear-quiversmsh}
    - {model: sohl-sohl-containergear-beltpouchl3}
    - {model: sohl-sohl-miscgear-pence, system: {quantity: 1469}}
    - {model: sohl-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Ilvir, type: affiliation, system: {shortcode: ilvir, subType: divine}}
    - name: Ilvir
      type: skill
      system:
        subType: mystical
        shortcode: ilvir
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
**Social Class**: Freeman (guilded)
**Height**: 6 ft 2 in
**Frame**: Heavy
**Weight**: 198 lb
**Appearance**: Average
**Hair Colour**: Brown
**Eye Colour**: Green
**Voice**: Average
**Obvious Medical Traits**: None
**Apparent Occupation**: Potter
**Apparent Wealth**: Moderate
**Weapons**: Knife
**Armour**: None
**Companions**: Two apprentices and a brown and white dog
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 326-1 Potter
**Birthday**: 1 Nuzyael 577 (Lado)
**Appearance**: Age 42, height 6’ 2”, heavy frame, weight 198 lb, average appearance, medium complexion, brown hair, green eyes Phys. Other
**Medical/Psyche**: None
**Size**: 7
**Languages**: Hârnic 10/70
**Religion**: Ritual: Ilvir 10/10; Piety: 25
**Armor**: Average quality wool long sleeve tunic and leggings, leather shoes, knife. Add leather cap and vest, shortsword, shortbow, and quiver (w/24 arrows) if he has time to prepare
**Other Equipment**: Belt pouch
**Valuables**: 29d in silver in a money pouch. 1440d buried in six clay pots under the floorboards of his bedroom.
**Notes**: Torryk has a medium sized brown dog with white feet named Boots. He has trained him to retrieve ducks he has shot with his bow. Boots goes everywhere with Torryk.

## Biography

Torryk was born in Chybisa to an Ilviran family. He trained as a potter, later
taking over his father’s franchise. He fell in love and was happily married.
Tragically, his wife died in childbirth less than two years later, along with
their stillborn daughter. Before he buried their bodies, he severed the top
joints of their fore and little fingers. He turned over the franchise to his
cousin, sold everything he owned and set out on a pilgrimage.

Upon arriving in Araka-Kalai, he travelled through the Gates of Conception to
the fifth stone. Then, with the help of some more experienced pilgrims, he
explored some of the upper caverns. In the Gallery Tunnel, he placed the
fingertips of his wife and daughter on the ossuary. His pilgrimage complete he
had no idea what to do next.

As his money started to run out, Torryk decided to follow his training. He found
a claypit and started to make pottery. The pots sold well, but it was when he
started to make small souvenirs that his business, auspiciously named the “House
of Claws,” really became successful. He was able to have a solid house built and
constructed a proper kiln. Eventually he became so busy, he took on two Jarin
apprentices, brother and sister Kenir and Daela, refugees from Lorkin in Orbaal.

Torryk sells a bewildering variety of Ilviran souvenirs. When he invests the
time and focus in a project, his artistry and skill shines through. Some of his
best works are sacred objects blessed by the temple clerics. However, he has
grown bored with the mementos he typically produces for sale to pilgrims,
resulting in some truly tacky and dubious trash. Despite this, demand for his
wares is high. His apprentices, fortunately, are more consistent; the brother
and sister also produce many of the more practical pottery items needed by the
community.

Living next to the Protector of Ochrynn, Torryk could hardly evade militia
duties. He is an average archer, but prefers stalking ducks to practicing with
the other villagers. Still, the hunting has improved his bowmanship.

## Adventure Hooks

Unexplored Tunnel. While out hunting, Torryk stubbled across a tunnel with
markings and artefacts that look like they haven’t been touched in hundreds of
years. He thinks there might be treasure or relics further inside. To avoid
having them confiscated by the abbot, he is looking for outsiders to help him
explore the tunnel.

Let’s Get Out Of Here. Torryk has made a sizeable profit selling overpriced
souvenirs to pilgrims. He is tired of living in the middle of the wilderness. He
is looking for sturdy and trustworthy folks to travel with back to civilization.
He is going the same direction as the PCs and asks to join their party.

## Credits

This character is taken from "Friends, Foes, and Followers, Parts 20-21" on
Lythia.com (Writer: Rob Barnes, Kerry Mould; Artist: Richard Luschek; Layout:
Kerry Mould; Art Sponsor: Tom Rodriguez), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 69 is the mean of the HM3 weapon skills Dagger 62, Knife (Dagger) 84,
  Sword 57, Shortsword (Sword) 74.
- Archery 61 is the mean of the HM3 bow skills Bow 54, Shortbow (Bow) 68.
- Ritual Ilvir 10 as a mystical skill, beside the Ilvir affiliation. Piety 25
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 35 as
  Discourse; Bow 54 as Archery; Shortbow (Bow) 68 as Archery.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 57, Oratory
  26, Unarmed 65, Hunting 51, Weatherlore 60.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Shortbow, Arrow
  (Shortbow).
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
