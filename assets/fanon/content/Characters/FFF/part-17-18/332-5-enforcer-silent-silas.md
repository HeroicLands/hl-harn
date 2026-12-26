---
shortcode: silentsilas
name: {full: Silent Silas}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [infiltrator]
  gender: male
  species: humanflk
  age: 30
  born: 689.45
  height: '5'' 2"'
  weight: 130 lbs
  frame: medium
  appearance:
    eye_color: blue
    hair_color: blonde
    skin_color: fair
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [naveh]}
  packFolder: fffguilded
  occupation: Slapper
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
    - {shortcode: acrobatics, type: skill, system: {masteryLevel: 56, skillBase: {value: 12}}}
    - {shortcode: climbing, type: skill, system: {masteryLevel: 58, skillBase: {value: 14}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 74, skillBase: {value: 13}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 57, skillBase: {value: 12}}}
    - {shortcode: legerdemain, type: skill, system: {masteryLevel: 65, skillBase: {value: 12}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 85, skillBase: {value: 11}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 54, skillBase: {value: 11}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 64, skillBase: {value: 9}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 56, skillBase: {value: 10}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 0, skillBase: {value: 0}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 0, skillBase: {value: 0}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 0, skillBase: {value: 0}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 0, skillBase: {value: 0}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 33, skillBase: {value: 11}}
    - shortcode: naveh
      type: skill
      system: {masteryLevel: 11, skillBase: {value: 11}, ritual: {piety: 16}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 83, skillBase: {value: 11}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 85, skillBase: {value: 12}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 75, skillBase: {value: 12}}}
    - {shortcode: bow, type: skill, system: {masteryLevel: 73, skillBase: {value: 11}}}
    - shortcode: bow
      type: skill
      name: Shortbow (Bow)
      system: {shortcode: shortbowbow, masteryLevel: 106, skillBase: {value: 11}}
    - {shortcode: club, type: skill, system: {masteryLevel: 83, skillBase: {value: 13}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 75, skillBase: {value: 12}}}
    - shortcode: dagger
      type: skill
      name: Dagger (Dagger)
      system: {shortcode: daggerdagger, masteryLevel: 110, skillBase: {value: 12}}
    - {shortcode: fletching, type: skill, system: {masteryLevel: 27, skillBase: {value: 12}}}
    - {shortcode: lockcraft, type: skill, system: {masteryLevel: 51, skillBase: {value: 11}}}
    - {shortcode: CTunic, type: armorgear}
    - {shortcode: CLeg, type: armorgear}
    - {shortcode: LtCap, type: armorgear}
    - {shortcode: LtVest, type: armorgear}
    - {shortcode: LtShoe, type: armorgear}
    - {shortcode: Dgr, type: weapongear, system: {assocSkill: Dagger (Dagger)}}
    - {shortcode: SBw, type: weapongear, system: {assocSkill: Shortbow (Bow)}}
    - {shortcode: ArwSbw, type: missilegear, system: {quantity: 12}}
    - {shortcode: beltpouchl3, type: containergear}
    - {shortcode: pence, type: miscgear, system: {quantity: 73}}
    - {shortcode: pursebuckram, type: containergear, name: Coin purse}
  system:
    species: human
    sunsign: aralius
    move: {base: 12}
    abilities:
      strength: {base: 11}
      stamina: {base: 16}
      dexterity: {base: 13}
      agility: {base: 12}
      intelligence: {base: 10}
      aura: {base: 10}
      will: {base: 11}
      eyesight: {base: 9}
      hearing: {base: 11}
      smell: {base: 6}
      voice: {base: 0}
      comeliness: {base: 8}
      morality: {base: 3}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 16}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 6}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 6}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 8}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 7}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 8}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 4}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 3}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 3}}
    - {model: sohl-sohl-skill-archery, system: {masteryLevelBase: 90}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 64}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 58}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 0}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 83}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 57}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 89}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 75}}
    - {model: sohl-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 0}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 85}}
    - {model: sohl-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 54}}
    - {model: sohl-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: sohl-sohl-mysticalability-sprt}
    - {model: sohl-sohl-skill-acro, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-lgdm, system: {masteryLevelBase: 65}}
    - model: sohl-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 0}
    - model: sohl-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 33}
    - {model: sohl-sohl-skill-fltch, system: {masteryLevelBase: 27}}
    - {model: sohl-sohl-skill-lock, system: {masteryLevelBase: 51}}
    - {model: sohl-sohl-armorgear-ctunic}
    - {model: sohl-sohl-armorgear-cleg}
    - {model: sohl-sohl-armorgear-ltcap}
    - {model: sohl-sohl-armorgear-ltvest}
    - {model: sohl-sohl-armorgear-ltshoe}
    - {model: sohl-sohl-weapongear-dgr}
    - {model: sohl-sohl-containergear-beltpouchl3}
    - {model: sohl-sohl-miscgear-pence, system: {quantity: 73}}
    - {model: sohl-sohl-containergear-pouchbuckram, name: Coin purse}
    - {name: Naveh, type: affiliation, system: {shortcode: naveh, subType: divine}}
    - name: Naveh
      type: skill
      system:
        subType: mystical
        shortcode: naveh
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 11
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
**Social Class**: Freeman (guilded)
**Height**: 5 ft 2 in
**Frame**: Medium
**Weight**: 130 lb
**Appearance**: Plain
**Hair Colour**: Blond
**Eye Colour**: Blue
**Voice**: Average
**Obvious Medical Traits**: None
**Apparent Occupation**: Not obvious
**Apparent Wealth**: Moderate
**Weapons**: Dagger, shortbow
**Armour**: Leather vest
**Companions**: None
**Other obvious features**: Mute

# Dossier {#dossier}

**Title**: FFF 332-5 Enforcer
**Birthday**: 15 Peonu 689 (Aralius)
**Appearance**: Age 30, height 5’ 2”, medium frame, weight 130 lb, plain appearance, fair complexion, blond hair, blue eyes
**Medical/Psyche**: Sociopath, mute
**Size**: 5
**Languages**: Hârnic 0/0
**Scripts**: Lakise 11/33
**Religion**: Ritual: Naveh 11/11; Piety: 16
**Armor**: Average cloth tunic and leggings, leather cap, vest and shoes, dagger, shortbow and 12 arrows
**Other Equipment**: Belt pouch
**Valuables**: 73d in silver in a money pouch
**Notes**:

## Biography

Silas was literally born into the Lia-Kavair. His father was a master in the
local chapter; his mother operated one of their brothels. From the time he was a
young boy, Silas showed a complete lack of empathy for others. His behavior was
highly impulsive; he acted on the slightest whim. Violence came naturally to
him; it almost appeared as if he was looking for an excuse to fight. Once he
earned a reputation as mad, bad and dangerous to know, he used it to manipulate
and control others, starting with his own mother. Silas showed no hesitation in
lying, stealing or committing any other number of crimes.

Inevitably, these personality traits led him to kill. His father’s guildmaster
sought to use this wild stallion against his enemies. Silas was happy to oblige.
He murdered (or slapped, in Lia-Kavair slang) without an ounce of remorse. The
problem was, he couldn’t keep his mouth shut, boasting about what he had done
and for whom. He was warned on the first offence, then given a flogging as
punishment for the second. Still he showed no sign of learning. Finally, the
guildmaster had enough. One night, they put a knock out drug his wine; a
back-alley surgeon sliced his vocal cords leaving him mute.

Silas got the message. Knowing another mistake would be his last; he made one
last kill, a wealthy mercantyler. He took his money and left town. Since then,
Silas has moved from city to city. He finds the local chapter and through
rudimentary writing explains his talents. He does a few kills and then moves on.

Being mute makes it hard for Silas to get to know people. That doesn’t make much
difference, as his relationships are superficial at best. He will use and abuse
people to get what he wants.

## Adventure Hooks

Hired Blade. The PCs want an enemy killed. They reach out to the Lia-Kavair. As
it happens, there is a professional slapper in town. Silas will do the job for
the right price and no one can make him talk.

The Hunter. The PCs have made enemies in the Lia-Kavair, so much so, that the
local guildmaster has assigned Silas to deal with them. He will wait and watch
for one of the PCs to be alone before he makes his attempt.

He Killed My Father! A distraught young woman hires the PCs. Her father was a
wealthy mercantyler. The Lia-Kavair tried to shake him down for protection
money. He refused multiple times, putting his faith in bodyguards. Her father
and his two bodyguards were found stabbed to death two days ago. Their patron
knows the Lia-Kavair is responsible, but the sheriff has been bought off and
won’t act. She hires the PCs to kill the killer.

## Credits

This character is taken from "Friends, Foes, and Followers, Parts 17 and 18" on
Lythia.com (Writer: Kerry Mould; Artist: Richard Luschek; Layout: Kerry Mould;
Art Sponsor: Patrick Nilsson), and is "fanon", a derivative work of copyrighted
material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 89 is the mean of the HM3 weapon skills Club 83, Dagger 75, Dagger
  (Dagger) 110.
- Archery 90 is the mean of the HM3 bow skills Bow 73, Shortbow (Bow) 106.
- Ritual Naveh 11 as a mystical skill, beside the Naveh affiliation. Piety 16
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 0 as
  Discourse; Bow 73 as Archery; Shortbow (Bow) 106 as Archery.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 74, Oratory
  0, Unarmed 85.
- Gear carried under its HM3 name on the nearest catalogue item: Coin purse as
  the catalogue's Pouch, buckram.
- HM3 gear with no SoHL counterpart, left off the sheet: Shortbow, Arrow
  (Shortbow).
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
