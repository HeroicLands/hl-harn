---
shortcode: aedelbertthefair
name: {full: Aedelbert the Fair}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [warrior]
  gender: male
  species: humanflk
  age: 22
  born: 697.136
  height: '5'' 7"'
  weight: 134 lbs
  frame: light
  appearance:
    eye_color: hazel
    hair_color: blonde
    skin_color: light
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [peoni]}
  packFolder: fffmilitary
  affiliations: {fffwulfricsraiders: {rank: 1}}
  occupation: Mercenary (MF)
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 78, skillBase: {value: 13}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 77, skillBase: {value: 11}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 66, skillBase: {value: 11}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 66, skillBase: {value: 11}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 60, skillBase: {value: 10}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 22, skillBase: {value: 11}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 30, skillBase: {value: 10}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 71, skillBase: {value: 11}}
    - shortcode: language
      type: skill
      name: "Language: Ivinian"
      system: {shortcode: languageivinian, masteryLevel: 58, skillBase: {value: 11}}
    - shortcode: peoni
      type: skill
      system: {masteryLevel: 12, skillBase: {value: 12}, ritual: {piety: 19}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 67, skillBase: {value: 11}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 93, skillBase: {value: 13}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 64, skillBase: {value: 12}}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 84, skillBase: {value: 14}}}
    - {shortcode: bow, type: skill, system: {masteryLevel: 50, skillBase: {value: 12}}}
    - shortcode: bow
      type: skill
      name: Shortbow (Bow)
      system: {shortcode: shortbowbow, masteryLevel: 60, skillBase: {value: 12}}
    - {shortcode: club, type: skill, system: {masteryLevel: 79, skillBase: {value: 13}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 53, skillBase: {value: 13}}}
    - shortcode: shield
      type: skill
      name: Roundshield (Shield)
      system: {shortcode: roundshieldshield, masteryLevel: 66, skillBase: {value: 13}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 58, skillBase: {value: 16}}}
    - shortcode: sword
      type: skill
      name: Falchion (Sword)
      system: {shortcode: falchionsword, masteryLevel: 76, skillBase: {value: 16}}
    - {shortcode: lockcraft, type: skill, system: {masteryLevel: 73, skillBase: {value: 12}}}
    - {shortcode: piloting, type: skill, system: {masteryLevel: 28, skillBase: {value: 12}}}
    - {shortcode: seamanship, type: skill, system: {masteryLevel: 56, skillBase: {value: 13}}}
    - {shortcode: PlHHelm, type: armorgear}
    - {shortcode: QTnc, type: armorgear}
    - {shortcode: MByr, type: armorgear}
    - {shortcode: SBw, type: weapongear, system: {assocSkill: "Shortbow (Bow)"}}
    - {shortcode: quiversmsh, type: miscgear}
    - {shortcode: ArwSbw, type: missilegear, system: {quantity: 24}}
    - {shortcode: Falcn, type: weapongear, system: {assocSkill: "Falchion (Sword)"}}
    - {shortcode: Dgr, type: weapongear}
    - shortcode: RndSh
      type: weapongear
      system: {piercing: -1, assocSkill: "Roundshield (Shield)"}
    - {shortcode: beltpouchl3, type: containergear}
    - {shortcode: pence, type: miscgear, system: {quantity: 14}}
    - {shortcode: pursebuckram, type: containergear, name: Coin purse}
  system:
    species: human
    sunsign: angberelius
    move: {base: 12}
    abilities:
      strength: {base: 13}
      stamina: {base: 9}
      dexterity: {base: 13}
      agility: {base: 12}
      intelligence: {base: 12}
      aura: {base: 8}
      will: {base: 11}
      eyesight: {base: 11}
      hearing: {base: 10}
      smell: {base: 13}
      voice: {base: 10}
      comeliness: {base: 10}
      morality: {base: 10}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 8}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 6}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 10}}
    - {model: sohl-sohl-skill-archery, system: {masteryLevelBase: 55}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 66}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 78}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 33}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 67}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 60}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 69}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 64}}
    - {model: sohl-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 30}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 66}}
    - {model: sohl-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 48}}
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
      system: {shortcode: langharnic, masteryLevelBase: 71}
    - model: sohl-sohl-skill-lang
      name: "Language: Ivinian"
      system: {shortcode: langivinian, masteryLevelBase: 58}
    - {model: sohl-sohl-skill-lock, system: {masteryLevelBase: 73}}
    - {model: sohl-sohl-skill-pilt, system: {masteryLevelBase: 28}}
    - {model: sohl-sohl-skill-smsh, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-armorgear-plhhelm}
    - {model: sohl-sohl-armorgear-qtnc}
    - {model: sohl-sohl-armorgear-mbyr}
    - {model: sohl-sohl-containergear-quiversmsh}
    - {model: sohl-sohl-weapongear-falcn}
    - {model: sohl-sohl-weapongear-dgr}
    - {model: sohl-sohl-weapongear-rndsh}
    - {model: sohl-sohl-containergear-beltpouchl3}
    - {model: sohl-sohl-miscgear-pence, system: {quantity: 14}}
    - {model: sohl-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Peoni, type: affiliation, system: {shortcode: peoni, subType: divine}}
    - name: Peoni
      type: skill
      system:
        subType: mystical
        shortcode: peoni
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 12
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
**Height**: 5 ft 7 in
**Frame**: Light
**Weight**: 134 lb
**Appearance**: Average
**Hair Colour**: Blond
**Eye Colour**: Hazel
**Voice**: Average
**Obvious Medical Traits**: Ambidextrous
**Apparent Occupation**: Mercenary
**Apparent Wealth**: Little
**Weapons**: Falchion, short bow
**Armour**: Quilt and mail
**Companions**: Wulfric's Raiders
**Other obvious features**: Facial scar

# Dossier {#dossier}

**Title**: FFF 115-6 Mercenary
**Birthday**: 16 Laraine 697 (Angberelius)
**Appearance**: Age 22, height 5’ 7”, light frame, weight 134 lb, average appearance, light complexion, blonde hair, hazel eyes
**Medical/Psyche**: Ambidextrous, facial scar
**Size**: 5
**Languages**: Hârnic 11/71, Ivinian 11/58
**Religion**: Ritual: Peoni 12/12; Piety: 19
**Armor**: Plate half helm, quilt tunic, mail byrnie; shortbow and quiver w/24 arrows, falchion, dagger, roundshield
**Other Equipment**: Belt pouch
**Valuables**: 14d in silver in a money pouch.
**Notes**: Aedelbert suffered a severe (S3) slash to the face during the ambush at Ormaune Manor. He has recovered, but will bear the scar for the rest of his days. His left cheek is permanently numb and the skin and muscles didn't quite heal properly, twisting his smile.

## Biography

Mercenary - Medium Foot

Growing up a foundling in Golotha’s Arena Town, Aedelbert has always thought of
himself as lucky. After all, the old fisherman and his wife who had found him,
adopted him, and raised him, never followed through with their threats to sell
him to the slavers, much less the arena. Some call him “the foreigner” since his
blonde hair and light hazel eyes set him apart from the locals. He suspects his
father was Ivinian and his mother was a whore.

After the old man died, Aedelbert found work on the Kalphor Wharf as one of
Thorfinn of Zarainsen's longshoreman and smugglers. He proved himself adept and
ruthless with fists, club or dagger. After dealing with a few "problems" quickly
and quietly, Thorfinn offered him a position with his Marines. He took to it as
if born for it.

Aboard the Njehu’s Teeth, he learned fast. He answered to Wulfric [FFF 125-4]
the first mate. Hesitation meant a beating, or worse. Sargeir [FFF 125-5] taught
him the falchion, forcing him to fight every day until his arms ached. Vige [FFF
325-4] drilled him with the short bow, making him loose arrows at floating
barrels until he could hit a man at thirty paces. In battle, he learned quicker
still, cutting down foes or sinking shafts into their backs. At night he gambled
and drank with the other crewmen, laughing as if he’d known no another life.

In 716, Wulfric announced he had commissioned his own talbar, Lightning, and was
forming a new mercenary company. Sargeir and Vige announced they were going with
him. With no particular loyalty to Thorfinn, Aedelbert just shrugged and went
with the men he was already familiar with. He never forgot what it was like
living cold and poor with the old man and his wife. He thinks about them often,
especially since Wulfric's Raiders were ambushed and lost half its crew. Part of
him wants to remain loyal to the ship, but his ultimate priority is himself.

## Adventure Hooks

The Drowned Shrine. Wulfric's Raiders finds a stone idol jutting from the
riverbank, its eyes glinting like gold. A drunken deckhand vanishes in the
night. His body washes up days later, waterlogged, bloated, and covered in
strange carvings. Some of the crew want to leave, others want to dive for
riches. What will Aedelbert decide to do? Will he hide in the background or dive
into the river and risk waking whatever still waits below?

The Smuggler’s Betrayal. An old contact approaches Aedelbert with a desperate
offer. He’ll trade safe passage downriver for Aedelbert’s help in retrieving
stolen cargo. A rival pirate crew is already hunting for the same prize. Trapped
between enemies, Aedelbert must decide what to do. Should he convince the rest
of the crew and find riches or stay safe keep running from their enemies?

## Credits

This character is taken from "Friends, Foes, and Followers, Part 22" on
Lythia.com (Writer: Joe Adams; Artist: Richard Luschek; Layout: Kerry Mould; Art
Sponsor: Anders Bersten), and is "fanon", a derivative work of copyrighted
material by Columbia Games Inc. and N. Robin Crossby.

Special Acknowledgement: This illustration appears courtesy of Anders Bersten.
It is based on Ty Nilsson, who bears no similarity, except in appearance, to
this NPC.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 69 is the mean of the HM3 weapon skills Axe 84, Club 79, Dagger 65,
  Shield 53, Roundshield (Shield) 66, Sword 58, Falchion (Sword) 76.
- Archery 55 is the mean of the HM3 bow skills Bow 50, Shortbow (Bow) 60.
- Ritual Peoni 12 as a mystical skill, beside the Peoni affiliation. Piety 19
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 33 as
  Discourse; Bow 50 as Archery; Shortbow (Bow) 60 as Archery.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 77, Oratory
  22, Unarmed 93.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Shortbow, Arrow
  (Shortbow).
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
