---
shortcode: aenghusclowd
name: {full: Aenghus Clowd}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [commoner]
  gender: male
  species: humanflk
  born: 666.323
  height: '5'' 6"'
  weight: 173 lbs
  frame: heavy
  appearance: {eye_color: hazel, hair_color: brown, complexion: [], extra_features: []}
  harnworld: {realm: "", ritual: [siem]}
  packFolder: fffunguilded
  occupation: Herdsman and Uthriem Roliri Ranger
  items:
    - {key: qtnc, model: commons-note-armorgear-qtnc}
    - {key: qcwl, model: commons-note-armorgear-qcwl}
    - {key: ltvest, model: commons-note-armorgear-ltvest}
    - {key: lttrsr, model: commons-note-armorgear-lttrsr}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - {key: haxe, model: commons-note-weapongear-haxe}
    - {key: sbw, model: commons-note-weapongear-sbw}
    - key: stf
      model: commons-note-weapongear-stf
      hm3: {system: {weaponQuality: 12, blunt: 6, assocSkill: "Staff (Spear)"}}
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
    - {shortcode: condition, type: skill, system: {masteryLevel: 65}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 44}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 60}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 60}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 77}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 48}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 22}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 39}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36}}
    - {shortcode: language, type: skill, name: "Language: Harnic", system: {masteryLevel: 63}}
    - shortcode: language
      type: skill
      name: "Language: Kath"
      system: {shortcode: languagekath, masteryLevel: 52}
    - {shortcode: siem, type: skill, system: {masteryLevel: 33, ritual: {piety: 30}}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 98}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 56}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 66}}
    - {shortcode: axe, type: skill, system: {masteryLevel: 48}}
    - {shortcode: bow, type: skill, system: {masteryLevel: 72}}
    - {shortcode: spear, type: skill, name: Staff (Spear), system: {masteryLevel: 72}}
    - {shortcode: agriculture, type: skill, system: {masteryLevel: 39}}
    - {shortcode: animalcraft, type: skill, name: Sheep (Animalcraft), system: {masteryLevel: 84}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 36}}
    - {shortcode: fletching, type: skill, system: {masteryLevel: 60}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 36}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 60}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 60}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 56}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 84}}
    - {shortcode: timbercraft, type: skill, system: {masteryLevel: 36}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 78}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 78}}
    - name: Diagnose Plant or Animal Disease (I)
      type: invocation
      system: {diety: Siem, circle: 1}
    - {name: Uldin’s Tent (I), type: invocation, system: {diety: Siem, circle: 1}}
    - {name: Spark (I), type: invocation, system: {diety: Siem, circle: 1}}
  system:
    species: human
    sunsign: masara
    move: {base: 11}
    abilities:
      strength: {base: 12}
      stamina: {base: 11}
      dexterity: {base: 12}
      agility: {base: 11}
      intelligence: {base: 12}
      aura: {base: 10}
      will: {base: 15}
      eyesight: {base: 11}
      hearing: {base: 10}
      smell: {base: 12}
      voice: {base: 11}
      comeliness: {base: 9}
      morality: {base: 11}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 11}}
    - {model: commons-sohl-skill-archery, system: {masteryLevelBase: 72}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 77}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 98}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 84}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 60}}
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
      system: {shortcode: langharnic, masteryLevelBase: 63}
    - model: commons-sohl-skill-lang
      name: "Language: Kath"
      system: {shortcode: langkath, masteryLevelBase: 52}
    - {model: commons-sohl-skill-agri, system: {masteryLevelBase: 39}}
    - model: commons-sohl-skill-anmcft
      name: Sheep (Animalcraft)
      system: {shortcode: anmcftsheepanimalcraft, masteryLevelBase: 84}
    - {model: commons-sohl-skill-fltch, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-herb, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-timb, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-trak, system: {masteryLevelBase: 78}}
    - {name: Siem, type: affiliation, system: {shortcode: siem, subType: divine}}
    - name: Siem
      type: skill
      system:
        subType: mystical
        shortcode: siem
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 33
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
    - name: Spark (I)
      type: mysticalability
      system:
        shortcode: sparki
        subType: divineincantation
        assocSkillCode: siem
        assocAffiliationCode: siem
        levelBase: 1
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

**Name**: Aenghus Clowd
**Species**: Human
**Sex**: Male
**Apparent Age**: Mid fifties
**Culture**: Feudal
**Social Class**: Unguilded
**Height**: 5 ft 6 in
**Frame**: Heavy
**Weight**: 173 lbs.
**Appearance**: Plain
**Hair Color**: Brown
**Eye Color**: Hazel
**Voice**: Average
**Obvious Medical Traits**: None
**Apparent Occupation**: Shepherd
**Apparent Wealth**: Low
**Weapons**: Staff, shortbow, handaxe
**Armor**: Quilt and leather
**Companions**: Apprentice and dog
**Other obvious features**: Facial hair

# Dossier {#dossier}

**Title**: FFF 13-02 Herdsman
**Birthday**: 23 Navek 666 (Masara)
**Medical/Psyche**: Moderate arthritis
**Languages**: Harnic 63, Kath 52
**Religion**: Ritual: Siem 33; Piety: 30
**Invocations**: Diagnose Plant or Animal Disease I, Uldin’s Tent I, Spark I
**Armor**: Quilt tunic and cowl, leather vest, leggings, and boots. Handaxe, shortbow, staff; Staff has been blessed with an Ironwood invocation, which increases hardness and blunt damage.
**Notes**: Frequently travels with his Kaldorin sheepdog, Maeghie. Carries some Bladesharp Oil, Drydust, and a handful of Rogyn’s Acorns (see Uthriem Roliri).

## Biography

Aenghus is part of an extended sheep-herding clan that lives in the high meadows
of the Calushid Forest in far western Kaldor. Generations of his clan have been
part of the Uthriem Roliri since the Brotherhood expanded in the years following
the Migration Wars. Two of his sons are also Rangers and he is currently
mentoring his nephew, who he says will be his last apprentice.

Now 54 years old and with many grandchildren, Aenghus is starting to slow down a
little. The arthritis he has developed over the last few years has taken its
toll on him physically. He has lost some of his wiry toughness and can’t move
like he could in his younger days. His skills are also not what they once were.

Aenghus patrols the northern Kathela Hills, which brings him into frequent
contact with a few Kath tribes. While his clan has some Kath ancestry, they have
also clashed with these tribes in the past. Aenghus has made cautious alliances
with them, working with the Aka-Huka to repel gargun attacks from Gifuso and
even helping the Aka-Gola throw a few scares into Kaldoric settlers west of the
Kald. He sometimes helps well-guarded Ilviran pilgrim parties get through the
mountain pass near the gargun colony of Nizus on their way to Araka-Kalai from
Olokand or Tashal.

Aenghus’s forefathers were dismayed to see the settlements go up along the
Hemurin River in neighboring Nelafayn Hundred but couldn’t stop them. Like these
ancestors, Aenghus sabotages the timbering and other expansion activities of
these settlements whenever he can. Aenghus also carries on the clan’s tradition
of draping himself with a cloak of moss, branches, and leaves and appearing
across from the manors along the Hemurin river. Various legends have arisen from
this practice, such as that of the “Willow Man” told in Nothrine village. So
far, the settlements have stayed on the north side of the river, but it’s
unknown to what extent these apparitions have been a factor.

## Adventure Hooks

Not just a legend: While in Nelafayn Hundred, the PCs are asked to investigate a
legendary creature that recently attacked a yeoman and a party of timberwrights.

Extra muscle: The forest warden has directed his men to stop the highland clans
from grazing sheep in Endrunel Hundred. Aenghus is looking to hire mercenaries
to help protect their traditional grazing lands.

Reclaim the manor: The Order of the Lady of Paladins is thinking of resettling
Chelena manor, destroyed by Kath thirty years ago. Aenghus and the Aka-Gola Kath
aren’t happy about this.

## Credits

This character is taken from "Friends, Foes, and Followers, Uthriem Roliri" on
Lythia.com (Author: Brent Bailey; Photoillustration: Brent Bailey; Photo source:
The Inner Bailey (innerbailey.com)), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 60 is the mean of the HM3 weapon skills Axe 48, Staff (Spear) 72.
- Archery 72 is the mean of the HM3 bow skills Bow 72.
- Ritual Siem 33 as a mystical skill, beside the Siem affiliation. Piety 30 has
  no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 39 as
  Discourse; Bow 72 as Archery.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 65, Oratory
  22, Unarmed 56, Foraging 60, Weatherlore 78.
- Invocations are carried as divine incantations at the circle HM3 states,
  tested against the ritual skill named for the deity.
- HM3 gear with no SoHL counterpart, left off the sheet: Shortbow.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
