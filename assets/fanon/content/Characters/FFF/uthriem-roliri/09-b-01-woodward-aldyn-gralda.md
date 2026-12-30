---
shortcode: aldyngralda
name: {full: Aldyn Gralda}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [woodsman]
  gender: female
  species: humanflk
  born: 703.327
  height: '5'' 3"'
  weight: 110 lbs
  frame: light
  appearance: {eye_color: green, hair_color: blonde, complexion: [], extra_features: []}
  harnworld: {realm: "", ritual: [siem]}
  packFolder: fffunguilded
  occupation: Woodward and Uthriem Roliri Apprentice
  items:
    - {key: ltscoat, model: commons-note-armorgear-ltscoat}
    - {key: lttrsr, model: commons-note-armorgear-lttrsr}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe, hm3: {system: {isEquipped: false}}}
    - {key: qcwl, model: commons-note-armorgear-qcwl}
    - {key: sbw, model: commons-note-weapongear-sbw}
    - {key: dgr, model: commons-note-weapongear-dgr}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 48}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 60}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 48}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 52}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 48}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 48}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 42}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 24}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 45}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 42}}
    - {shortcode: language, type: skill, name: "Language: Harnic", system: {masteryLevel: 65}}
    - shortcode: language
      type: skill
      name: "Language: Pagaelin"
      system: {shortcode: languagepagaelin, masteryLevel: 30}
    - {shortcode: siem, type: skill, system: {masteryLevel: 28, ritual: {piety: 41}}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 56}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 56}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 65}}
    - {shortcode: bow, type: skill, system: {masteryLevel: 48}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 42}}
    - {name: Billhook (tool), type: skill, system: {type: Combat, masteryLevel: 22}}
    - {shortcode: animalcraft, type: skill, system: {masteryLevel: 28}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 33}}
    - {shortcode: fletching, type: skill, system: {masteryLevel: 14}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 45}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 39}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 13}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 16}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 52}}
    - {shortcode: timbercraft, type: skill, system: {masteryLevel: 36}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 52}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 42}}
    - name: Diagnose Plant or Animal Disease (I)
      type: invocation
      system: {diety: Siem, circle: 1}
    - {name: Uldin’s Tent (I), type: invocation, system: {diety: Siem, circle: 1}}
    - {name: Cure Plant/Animal (II), type: invocation, system: {diety: Siem, circle: 2}}
    - name: Billhook
      type: weapongear
      system:
        weight: 6
        weaponQuality: 9
        blunt: 4
        edged: 5
        piercing: 4
        assocSkill: Billhook (tool)
  system:
    species: human
    sunsign: masara
    move: {base: 13}
    abilities:
      strength: {base: 9}
      stamina: {base: 11}
      dexterity: {base: 14}
      agility: {base: 13}
      intelligence: {base: 15}
      aura: {base: 12}
      will: {base: 15}
      eyesight: {base: 14}
      hearing: {base: 12}
      smell: {base: 10}
      voice: {base: 14}
      comeliness: {base: 8}
      morality: {base: 14}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 14}}
    - {model: commons-sohl-skill-archery, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 16}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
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
      system: {shortcode: langharnic, masteryLevelBase: 65}
    - model: commons-sohl-skill-lang
      name: "Language: Pagaelin"
      system: {shortcode: langpagaelin, masteryLevelBase: 30}
    - {model: commons-sohl-skill-anmcft, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-fltch, system: {masteryLevelBase: 14}}
    - {model: commons-sohl-skill-herb, system: {masteryLevelBase: 13}}
    - {model: commons-sohl-skill-timb, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-trak, system: {masteryLevelBase: 52}}
    - {name: Siem, type: affiliation, system: {shortcode: siem, subType: divine}}
    - name: Siem
      type: skill
      system:
        subType: mystical
        shortcode: siem
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 28
    - name: Diagnose Plant or Animal Disease (I)
      type: mysticalability
      system:
        shortcode: diagnoseplantoranimaldiseasei
        subType: divineincantation
        assocSkillCode: siem
        assocAffiliationCode: siem
        levelBase: 1
    - name: Uldin’s Tent (I)
      type: mysticalability
      system:
        shortcode: uldinstenti
        subType: divineincantation
        assocSkillCode: siem
        assocAffiliationCode: siem
        levelBase: 1
    - name: Cure Plant/Animal (II)
      type: mysticalability
      system:
        shortcode: cureplantanimalii
        subType: divineincantation
        assocSkillCode: siem
        assocAffiliationCode: siem
        levelBase: 2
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

**Name**: Aldyn Gralda
**Species**: Human
**Sex**: Female
**Apparent Age**: Mid teens
**Culture**: Feudal
**Social Class**: Serf
**Height**: 5 ft 3 in
**Frame**: Light
**Weight**: 110 lbs.
**Appearance**: Plain
**Hair Color**: Blond
**Eye Color**: Green
**Voice**: Pleasant
**Obvious Medical Traits**: Left-handed
**Apparent Occupation**: Woodward
**Apparent Wealth**: Low
**Weapons**: Bow, dagger
**Armor**: Leather and quilt
**Companions**: Her father
**Other obvious features**: Birthmark on neck

# Dossier {#dossier}

**Title**: FFF 09-B-01 Woodward
**Birthday**: 27 Navek 703 (Masara)
**Medical/Psyche**: Left-handed, birthmark on neck
**Languages**: Harnic 65, Pagaelin 30
**Religion**: Ritual: Siem 28; Piety: 41
**Invocations**: Diagnose Plant or Animal Disease I, Uldin’s Tent I, Cure Plant/Animal II
**Armor**: Leather surcoat, leggings, and shoes; quilt cowl. Shortbow, dagger, billhook
**Notes**: Carries a divining rod (a family heirloom) and a handful of Rogyn’s Acorns (see Uthriem Roliri).

## Biography

Aldyn’s family has a long history in the Uthriem Roliri. Her parents hoped for a
son to follow this tradition, but Aldyn’s only brother died as a child. Aldyn
adores her father, the woodward of a manor in Lynnfana Hundred who is also part
of Morgal’s Rangers. Throughout her childhood, Aldyn loved nothing more than to
follow him as he went about his duties. Her greatest ambition is to become the
first female member of Morgal’s Rangers.

When Aldyn was 14, her aging father convinced his lord to allow him to start
training her to be his replacement. At first skeptical of the girl’s abilities,
the lord allowed it. He approves of Clan Gralda’s ties to the Uthriem Roliri,
seeing the Brotherhood as useful in helping to protect the frontier manor from
Pagaelin tribesmen and Gargun.

Their duties as woodwards allow Aldyn and her father considerable opportunity to
wander the woods and hills around their manor and those nearby. Their ranging
takes them throughout the Pagos Forest and to Lake Algora, where their Guardian
tends an ancient holy grove near the ruins of the Sindarin village of Maerin.
They occasionally travel to Ilmen Marsh, and Aldyn has encountered many Pagaelin
tribesmen and a few gargun.

Clan Gralda has long been seen as odd for their devotion to Siem, and Aldyn’s
left-handedness and the birthmark on her neck have led some overly superstitious
villagers to suspect her of witchcraft. An intelligent and mischievous girl,
Aldyn secretly enjoys this reputation but is careful to not inflame those
suspicions.

## Adventure Hooks

Marshland guide: The PCs have been hired by an apothecary to collect a valuable
herb, such as Sethimyael or Yassil, from the Ilmen Marsh (see Herblore). The
apothecary knows Aldyn and recommends her as a guide.

Bandit attack: Outlaws have been robbing travelers on some of the roads in the
area. While patrolling, Aldyn spots the outlaws lying in ambush. She sets out to
warn approaching travelers while her father watches the outlaws.

Gargun hunt: A band of Gargu-hyeka have recently colonized a cave in the Salika
Valley northwest of Tontury Lake and are menacing the outlying villages in
Lynnfana Hundred. The local lords are hiring mercenaries to clean out the colony
and Aldyn’s liege has assigned her and her father to guide them.

Rescue the girls: Recently, a few local girls were seen being carried off by
Pagaelin tribesmen and the lord is raising a force to track them down. The
Uthriem Roliri has been seeing changes in Pagaelin society over the past few
decades and Aldyn and her father hope to learn more by accompanying the rescue
party.

## Credits

This character is taken from "Friends, Foes, and Followers, Uthriem Roliri" on
Lythia.com (Author: Brent Bailey; Photoillustration: Brent Bailey; Photo source:
Hans Splinter’s Archeon photo archive (flickr.com/photos/archeon)), and is
"fanon", a derivative work of copyrighted material by Columbia Games Inc. and N.
Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 42 is the mean of the HM3 weapon skills Dagger 42.
- Archery 48 is the mean of the HM3 bow skills Bow 48.
- Ritual Siem 28 as a mystical skill, beside the Siem affiliation. Piety 41 has
  no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 45 as
  Discourse; Bow 48 as Archery.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 60, Oratory
  24, Unarmed 56, Billhook (tool) 22, Foraging 39, Weatherlore 42.
- Invocations are carried as divine incantations at the circle HM3 states,
  tested against the ritual skill named for the deity.
- HM3 gear with no SoHL counterpart, left off the sheet: Shortbow, Billhook.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
