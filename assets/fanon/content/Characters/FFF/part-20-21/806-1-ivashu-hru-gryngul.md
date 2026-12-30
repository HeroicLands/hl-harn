---
shortcode: gryngul
name: {full: Gryngul}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [warrior]
  gender: none
  species: hru
  age: 452
  born: 267.76
  height: '13'' 0"'
  weight: 6500 lbs
  frame: massive
  appearance: {eye_color: grey, complexion: [], extra_features: []}
  harnworld: {realm: "", ritual: [ilvir]}
  packFolder: fffnonhumans
  occupation: Hru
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 69, skillBase: {value: 23}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 136, skillBase: {value: 36}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 46, skillBase: {value: 23}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 45, skillBase: {value: 10}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 72, skillBase: {value: 24}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 39, skillBase: {value: 8}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 45, skillBase: {value: 12}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 34, skillBase: {value: 10}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 35, skillBase: {value: 11}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 28, skillBase: {value: 7}}}
    - shortcode: language
      type: skill
      name: "Language: Ivashi"
      system: {masteryLevel: 71, skillBase: {value: 11}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {shortcode: languageharnic, masteryLevel: 31, skillBase: {value: 11}}
    - shortcode: language
      type: skill
      name: "Language: Jarinese"
      system: {shortcode: languagejarinese, masteryLevel: 31, skillBase: {value: 11}}
    - shortcode: ilvir
      type: skill
      system: {masteryLevel: 9, skillBase: {value: 9}, ritual: {piety: 25}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 60, skillBase: {value: 11}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 40, skillBase: {value: 10}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 31, skillBase: {value: 6}}}
    - shortcode: folklore
      type: skill
      name: Ivashu (Folklore)
      system: {masteryLevel: 36, skillBase: {value: 11}}
    - name: Boulder
      type: weapongear
      system:
        assocSkill: Throwing
        notes: "Thrown. AML 72. Short 2/16, medium 4/15, long 8/14, extreme 16/13."
    - name: Natural armor
      type: armorgear
      system:
        material: Natural
        locations:
          - Skull
          - Face
          - Neck
          - Shoulder
          - Upper Arm
          - Elbow
          - Forearm
          - Hand
          - Thorax
          - Abdomen
          - Hip
          - Groin
          - Thigh
          - Knee
          - Calf
          - Foot
        protection: {blunt: 12, edged: 11, piercing: 10, fire: 10}
    - {name: Punch, type: weapongear, system: {assocSkill: Unarmed, blunt: 13}}
    - {name: Trample, type: weapongear, system: {assocSkill: Unarmed, blunt: 14}}
    - {name: Head butt, type: weapongear, system: {assocSkill: Unarmed, blunt: 14}}
  system:
    species: hru
    sunsign: feniri
    move: {base: 6}
    abilities:
      strength: {base: 56}
      stamina: {base: 40}
      dexterity: {base: 8}
      agility: {base: 6}
      intelligence: {base: 14}
      aura: {base: 9}
      will: {base: 13}
      eyesight: {base: 9}
      hearing: {base: 10}
      smell: {base: 6}
      voice: {base: 5}
      comeliness: {base: 10}
      morality: {base: 12}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 5}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 69}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 35}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, name: Ivashu (Folklore), system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 46}}
    - {model: commons-sohl-skill-melee, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 31}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 72}}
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
      name: "Language: Ivashi"
      system: {shortcode: langivashi, masteryLevelBase: 71}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 31}
    - model: commons-sohl-skill-lang
      name: "Language: Jarinese"
      system: {shortcode: langjarinese, masteryLevelBase: 31}
    - {name: Ilvir, type: affiliation, system: {shortcode: ilvir, subType: divine}}
    - name: Ilvir
      type: skill
      system:
        subType: mystical
        shortcode: ilvir
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 9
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

**Species**: Hru
**Sex**: Neuter
**Apparent Age**: Unknown
**Culture**: Ivashu
**Social Class**: N/A
**Height**: 13 ft 0 in
**Frame**: Massive
**Weight**: 6,500 lb
**Appearance**: Frightening
**Hair Colour**: None
**Eye Colour**: Grey
**Voice**: Unpleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: N/A
**Apparent Wealth**: None
**Weapons**: None
**Armor**: None
**Companions**: Sometimes Ilviran priests
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 806-1 Ivashu Hru
**Birthday**: 16 Kelen 267 (Feniri)
**Appearance**: Age 452, height 13’ 0”, massive frame, weight 6500 lb, rocky appearance, grey complexion, no hair, grey eyes
**Medical/Psyche**: None
**Size**: 99
**Languages**: Ivashi 11/71, Hârnic 11/31, Jarinese 11/31
**Religion**: Ritual: Ilvir 9/9; Piety: 25
**Armor**: None
**Other Equipment**: None
**Valuables**: None
**Notes**: * = Throwing for accuracy is covered under Missile Combat (HM3 Combat 15). A rock is treated as a Melee weapon on the Missile Data Table; a boulder is a low velocity missile and thus can be dodged at full ML. It is recommended that GMs utilize the optional Size Modifiers (Bestiary 1). A Hru is “Very Large” which is two “steps” above a human (Medium) opponent. Thus, a -20 EML modifier would apply for accuracy, regardless of range, but the impact (per die) would be +2. Gryngul can be differentiated from other Hru by the markings on his left hand and shoulder. He has allowed the priests of the Dark Order to chisel Ilviran symbols into his skin. They represent his connection to his maker and his alliance with the priests.

## Biography

Gryngul started its most recent incarnation 452 years ago. It awoke in the Court
of Ilvir and spent its first decade there. Eventually, Ilvir sent it out into
the world. It climbed out of the Pit and entered the strange world of Hârn.
Gryngul scaled the mountains until it found others of its kind. It joined a
group of 20 Hru and spent centuries roaming the mountain ranges of Hârn by
night.

Eventually, Gryngul felt an urge to return to Araka-Kalai. Returning via the
Falling Stream [see Caverns of Araka-Kalai] it entered the cave system that lies
under and around the Pit. Unimpeded by the cold, wet conditions, and able to
draw sustenance from the stone itself, it was in no rush. It spent decades
exploring everywhere its massive size allowed, including underwater. Gryngul has
probably been in more of the cavern network than anyone currently alive. It got
to know other Ivashu and the strange humans who ventured into the caves.

Very recently (in Hru terms), a new group of humans arrived. Gryngul realised
their leader was a fellow Ivashu who looked human. Unlike the others humans,
these ones stayed. After observing for a while, it introduced itself. Gryngul
has become friendly with the Dark Order and often joins their services or acts
as a sentry or guardian. During the day, Gryngul rests among the rubble near the
Maker’s Abyss and will be indistinguishable from the rest of the stones. If
disturbed while in this state, Gryngul will transform and challenge intruders.

It can speak Ivashi but understands a smattering of Hârnic and Jarinese. The
Hru’s rumbling voice is an effective warning signal for members of the Dark
Order in nearby caverns. If attacked, or otherwise provoked, Gryngul will
attempt to smash opponents or hurl them into the chasm. While not particularly
accurate, it is quite capable of throwing small boulders with alarming force and
will sometimes do so to discourage opponents. Despite its intimidating
appearance, the hru is unlikely to attack without cause. Unable to pursue those
who flee across the bridge, it will take up position at the north end and
patiently await their return.

## Adventure Hooks

A Gentle Soul. The PCs become trapped in the caverns below Araka-Kalai. Just
when all hope is lost, a nearby pile of boulders sits up. Its voice is like two
rocks scraping together, but it seems friendly.

Witness To History. The PCs have heard about things that happened several
centuries ago. The rumour is that there is a Hru living in the caverns that
witness the event. If they can find it, perhaps they can get it to share what it
saw first hand.

## Credits

This character is taken from "Friends, Foes, and Followers, Parts 20-21" on
Lythia.com (Writers: Rob Barnes, Kerry Mould; Artist: Richard Luschek; Layout:
Kerry Mould; Art Sponsor: Kerry Mould), and is "fanon", a derivative work of
copyrighted material by Columbia Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Ritual Ilvir 9 as a mystical skill, beside the Ilvir affiliation. Piety 25 has
  no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 35 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 136,
  Oratory 34, Unarmed 40.
- HM3 gear with no SoHL counterpart, left off the sheet: Boulder, Natural armor,
  Punch, Trample, Head butt.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
