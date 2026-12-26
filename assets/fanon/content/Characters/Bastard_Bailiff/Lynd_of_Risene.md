---
shortcode: lyndofrisene
name: {full: "Lynd of Risene"}
type: being
subType: npc
tags: [draft]
data:
  id: 4WCvAqYsmvMCrbad
  templatePriority: null
  archetypes: [artisan]
  gender: male
  occupation: "Journeyman Timberwright"
  packFolder: bastardbailiff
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 40, skillBase: {value: 10}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 44, skillBase: {value: 11}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 24, skillBase: {value: 12}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 27, skillBase: {value: 9}}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 50, skillBase: {value: 10}}}
    - {shortcode: timbercraft, type: skill, system: {masteryLevel: 62, skillBase: {value: 13}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 46, skillBase: {value: 12}}}
    - {shortcode: woodcraft, type: skill, system: {masteryLevel: 75, skillBase: {value: 13}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 61, skillBase: {value: 17}}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 62, skillBase: {value: 13}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 82, skillBase: {value: 12}}
    - {shortcode: peoni, type: skill, system: {masteryLevel: 11, skillBase: {value: 11}}}
    - shortcode: axe
      type: skill
      name: Shorkana (Axe)
      system: {masteryLevel: 40, skillBase: {value: 10}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 54, skillBase: {value: 10}}}
    - shortcode: axe
      type: skill
      name: Handaxe (Axe)
      system: {shortcode: handaxeaxe, masteryLevel: 50, skillBase: {value: 10}}
    - {shortcode: CHood, type: armorgear}
    - {shortcode: CTunic, type: armorgear}
    - {shortcode: CLeg, type: armorgear}
    - {shortcode: LtTunic, type: armorgear}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: HAxe, type: weapongear}
    - {shortcode: ShrkThr, type: missilegear, name: Shorkana (thrown), system: {quantity: 2}}
    - {shortcode: RndSh, type: weapongear}
  system:
    species: human
    sunsign: ulandus
    move: {base: 40}
    abilities:
      strength: {base: 10}
      stamina: {base: 13}
      dexterity: {base: 9}
      agility: {base: 10}
      intelligence: {base: 12}
      aura: {base: 9}
      will: {base: 16}
      eyesight: {base: 13}
      hearing: {base: 11}
      smell: {base: 13}
      voice: {base: 8}
      comeliness: {base: 15}
      morality: {base: 6}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 15}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 16}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 9}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 6}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 8}}
    - {model: sohl-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 40}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 50}}
    - {model: sohl-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-ridg, system: {masteryLevelBase: 62}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 27}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 36}}
    - {model: sohl-sohl-skill-srvl, system: {masteryLevelBase: 46}}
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
    - {model: sohl-sohl-skill-timb, system: {masteryLevelBase: 62}}
    - {model: sohl-sohl-skill-wood, system: {masteryLevelBase: 75}}
    - {model: sohl-sohl-skill-trak, system: {masteryLevelBase: 61}}
    - model: sohl-sohl-skill-lang
      name: "Language: Hârnic"
      system: {shortcode: langharnic, masteryLevelBase: 82}
    - model: sohl-sohl-skill-ritual
      name: "Peoni"
      system: {shortcode: peoni, masteryLevelBase: 11}
    - {model: sohl-sohl-armorgear-chood}
    - {model: sohl-sohl-armorgear-ctunic}
    - {model: sohl-sohl-armorgear-cleg}
    - {model: sohl-sohl-armorgear-lttunic}
    - {model: sohl-sohl-armorgear-ltcboot}
    - {model: sohl-sohl-weapongear-haxe}
    - {model: sohl-sohl-weapongear-rndsh}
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

The second son of Akitt’s mother’s brother, Lynd has always worked hard and led
an active outdoor life. He is extremely fit, looking somewhat younger than his
34 years. His blue eyes are a striking contrast to his jet black hair and make
him stand out in a crowd. He is cocky and proud of his body, wearing tight
leather pants and a leather jerkin which emphasize his physique. Lynd is a
darling with the ladies. Although intelligent, he talks quite slowly, appearing
to pause and carefully consider every word. Lynd is definitely more capable than
his cousin, but fate granted the manor to Akitt. Lynd stays for the easy money.

## Conversion notes

This SoHL actor is a first-pass conversion of the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 48 is the mean of the HM3 weapon skills Shorkana (Axe) 40, Shield 54,
  Handaxe (Axe) 50.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 36 as
  Discourse; Woodcraft 75 as Woodworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Oratory 24, Unarmed
  48, Foraging 52.
- HM3 gear with no SoHL counterpart, left off the sheet: Shorkana (thrown).
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
