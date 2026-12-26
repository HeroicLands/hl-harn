---
shortcode: gorrysoflunn
name: {full: "Gorrys of Lunn"}
type: being
subType: npc
tags: [draft]
data:
  icon: image-gorrysoflunnhead
  tokenIcon: image-gorrysoflunntok
  id: fZRVLT8T5B5iMxgN
  templatePriority: null
  archetypes: [woodsman]
  gender: male
  occupation: "Hunter"
  born: "699.27"
  height: '5'' 8"'
  weight: "153 lbs"
  frame: medium
  appearance:
    eye_color: hazel
    hair_color: red
    skin_color: dark
    complexion: [clear]
    extra_features: []
  packFolder: ashowerofsilver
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
    - name: Left Forearm
      type: armorlocation
      system:
        isFumble: true
        isAmputate: true
        impactType: forearm
        effectiveImpact.ei5: M1
        effectiveImpact.ei9: S2
        effectiveImpact.ei13: S3
        effectiveImpact.ei17: G4
        probWeight.high: 40
        probWeight.mid: 20
        probWeight.low: 30
    - name: Right Forearm
      type: armorlocation
      system:
        isFumble: true
        isAmputate: true
        impactType: forearm
        effectiveImpact.ei5: M1
        effectiveImpact.ei9: S2
        effectiveImpact.ei13: S3
        effectiveImpact.ei17: G4
        probWeight.high: 40
        probWeight.mid: 20
        probWeight.low: 30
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
    - {shortcode: stealth, type: skill, system: {masteryLevel: 44, skillBase: {value: 12}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 48, skillBase: {value: 11}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 20, skillBase: {value: 10}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 27, skillBase: {value: 9}}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 50, skillBase: {value: 10}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: peoni, type: skill, system: {masteryLevel: 13, skillBase: {value: 13}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - shortcode: bow
      type: skill
      name: Shortbow (Bow)
      system: {masteryLevel: 52, skillBase: {value: 13}}
    - {shortcode: fletching, type: skill, system: {masteryLevel: 28, skillBase: {value: 14}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 15, skillBase: {value: 15}}}
    - {shortcode: hidework, type: skill, system: {masteryLevel: 45, skillBase: {value: 14}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: textilecraft, type: skill, system: {masteryLevel: 30, skillBase: {value: 15}}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 85, skillBase: {value: 17}}}
    - shortcode: hunting
      type: skill
      name: Trapping (Hunting)
      system: {masteryLevel: 56, skillBase: {value: 13}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 72, skillBase: {value: 12}}
    - {shortcode: Dgr, type: weapongear}
    - {shortcode: SBw, type: weapongear}
    - {shortcode: Spr, type: weapongear}
    - {shortcode: LtCowl, type: armorgear}
    - {shortcode: LtTunic, type: armorgear}
    - {shortcode: LtLeg, type: armorgear}
    - {shortcode: LtGntl, type: armorgear}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: CTunic, type: armorgear}
    - {shortcode: ArwSbw, type: missilegear, name: Arrow (Shortbow), system: {quantity: 12}}
    - {shortcode: quiversmsh, type: miscgear}
    - {shortcode: bpchmd, type: containergear}
  system:
    species: human
    sunsign: ulandus
    move: {base: 50}
    abilities:
      strength: {base: 13}
      stamina: {base: 12}
      dexterity: {base: 14}
      agility: {base: 10}
      intelligence: {base: 12}
      aura: {base: 10}
      will: {base: 16}
      eyesight: {base: 13}
      hearing: {base: 10}
      smell: {base: 12}
      voice: {base: 9}
      comeliness: {base: 9}
      morality: {base: 12}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 16}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 8}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 9}}
    - {model: sohl-sohl-skill-archery, system: {masteryLevelBase: 52}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 39}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 63}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 50}}
    - {model: sohl-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 27}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 44}}
    - {model: sohl-sohl-skill-srvl, system: {masteryLevelBase: 45}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 52}}
    - {model: sohl-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: sohl-sohl-mysticalability-sprt}
    - model: sohl-sohl-skill-ritual
      name: "Peoni"
      system: {shortcode: peoni, masteryLevelBase: 13}
    - {model: sohl-sohl-skill-fltch, system: {masteryLevelBase: 28}}
    - {model: sohl-sohl-skill-herb, system: {masteryLevelBase: 15}}
    - {model: sohl-sohl-skill-hide, system: {masteryLevelBase: 45}}
    - {model: sohl-sohl-skill-txtl, system: {masteryLevelBase: 30}}
    - {model: sohl-sohl-skill-trak, system: {masteryLevelBase: 85}}
    - model: sohl-sohl-skill-lang
      name: "Language: Hârnic"
      system: {shortcode: langharnic, masteryLevelBase: 72}
    - {model: sohl-sohl-weapongear-dgr}
    - {model: sohl-sohl-weapongear-lbw50, name: "Shortbow"}
    - {model: sohl-sohl-weapongear-spr}
    - {model: sohl-sohl-armorgear-ltcowl}
    - {model: sohl-sohl-armorgear-lttunic}
    - {model: sohl-sohl-armorgear-lttrsr, name: "Leather Leggings"}
    - {model: sohl-sohl-armorgear-ltmntl, name: "Leather Gauntlets"}
    - {model: sohl-sohl-armorgear-ltcboot}
    - {model: sohl-sohl-armorgear-ctunic}
    - {model: sohl-sohl-projectilegear-arwstd, name: "Arrow", system: {quantity: 12}}
    - {model: sohl-sohl-containergear-quiversmsh}
    - {model: sohl-sohl-containergear-bpchmd}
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

**Apparent Age**: 20
**Culture**: Feudal
**Social Class**: Unguilded
**Height**: 5 feet 8 inches
**Frame**: Medium
**Weight**: 153 lbs.
**Appearance/Comeliness**: Dark complexion, Average comeliness
**Hair Color**: Red
**Eye Color**: Hazel
**Apparent Occupation**: Hunter
**Weapons**: Dagger, spear, shortbow
**Armour**: Cloth shirt, leather cowl, trousers, coat, guantlets, and boots

# Dossier {#dossier}

## Data

**Birthdate**: 27 Nuzyael 699
**Birthplace**: Yalen, Asolade Hundred, Oselshire, Kaldor
**Sibling Rank**: 1 of 5
**Parent(s)**: Offspring - Both Parents Living
**Parent Occupation**: Hideworker
**Estrangement**: Popular
**Clanhead**: Uncle

## Life Story

### Who am I?

You are Gorrys of Clan Lunn. You will be twenty-one years old this year. You
could have been a hideworker, like your father, but the outdoor life called to
you. You have been following your Uncle Barth into the woods since your early
teens, and have been taught to hunt, track and trap by him.

### Who are my family?

Your father is Halyr of Lunn, Master Hideworker of the village of Yalen. He tans
hides and makes shoes, boots and leather clothing. Your father made most of what
you wear. Your mother is Lelyn. You have two sisters. Tarissa is nearly nineteen
and betrothed to the woodcrafter’s apprentice. Mysha is seventeen, pretty, and
shy. You also have two brothers. Rayal is fifteen, unlike you he wanted to
follow your father’s profession, he has already left home. As is customary, he
has been apprenticed to another hideworker, in the village of Bory. Your
youngest brother is Takaryn, he is only seven.

### Where am I from?

You were born and raised in Yalen, in the Hundred of Asolade, in the Shire of
Osel, in the Kingdom of Kaldor. Yalen is a small village of only sixteen
households, plus the nobles up at the manor. Yalen lies on the south bank of the
mighty river Kald. It is a short (30 minute) walk to the town of Jedes. Your
family is one of four free families in the village; the others are the
woodcrafter, and two yeomen. The remaining residents are peasant farmers; good
folk in the main, but tied to the land. The Lord of Yalen Manor is now Sir Alarn
Orteyan. He inherited the fief over the winter, on the death of his father, Sir
Darnard. You grew up in the village and know everyone by name.

### Who are my friends?

You’ve been friends with Lysha of Rykath since you were both children. Like you
she’s the eldest of five children. Lysha is blonde haired and blue eyed and is a
few months older than you. Her father is a yeoman; he provides military service
to the Lord of Yalen in return for his land. He serves as an archer, using the
short forest bow common across the hundred. Lysha has always been a tomboy. Her
father thought that she’d grow out of playing yeoman, but she didn’t.

Lysha has had a scar across her left cheek since she was fifteen. She set off a
trap in the woods that flung a sharp flint when triggered; it narrowly missed
her eye. Your guilty secret is that you set the trap, though simply as practice,
you did not intend to hurt anyone. Fortunately, she doesn’t know that you’re
responsible for her scar.

While out setting snares over the winter you fell into the Kald; you misjudged
the edge of the river in the snow. Kalas of Delsin a yeoman from Novelim (the
manor of Sir Alarn’s liege, about one league downstream) hauled you out. Wet,
freezing, and caught in the middle of a fierce blizzard; he probably saved your
life. Kalas and the Peonian Priestess he was escorting, Ryssi of Chert, brought
you home. Both Kalas and you spent a month in your fathers house, recuperating.
Ryssi and the old monk Flamal, who is now the village priest gave you both
healing herbs & infusions. You are indebted to the church for their assistance.

### What can I do?

Over the years you have picked up some skills from your father, you can skin and
tan hides, and can sew. But you have learnt most from your uncle. You can forage
for food. You know the tracks and spoor of local animals, deer, bear, boar,
badger, fox and the like. You can set snares and traps for rabbits, hares, and
other small game. You have a little knowledge of local herbs and can make
shelter and fire in the woods and forests. You can make and fletch arrows. You
are young, fit, and strong willed.

### What do I own?

You own the clothes that you’re wearing: a homespun woollen shirt and leather
trousers, calf boots, gauntlets, coat and cowl. Your leather clothing was
provided by your father, your gauntlets are pigskin, made from the skin of a
young wild boar you killed. The remaining leather garments are all leather from
local cattle.

You own a dagger, a short forest bow, a 6’ spear and a box quiver containing
twenty arrows. You have three rabbits, caught, skinned and gutted last night.
The flesh and fur can be bartered. A leather pouch tied to your belt contains
your monetary wealth, one silver penny, it also contains a flint and steel. A
rough canvas sack contains spare clothes, a second shirt and a pair of wool
trousers.

### Where am I going?

You helped your uncle for many years. He acted as huntsman and beater for Sir
Danard Orteyan. Unfortunately, Sir Danard died over the winter, despite the
ministrations of Ryssi of Chert. Shortly after his death, Sir Danard’s son, Sir
Alarn summoned both you and your uncle to the manor to tell you that he no
longer required your services. Your uncle has since found work in Yeashim, but
Sir Yenin Ercamber, the Lord of Yeashim wanted only one hunter. A discussion
with your father and uncle has resulted in you leaving Yalen to walk to Jedes,
it is the largest settlement for many leagues. There is a market in Jedes four
times each month. The next one is tomorrow. It is possible that Kalas, Lysha and
Kalas’ friend Harlin will go with you to find work.

### Religion

Most people, including you, worship gentle Peoni, goddess of healing and
agriculture. Almost every village has a chapel to the goddess. Her services take
place on the 4th, 12th, 20th & 28th of each month. You usually attend the
service.

The nobles worship Larani, goddess of the feudal ideal. She is regarded by many
as the protector of Peoni.

You know a little of any other gods: Halea is the wanton goddess of profit,
pleasure and luck, worshipped by some merchants and city dwellers. Ilvir is the
mystic & craven lord. A god of the old ways and old times. Morgath, Naveh and
Agrik are the dark gods. All are evil, following them will damn your eternal
soul.

### ASOLADE HUNDRED

#### Background

Asolade Hundred lies in the south-western corner of the Kingdom of Kaldor. The
Kald River forms the northeastern boundary, the Osel river, the southern
boundary. The western part of the hundred is mostly flat and fertile farmland,
although low hills separate the farmland along the Kald from the Osel river
valley. Almost all of the population live and work in this half of the hundred.
The twenty-two settlements are mostly manorial villages, similar to your own
home village. The largest settlement is Jedes, with its tall and imposing keep.
There is a monastery to the south, Bromeleon. Bromeleon is the home of the
shrine to St. Bromel and contains a large hospital. The monks also maintain a
leper colony nearby. There are two mining settlements in the hills: one, Orofal,
mines copper; the other, Tasinald, is a lead mine. The eastern part of the
hundred is heavily forested and sparsely populated.

Across the Kald river to the north dwell the Kath, fiercely territorial forest
dwelling nomads. To the north-east lies most of civilised Kaldor. The roads are
poor and can be dangerous, but all roads lead to Tashal, the capital, a great
city where wise old King Miginath rules. To the east lies Daynora Hundred and
Hutop Keep, home of the Sheriff of Osel, keeper of the king’s peace. To the
south lies the Oselmarch, and the lands of the Pagaelin, fierce and ruthless
barbarians, eaters of children. Everyone knows the stories of their cruelty. To
the west lie the forests of Evael, home of the elves. A mysterious people, they
are a legend across much of Hârn. Everyone in Asolade knows someone who knows
someone who has seen an elf. But no-one can give a good description.

#### Law

The manor lords hold court irregularly, they deal with disputes between the
serfs in their village. Most of the manor lords owe fealty to Earl Dariune, a
mighty lord who lives in a huge castle in far off Kiban. A constable, Sir
Shernath Mirdarne, rules Jedes on behalf of the Earl. The constable is a
powerful man, able to call upon dozens of knights and men-at-arms. As Earl
Dariune’s representative in the Hundred, he can hold court over his vassals. Sir
Shernath has the reputation of being honest and fair in his judgements. Most
locals will turn to the vassal’s court rather than take royal justice.

The representative of Royal Justice within the hundred is the Bailiff of the
Hundred, Sir Arrys Maradyne. The hundred court is held in the hundred moot
village of Asolade, after which the hundred is named.

## Conversion notes

This SoHL actor is a first-pass conversion of the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 63 is the mean of the HM3 weapon skills Dagger 56, Spear 70.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 36 as
  Discourse; Hidework 45 as Hideworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Oratory 20, Unarmed
  56, Condition 75, Foraging 45, Trapping (Hunting) 56.
- Gear carried under its HM3 name on the nearest catalogue item: Shortbow as the
  catalogue's Longbow 50; Leather Leggings as the catalogue's Leather Trousers;
  Leather Gauntlets as the catalogue's Leather Mantle; Arrow (Shortbow) as the
  catalogue's Standard Arrow.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
