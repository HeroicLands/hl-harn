---
shortcode: alicheytheramali
name: {full: Alichey the Ramali}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [warrior]
  gender: female
  species: humanflk
  age: 12
  born: 707.76
  height: '5'' 2"'
  weight: 104 lbs
  frame: scant
  appearance:
    eye_color: hazel
    hair_color: brown
    skin_color: dark
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [oyinath]}
  packFolder: fffbarbarians
  occupation: Slave
  items:
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - key: dgr
      model: commons-note-weapongear-dgr
      name: "Bone dagger"
      hm3:
        system:
          assocSkill: "Bone dagger (Dagger)"
          weaponQuality: 9
          blunt: 0
          edged: 1
          piercing: 3
    - {key: beltpouchl3, model: commons-note-containergear-beltpouchl3}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 64, skillBase: {value: 14}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 45, skillBase: {value: 11}}}
    - shortcode: throwing
      type: skill
      name: Throwing Stick (Throwing)
      system: {shortcode: throwingstickthrowing, masteryLevel: 50, skillBase: {value: 11}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: lovecraft, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 20, skillBase: {value: 10}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - shortcode: language
      type: skill
      name: "Language: Jarinese (Gozyada)"
      system: {masteryLevel: 61, skillBase: {value: 11}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {shortcode: languageharnic, masteryLevel: 33, skillBase: {value: 11}}
    - name: Oyinath
      type: skill
      system: {masteryLevel: 11, skillBase: {value: 11}, ritual: {piety: 8}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 85, skillBase: {value: 17}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 45, skillBase: {value: 13}}}
    - shortcode: dagger
      type: skill
      name: Bone dagger (Dagger)
      system: {shortcode: bonedaggerdagger, masteryLevel: 50, skillBase: {value: 13}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: hidework, type: skill, system: {masteryLevel: 26, skillBase: {value: 13}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {name: Armband, type: miscgear, system: {quantity: 1, notes: Left}}
    - {name: Throwing stick, type: miscgear, system: {quantity: 1}}
    - {name: Necklace, type: miscgear, system: {quantity: 1, notes: Teeth}}
    - {name: Bandolier, type: miscgear, system: {quantity: 1, notes: Bones}}
    - {name: No value, type: miscgear, system: {quantity: 1}}
    - name: Hide tunic and armband
      type: armorgear
      system:
        material: Hide (quilt)
        locations: [Shoulder, Upper Arm, Forearm, Thorax, Abdomen, Hip, Groin, Thigh]
        protection: {blunt: 4, edged: 2, piercing: 1, fire: 3}
  system:
    species: human
    sunsign: feniri
    move: {base: 17}
    abilities:
      strength: {base: 8}
      stamina: {base: 17}
      dexterity: {base: 15}
      agility: {base: 17}
      intelligence: {base: 11}
      aura: {base: 11}
      will: {base: 13}
      eyesight: {base: 10}
      hearing: {base: 15}
      smell: {base: 12}
      voice: {base: 10}
      comeliness: {base: 10}
      morality: {base: 8}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 10}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 64}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 85}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: commons-sohl-mysticalability-sprt}
    - model: commons-sohl-skill-thro
      name: Throwing Stick (Throwing)
      system: {shortcode: throthrowingstickthrowing, masteryLevelBase: 50}
    - model: commons-sohl-skill-lang
      name: "Language: Jarinese (Gozyada)"
      system: {shortcode: langjarinesegozyada, masteryLevelBase: 61}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 33}
    - {model: commons-sohl-skill-hide, system: {masteryLevelBase: 26}}
    - {name: Oyinath, type: affiliation, system: {shortcode: oyinath, subType: divine}}
    - name: Oyinath
      type: skill
      system:
        subType: mystical
        shortcode: oyinath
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
**Sex**: Female
**Apparent Age**: Youth
**Culture**: Tribal
**Social Class**: Slave
**Height**: 5 ft 2 in
**Frame**: Scant
**Weight**: 104 lb
**Appearance**: Average
**Hair Colour**: Brown
**Eye Colour**: Hazel
**Voice**: Average
**Obvious Medical Traits**: Birthmark, left torso
**Apparent Occupation**: None
**Apparent Wealth**: None
**Weapons**: Throwing stick and bone dagger
**Armor**: Hides
**Companions**: None
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 299-1 Other Barbarian Gozyda
**Birthday**: 16 Kelen 707 (Feniri)
**Appearance**: Age 12, height 5’ 2”, scant frame, weight 104 lb, average appearance, dark complexion, brown hair, hazel eyes
**Medical/Psyche**: Birthmark on the left side of her torso
**Size**: 4
**Languages**: Jarinese (Gozyada) 11/61, Hârnic 11/33
**Religion**: Ritual: Oyinath 11/11; Piety: 8
**Armor**: Hide tunic and armband (left), leather shoes; throwing stick, bone dagger.
**Other Equipment**: Belt pouch
**Valuables**: Necklace (teeth) and bandolier (bones), no value
**Notes**:

## Biography

Alichey the Ramali is alone. Small, underfed, dressed in hides and armed with
only a throwing stick and a bone knife, she has a courage that is driven by
desperation. She speaks some broken Hârnic, but mostly just grunts when she
speaks at all. Over the last year, a series of encounters with other Ramali
clans, Mimeya tribesmen and legion patrols from Tharda, left the 13 year old as
the last survivor of her clan. She only avoided a frozen death last winter
because she was captured by a couple of fur trappers southeast of Telen.

The trappers kept her for a month in a makeshift pen and had plans to sell her
as a slave in the spring. While they did feed her and provide some protection
from the winter cold, one of the trappers also abused her. This behaviour did
not sit well with his partner and, as spring approached, he released her late
one night. He gave her back her meagre possessions, including a few trinkets
made of teeth and bone, and a small sack of food. They are valueless to others
but were made by Alichey’s mother and are the last physical connection she has
to her past.

Over the last month, in an effort to avoid recapture and dodge other Ramali
bands, Alichey has moved to a new location every day. When her supplies ran out
she survived by killing the birds with her throwing stick and scavenging from
the refuse piles of the odd camp or two she has run across. Alichey is well
aware that any Ramali band that encounters would almost certainly kill her and
eat her; she believes the Mimeya would do the same.

Alichey has concluded that the Salt Route is her only hope of survival. In the
past, travellers left food for her clan. Her plan is to follow one of the Great
Caravans and scavenge off their garbage while avoiding any bands of roving
Gozyda or Tulwyn. At some point desperation may drive her to sneak into a
caravan camp to steal whatever she can.

## Adventure Hooks

Hot Pursuit. When a PC steps behind a few trees to relieve themselves, a small
savage girl bursts out of the deeper woods, barely noticing the PC as she races
by. Moments later, several large Ramali warriors follow her, hot on the trail.
They spot the PC and caravan guards just beyond the trees and break off pursuit.
Alichey stands, breathless, in the middle of the caravan.

Hungry Thief. Driven by desperation, Alichey has entered the campsite in an
effort to steal some food. She will attempt to take any remaining prepared food
by the campfire. If nothing is easily accessible, she will look for something
edible from the wagons, being careful not to disturb the guards or sleeping
travellers. If she is spotted, she will run back into the wilderness.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 19" on
Lythia.com (Writer: Chris Nugent; Artist: Richard Luschek; Layout: Kerry Mould;
Reviewer: Rob Barnes; Art Sponsor: Chris Nugent), and is "fanon", a derivative
work of copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 48 is the mean of the HM3 weapon skills Dagger 45, Bone dagger (Dagger) 50.
- Ritual Oyinath 11 as a mystical skill, beside the Oyinath affiliation. Piety 8
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 33 as
  Discourse; Hidework 26 as Hideworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 65,
  Lovecraft 36, Oratory 20, Oyinath 11, Unarmed 52, Foraging 39.
- Gear carried under its HM3 name on the nearest catalogue item: Bone dagger as
  the catalogue's Dagger.
- HM3 gear with no SoHL counterpart, left off the sheet: Armband, Throwing
  stick, Necklace, Bandolier, No value, Hide tunic and armband.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
