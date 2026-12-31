---
shortcode: hugoofbardenas
name: {full: "312-6 Innkeeper - Hugo of Bardenas"}
type: being
subType: npc
tags: [draft]
data:
  icon: image-fff3126head
  tokenIcon: image-fff3126tok
  id: 0mBhVvGVmbtahtrI
  templatePriority: null
  archetypes: [artisan]
  gender: male
  occupation: "Brewer"
  born: "656.288"
  height: '6'' 4"'
  weight: "260 lbs"
  frame: heavy
  appearance:
    eye_color: green
    hair_color: greying_brown
    skin_color: medium
    complexion: []
    extra_features: [Obese, a bad right knee]
  packFolder: standingbearinn
  items:
    - {key: beltpouchl3, model: commons-note-containergear-beltpouchl3, name: "Beltpouch, leather"}
    - {key: wtunic, model: commons-note-armorgear-wtunic}
    - {key: wleg, model: commons-note-armorgear-wleg}
    - {key: ltapn, model: commons-note-armorgear-ltapn}
    - {key: beltwaist, model: commons-note-miscgear-beltwaist, name: "Belt, leather"}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - {key: kni, model: commons-note-weapongear-kni}
    - {key: pursebuckram, model: commons-note-containergear-pursebuckram}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 160}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 51, skillBase: {value: 11}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 78, skillBase: {value: 14}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 56, skillBase: {value: 13}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 41, skillBase: {value: 11}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 60, skillBase: {value: 13}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 56, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 83, skillBase: {value: 15}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 29, skillBase: {value: 11}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 74, skillBase: {value: 14}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 46, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 74, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Shorka"
      system: {shortcode: languageshorka, masteryLevel: 74, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Trierzi"
      system: {shortcode: languagetrierzi, masteryLevel: 74, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Palithanian"
      system: {shortcode: languagepalithanian, masteryLevel: 74, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Orbaalese"
      system: {shortcode: languageorbaalese, masteryLevel: 64, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Jarinese"
      system: {shortcode: languagejarinese, masteryLevel: 54, skillBase: {value: 14}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 82, skillBase: {value: 12}}
    - shortcode: halea
      type: skill
      system: {masteryLevel: 12, skillBase: {value: 12}, ritual: {piety: 24}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 62, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 54, skillBase: {value: 13}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 35, skillBase: {value: 6}}}
    - {shortcode: club, type: skill, system: {masteryLevel: 58, skillBase: {value: 14}}}
    - shortcode: club
      type: skill
      name: Stick (Club)
      system: {shortcode: stickclub, masteryLevel: 76, skillBase: {value: 14}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: brewing, type: skill, system: {masteryLevel: 98, skillBase: {value: 15}}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 73, skillBase: {value: 13}}}
    - shortcode: animalcraft
      type: skill
      name: Dogcraft (Animalcraft)
      system: {masteryLevel: 37, skillBase: {value: 12}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 53, skillBase: {value: 13}}}
    - {shortcode: woodcraft, type: skill, system: {masteryLevel: 57, skillBase: {value: 13}}}
    - shortcode: woodcraft
      type: skill
      name: Cooper (Woodcraft)
      system: {shortcode: cooperwoodcraft, masteryLevel: 74, skillBase: {value: 13}}
    - name: Heavy stick
      type: weapongear
      system:
        notes: Heavy walking stick
        weight: 2.5
        assocSkill: Stick (Club)
        weaponQuality: 9
        blunt: 6
        edged: -1
        piercing: -1
  system:
    species: human
    sunsign: skorus
    move: {base: 6}
    abilities:
      strength: {base: 16}
      stamina: {base: 9}
      dexterity: {base: 10}
      agility: {base: 6}
      intelligence: {base: 12}
      aura: {base: 12}
      will: {base: 18}
      eyesight: {base: 14}
      hearing: {base: 9}
      smell: {base: 13}
      voice: {base: 11}
      comeliness: {base: 11}
      morality: {base: 14}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 11}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 51}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 73}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 74}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 62}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 83}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 35}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 46}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 41}}
    - {model: commons-sohl-skill-srvl, system: {initSkillMult: 1}}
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
      name: "Language: Hârnic"
      system: {shortcode: langharnic, masteryLevelBase: 74}
    - model: commons-sohl-skill-lang
      name: "Language: Shorka"
      system: {shortcode: langshorka, masteryLevelBase: 74}
    - model: commons-sohl-skill-lang
      name: "Language: Trierzi"
      system: {shortcode: langtrierzi, masteryLevelBase: 74}
    - model: commons-sohl-skill-lang
      name: "Language: Palithanian"
      system: {shortcode: langpalithanian, masteryLevelBase: 74}
    - model: commons-sohl-skill-lang
      name: "Language: Orbaalese"
      system: {shortcode: langorbaalese, masteryLevelBase: 64}
    - model: commons-sohl-skill-lang
      name: "Language: Jarinese"
      system: {shortcode: langjarinese, masteryLevelBase: 54}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 82}
    - {model: commons-sohl-skill-brew, system: {masteryLevelBase: 98}}
    - model: commons-sohl-skill-anmcft
      name: "Dogcraft (Animalcraft)"
      system: {shortcode: anmcftanimalcrafdogcraft, masteryLevelBase: 37}
    - {model: commons-sohl-skill-herb, system: {masteryLevelBase: 53}}
    - {model: commons-sohl-skill-wood, system: {masteryLevelBase: 57}}
    - model: commons-sohl-skill-wood
      name: "Cooper (Woodcraft)"
      system: {shortcode: woodwoodcraftcooper, masteryLevelBase: 74}
    - {model: commons-sohl-weapongear-stk, name: "Heavy stick"}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {name: Halea, type: affiliation, system: {shortcode: halea, subType: divine}}
    - name: Halea
      type: skill
      system:
        subType: mystical
        shortcode: halea
        skillBaseFormula: sb(attr.wil, attr.rea)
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
**Apparent Age**: Elderly
**Culture**: Feudal
**Social Class**: Freeman (guilded)
**Height**: 6 ft 4 in
**Frame**: Heavy
**Weight**: 260 lb
**Appearance**: Average
**Hair Colour**: Brown / grey
**Eye Colour**: Green
**Voice**: Average
**Obvious Medical Traits**: Obese
**Apparent Occupation**: Master Brewer
**Apparent Wealth**: Well Off
**Companions**: Journeyman and dog

# Dossier {#dossier}

**Title**: FFF 312-6 Innkeeper
**Birthday**: 18 Ilvin 656
**Appearance**: Age 63, height 6' 4", heavy frame, weight 260 lb, average appearance, medium complexion, bald hair, green eyes
**Medical/Psyche**: Obese, bad right knee (Agility reduced), homosexual
**Size**: 9
**Armor**: Average quality wool tunic and leggings, leather apron, belt and shoes, eating knife, heavy walking stick
**Other Equipment**: Belt pouch
**Valuables**: 160d silver in a coin purse
**Notes**: Although still physically very strong, years of lifting and his increasing weight have badly damaged Hugo's right knee. When walking any distance, Hugo needs to use his walking stick. A few footpads have discovered, lame or not, he can wield it as a serious weapon.

## Biography

Hugo the brewmaster is originally from Aleath in Kanday and is the uncle of Urso
of Bardenas [Aleath B15]. A master innkeeper himself, Hugo's true passion is
brewing ale. It is a skill he learned from his father, who traveled extensively
and brought back several new techniques.

Inheriting his wanderlust from his father, Hugo travelled extensively in his
youth. He lived in Shorkyne, Palithane and Trierzon for a couple years each,
leaving him impressively multi-lingual. He is currently learning Jarinese from
Caelan. His travels eventually brought him to Gardiren where he met Jonil of
Sarion.

One of the reasons for Hugo's wanderlust is that he is secretly homosexual. He
initially left Aleath when the rumors got too persistent. Hugo fell in love with
Jonil (50). The two men have been lovers for more than 30 years and Jonil is the
reason Hugo settled in Kaldor. They share a bed and have a black dog named
Niksin. Shaped a bit like a barrel, Niksin is very gentle, lovable and a
favorite of the staff and customers alike. Niksin has the run of the place and
always finds the sunniest spot. The men are discrete about their relationship.
Despite being middle-aged, officially, Jonil is just another of Hugo's
journeymen.

Hugo runs the brewery attached to the Standing Bear Inn in Olokand. Although
technically bonded to Haselun's [FFF 312-2] franchise, Hugo runs the brewery
almost as a separate establishment. He knows exactly what is needed to prepare
for the tournament. He orders his own materials and starts brewing when he is
ready to and not a moment before. The brewery is known far and wide for "Hugo's
Special Ale." It has a mighty kick, distinctive taste and effervescence. Only Hugo and
Jonil know the secret: double fermenting with honey and sweet herbs.

Hugo is well liked in the community. His pleasant demeanor, quiet and polite
nature, and quick wit with a joke have earned him many friends. These same
characteristics and his intimidating strength have made him completely and
utterly immune to Haselun's ranting and raving. Hugo and Wynda [FFF 399-3] get
along famously. It is their combined abilities that thwart Haselun's most
idiotic ideas.

## Adventure Hooks

The Gentle Giant. A massive man, Hugo is well known throughout the town. The PCs
have got into a scuffle with some of the locals. Hugo steps in, ending it with
his sheer presence. He invites the PCs back to the inn.

Find That Recipe. A rival brewer desperately wants to know Hugo's secret recipe,
so much so that he hires the PCs to infiltrate the inn and brewery and find out
the brewer's method. Only Hugo and Jonil know the technique and they are very
careful about hiding it.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 16 Standing
Bear Inn" on Lythia.com
(<https://www.lythia.com/game_aides/friends-foes-followers-part-16-the-standing-bear-inn/>),
by Kerry Mould and Rob Barnes, with illustrations by Richard Luscheck (sponsored
by Rob Barnes and Patrick Nilsson), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is a first-pass conversion of the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 56 is the mean of the HM3 weapon skills Club 58, Stick (Club) 76, Dagger 33.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 74 as
  Discourse; Woodcraft 57 as Woodworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 78, Oratory
  29, Unarmed 54.
- Gear carried under its HM3 name on the nearest catalogue item: Beltpouch,
  leather as the catalogue's Belt pouch, leather, sm; Belt, leather as the
  catalogue's Belt, Waist; Heavy stick as the catalogue's Stick.
- Ritual Halea 12 as a mystical skill, beside the Halea affiliation. Piety 24
  has no SoHL counterpart.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
