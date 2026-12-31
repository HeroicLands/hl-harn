---
shortcode: akittofllack
name: {full: "Akitt of Llack"}
type: being
subType: npc
tags: [draft]
data:
  id: P4I0HU5eOYoRyAz9
  templatePriority: null
  archetypes: [artisan, courtier]
  gender: male
  occupation: "Bailiff and Master Timberwright"
  packFolder: bastardbailiff
  items:
    - {key: ctunic, model: commons-note-armorgear-ctunic}
    - {key: chood, model: commons-note-armorgear-chood}
    - {key: cleg, model: commons-note-armorgear-cleg}
    - {key: lttunic, model: commons-note-armorgear-lttunic}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - {key: shrtswd, model: commons-note-weapongear-shrtswd}
    - {key: sbw, model: commons-note-weapongear-sbw}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 28, skillBase: {value: 7}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 21, skillBase: {value: 10}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 28, skillBase: {value: 8}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 28, skillBase: {value: 9}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 40, skillBase: {value: 10}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 20, skillBase: {value: 10}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 30, skillBase: {value: 10}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 36, skillBase: {value: 9}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 28, skillBase: {value: 7}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 40, skillBase: {value: 8}}}
    - {shortcode: timbercraft, type: skill, system: {masteryLevel: 28, skillBase: {value: 7}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 22, skillBase: {value: 7}}}
    - {shortcode: woodcraft, type: skill, system: {masteryLevel: 40, skillBase: {value: 8}}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 24, skillBase: {value: 8}}}
    - {shortcode: dancing, type: skill, system: {masteryLevel: 16, skillBase: {value: 8}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 20, skillBase: {value: 10}}}
    - {shortcode: law, type: skill, system: {masteryLevel: 10, skillBase: {value: 10}}}
    - {shortcode: agriculture, type: skill, system: {masteryLevel: 10, skillBase: {value: 10}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 80, skillBase: {value: 10}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 79, skillBase: {value: 9}}
    - {shortcode: larani, type: skill, system: {masteryLevel: 11, skillBase: {value: 11}}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 31, skillBase: {value: 7}}}
    - {shortcode: bow, type: skill, system: {masteryLevel: 28, skillBase: {value: 9}}}
    - {shortcode: ArwSbw, type: missilegear, name: Arrow (Shortbow), system: {quantity: 12}}
  system:
    species: human
    sunsign: feniri
    move: {base: 40}
    abilities:
      strength: {base: 7}
      stamina: {base: 13}
      dexterity: {base: 7}
      agility: {base: 8}
      intelligence: {base: 8}
      aura: {base: 11}
      will: {base: 10}
      eyesight: {base: 12}
      hearing: {base: 13}
      smell: {base: 10}
      voice: {base: 11}
      comeliness: {base: 12}
      morality: {base: 5}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 5}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 11}}
    - {model: commons-sohl-skill-archery, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {masteryLevelBase: 16}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 31}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {masteryLevelBase: 24}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 21}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 22}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: commons-sohl-mysticalability-sprt}
    - {model: commons-sohl-skill-timb, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-wood, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 20}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 10}}
    - {model: commons-sohl-skill-agri, system: {masteryLevelBase: 10}}
    - model: commons-sohl-skill-lang
      name: "Language: Hârnic"
      system: {shortcode: langharnic, masteryLevelBase: 80}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 79}
    - model: commons-sohl-skill-ritual
      name: "Larani"
      system: {shortcode: larani, masteryLevelBase: 11}
    - {model: commons-sohl-weapongear-lbw50, name: "Shortbow"}
    - {model: commons-sohl-projectilegear-arwstd, name: "Arrow", system: {quantity: 12}}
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

No appearance is recorded in the source beyond what the dossier says.

# Dossier {#dossier}

## Data

## Life Story

Noble by birth, with some noble skills (such as literacy), he is essentially a
guildsman (timberwright) with delusions of glory. Years of hate and fear have
left him gaunt, haggard and looking much older than his twentyseven years of
age. He has brown eyes and dark brown hair. Although he tries to project a
cheerful demeanour, he is slightly paranoid and cheap with his money. He is well
dressed (preferring maroon) but over-accessorized, showing his desperate desire
to be accepted as one of the gentle folk. Despite his attempts to fit in, he
tends to be shuffled aside in conversations.

## Conversion notes

This SoHL actor is a first-pass conversion of the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 31 is the mean of the HM3 weapon skills Sword 31.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 30 as
  Discourse; Woodcraft 40 as Woodworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Oratory 20, Unarmed 28.
- Gear carried under its HM3 name on the nearest catalogue item: Shortbow as the
  catalogue's Longbow 50; Arrow (Shortbow) as the catalogue's Standard Arrow.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
