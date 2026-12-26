---
shortcode: dubetheporter
name: {full: Dube the Porter}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [entertainer]
  gender: male
  species: humanflk
  age: 20
  born: 700.84
  height: '5'' 8"'
  weight: 153 lbs
  frame: medium
  appearance:
    eye_color: blue
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [peoni]}
  packFolder: fffunguilded
  affiliations: {fffbaggagetrain: {rank: 1}}
  occupation: Labourer/Porter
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 44, skillBase: {value: 11}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 36, skillBase: {value: 9}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 16, skillBase: {value: 8}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 61, skillBase: {value: 11}}
    - shortcode: peoni
      type: skill
      system: {masteryLevel: 10, skillBase: {value: 10}, ritual: {piety: 21}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 60, skillBase: {value: 12}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 47, skillBase: {value: 13}}}
    - shortcode: axe
      type: skill
      name: Hatchet (Axe)
      system: {shortcode: hatchetaxe, masteryLevel: 54, skillBase: {value: 13}}
    - {shortcode: club, type: skill, system: {masteryLevel: 51, skillBase: {value: 12}}}
    - shortcode: club
      type: skill
      name: Stick (Club)
      system: {shortcode: stickclub, masteryLevel: 62, skillBase: {value: 12}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 44, skillBase: {value: 11}}}
    - shortcode: dagger
      type: skill
      name: Knife (Dagger)
      system: {shortcode: knifedagger, masteryLevel: 55, skillBase: {value: 11}}
    - {shortcode: sling, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - shortcode: sling
      type: skill
      name: Staff sling (Sling)
      system: {shortcode: staffslingsling, masteryLevel: 71, skillBase: {value: 11}}
    - {shortcode: animalcraft, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 27, skillBase: {value: 9}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 30, skillBase: {value: 10}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 36, skillBase: {value: 9}}}
    - name: Cloth Shirt
      type: armorgear
      system:
        material: Cloth
        locations: [Forearm, Elbow, Upper Arm, Shoulder, Thorax, Abdomen]
        protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    - {shortcode: CLeg, type: armorgear}
    - name: Crude fur cloak
      type: armorgear
      system:
        material: ""
        locations: [Upper Arm, Shoulder, Thorax, Abdomen, Hip]
        isEquipped: false
    - {shortcode: CHood, type: armorgear, system: {isEquipped: false}}
    - {shortcode: LtShoe, type: armorgear}
    - {shortcode: Kni, type: weapongear, system: {assocSkill: "Knife (Dagger)"}}
    - {shortcode: SlngStf, type: weapongear, system: {assocSkill: "Staff sling (Sling)"}}
    - {shortcode: beltpouchl3, type: containergear}
    - {shortcode: pence, type: miscgear, system: {quantity: 10}}
    - {shortcode: Hcht, type: weapongear, system: {assocSkill: "Hatchet (Axe)"}}
    - name: Stick
      type: weapongear
      system: {weight: 2, weaponQuality: 9, blunt: 2, assocSkill: "Stick (Club)"}
  system:
    species: human
    sunsign: feniri
    move: {base: 11}
    abilities:
      strength: {base: 12}
      stamina: {base: 15}
      dexterity: {base: 11}
      agility: {base: 12}
      intelligence: {base: 6}
      aura: {base: 6}
      will: {base: 14}
      eyesight: {base: 10}
      hearing: {base: 12}
      smell: {base: 10}
      voice: {base: 12}
      comeliness: {base: 7}
      morality: {base: 13}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 15}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 7}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 6}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 6}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 16}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 12}}
    - {model: sohl-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 55}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 33}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 52}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 52}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 60}}
    - {model: sohl-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 65}}
    - {model: sohl-sohl-skill-srvl, system: {masteryLevelBase: 30}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 44}}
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
      system: {shortcode: langharnic, masteryLevelBase: 61}
    - {model: sohl-sohl-skill-slng, system: {masteryLevelBase: 55}}
    - model: sohl-sohl-skill-slng
      name: Staff sling (Sling)
      system: {shortcode: slngstaffslingsling, masteryLevelBase: 71}
    - {model: sohl-sohl-skill-anmcft, system: {masteryLevelBase: 52}}
    - {model: sohl-sohl-armorgear-cleg}
    - {model: sohl-sohl-armorgear-chood}
    - {model: sohl-sohl-armorgear-ltshoe}
    - {model: sohl-sohl-weapongear-kni}
    - {model: sohl-sohl-weapongear-slngstf}
    - {model: sohl-sohl-containergear-beltpouchl3}
    - {model: sohl-sohl-miscgear-pence, system: {quantity: 10}}
    - {model: sohl-sohl-weapongear-hcht}
    - {name: Peoni, type: affiliation, system: {shortcode: peoni, subType: divine}}
    - name: Peoni
      type: skill
      system:
        subType: mystical
        shortcode: peoni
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
**Apparent Age**: Adult
**Culture**: Feudal
**Social Class**: Serf
**Height**: 5 ft 4 in
**Frame**: Scant
**Weight**: 110 lb
**Appearance**: Plain
**Hair Colour**: Brown
**Eye Colour**: Blue
**Voice**: Average
**Obvious Medical Traits**: Pox marks
**Apparent Occupation**: Porter
**Apparent Wealth**: Little
**Weapons**: Hatchet, knife, stick, staff sling
**Armour**: Cloth, fur cloak
**Companions**: Baggage train
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 410-3 Labourer Porter
**Birthday**: 24 kelen 700 (Feniri)
**Appearance**: Age 20, height 5’ 8”, medium frame, weight 153 lb, plain appearance, medium complexion, brown hair, blue eyes
**Medical/Psyche**: Pox marks, Dyslexia
**Size**: 4
**Languages**: Hârnic 11/61
**Religion**: Peoni Ritual: 10/10; Piety: 21
**Armor**: Wool shirt and trousers, Crude fur cloak with hood; Leather shoes; Knife, stick, staff sling
**Other Equipment**: Belt pouch
**Valuables**: 10d in silver
**Notes**:

## Biography

Labourer/Porter

Dube was born the second child of slave farmers near Trevorman, Rethem. He was
born to an alcoholic and abusive mother and father. Simple-minded and
malnourished; his parents sold him to a travelling merchant as a porter in his
youth. Dube grew up as a slave porter in Golotha from his 6th year until his
early teens. The merchant eventually tired of his dimwittedness and sold him to
a passing Copper Hook baggage train that needed an additional porter. He has
been with the Copper Hooks baggage trains ever since.

Dube is a hard worker who does precisely what he is told but requires much
supervision if the task is more than carrying heavy baggage. He gets along well
with the other baggage train members, shows Agrikan's deference, and gained some
respect from the baggage train security, the Roughnecks, from when Dube saved a
Copper Hook soldier from quicksand in the Tesien Moor. While the Roughnecks
harass and razz Dube, they will not tolerate any mean-spirited harassment by
outsiders.

Dube is close friends with the cook Shain of Vemersi and the mute “Foulk the
Loud.” He's watched over by Ebon of Vastin, the laundress, who acts like a
protective big sister. Dube allows Ebon to hold onto what little money he earns.
She doles out cash for his wants and needs and ensures that Uthena of Lyrken,
the camp follower, does not take advantage of Dube. Uthena treats him with love
and hate like the mean sister he never had.

Dube enjoys his time with the animals, particularly the mastiffs, whom he sneaks
small meat treats. The mastiffs are Dube´s biggest fans and would protect him
with their lives, except when under the direct control of the dog handlers.
Izzy, the Roughnecks' dog handler, allows Dube time with the dogs but does not
allow him to interfere with their work.

## Adventure Hooks

He’s our idiot: You don’t get to mock Dube; only we are allowed to do that. In
an inn, Dube is harassed by several "ne'er-do-wells." It has come to the
attention of several Copper Hook soldiers who are starting to stand and move
towards the "ne'er-do-wells." Most others in the inn are making room for the
Hook or departing the inn itself.

Damaged cart: While travelling on the main road, the PCs come across a heavily
loaded cart with one wheel damaged and sitting lopsided. A short, thin man leans
against this cart, picking his nose, with a large mastiff lying at his feet. If
approached, he’ll tell them his name is Dube, and he is not to move from that
spot. If the PCs approach aggressively, the Mastiff will stand and growl
menacingly.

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
- Melee 52 is the mean of the HM3 weapon skills Axe 47, Hatchet (Axe) 54, Club
  51, Stick (Club) 62, Dagger 44, Knife (Dagger) 55.
- Ritual Peoni 10 as a mystical skill, beside the Peoni affiliation. Piety 21
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 33 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 70, Oratory
  16, Unarmed 48, Foraging 27, Weatherlore 36.
- HM3 gear with no SoHL counterpart, left off the sheet: Cloth Shirt, Crude fur
  cloak, Stick.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
