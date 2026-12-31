---
shortcode: gravithofdray
name: {full: Gravith of Dray}
type: being
subType: character
tags: []
data:
  icon: image-fff3081tok
  templatePriority: 1
  archetypes: [artisan, healer]
  gender: male
  species: humanflk
  age: 42
  born: 677.318
  height: 5' 8"
  weight: 153 lbs
  frame: medium
  appearance:
    eye_color: hazel
    hair_color: brown
    skin_color: fair
    complexion: [clear]
    extra_features: [a limp in the right leg, Slight stoop]
  harnworld: {realm: "", ritual: [halea]}
  packFolder: fffguilded
  occupation: Embalmer
  items:
    - {key: pursebuckram, model: commons-note-containergear-pursebuckram}
    - {key: dgr, model: commons-note-weapongear-dgr}
    - {key: wtunic, model: commons-note-armorgear-wtunic}
    - {key: wleg, model: commons-note-armorgear-wleg}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - {key: beltpouchl3, model: commons-note-containergear-beltpouchl3}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 237}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 46, skillBase: {value: 11}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 64, skillBase: {value: 12}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 39, skillBase: {value: 8}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 35, skillBase: {value: 11}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 62, skillBase: {value: 15}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 63, skillBase: {value: 15}}}
    - shortcode: musician
      type: skill
      name: Flute (Musician)
      system: {masteryLevel: 32, skillBase: {value: 13}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 47, skillBase: {value: 13}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 34, skillBase: {value: 13}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 61, skillBase: {value: 14}}}
    - shortcode: rhetoric
      type: skill
      name: Interrogation (Rhetoric)
      system: {shortcode: interrogationrhetoric, masteryLevel: 82, skillBase: {value: 14}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 38, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 74, skillBase: {value: 14}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 86, skillBase: {value: 16}}
    - {shortcode: halea, type: skill, system: {masteryLevel: 14, skillBase: {value: 14}}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 69, skillBase: {value: 13}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 73, skillBase: {value: 15}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 30, skillBase: {value: 6}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 65, skillBase: {value: 16}}}
    - {shortcode: whip, type: skill, system: {masteryLevel: 57, skillBase: {value: 16}}}
    - shortcode: whip
      type: skill
      name: Bullwhip (Whip)
      system: {shortcode: bullwhipwhip, masteryLevel: 74, skillBase: {value: 16}}
    - {shortcode: alchemy, type: skill, system: {masteryLevel: 53, skillBase: {value: 16}}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 91, skillBase: {value: 17}}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 55, skillBase: {value: 17}}}
    - shortcode: herblore
      type: skill
      name: "Herblore: Poison"
      system: {shortcode: herblorepoison, masteryLevel: 70, skillBase: {value: 17}}
    - {shortcode: perfumery, type: skill, system: {masteryLevel: 42, skillBase: {value: 17}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 66, skillBase: {value: 18}}}
    - shortcode: physician
      type: skill
      name: Surgeon (Physician)
      system: {shortcode: surgeonphysician, masteryLevel: 60, skillBase: {value: 18}}
    - shortcode: physician
      type: skill
      name: Torturer (Physician)
      system: {shortcode: torturerphysician, masteryLevel: 92, skillBase: {value: 18}}
    - {shortcode: woodcraft, type: skill, system: {masteryLevel: 40, skillBase: {value: 16}}}
  system:
    species: human
    sunsign: masara
    move: {base: 6}
    abilities:
      strength: {base: 12}
      stamina: {base: 7}
      dexterity: {base: 16}
      agility: {base: 6}
      intelligence: {base: 15}
      aura: {base: 8}
      will: {base: 16}
      eyesight: {base: 17}
      hearing: {base: 10}
      smell: {base: 18}
      voice: {base: 11}
      comeliness: {base: 12}
      morality: {base: 10}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 11}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 63}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 46}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook}
    - {model: commons-sohl-skill-dnce}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw}
    - {model: commons-sohl-skill-folklr}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 69}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 47}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-pysn, name: Torturer (Physician), system: {masteryLevelBase: 92}}
    - {model: commons-sohl-skill-ridg}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 38}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 35}}
    - {model: commons-sohl-skill-srvl}
    - {model: commons-sohl-skill-spirit}
    - {model: commons-sohl-skill-swim}
    - {model: commons-sohl-skill-thtcs}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 62}}
    - {model: commons-sohl-skill-bflkbite}
    - {model: commons-sohl-skill-bflkgrab}
    - {model: commons-sohl-skill-bflkheadbutt}
    - {model: commons-sohl-skill-bflkkick}
    - {model: commons-sohl-skill-limbblock}
    - {model: commons-sohl-skill-press}
    - {model: commons-sohl-skill-bflkpunch}
    - {model: commons-sohl-skill-trip}
    - {model: commons-sohl-mysticalability-sprt}
    - {model: commons-sohl-skill-musc, name: Flute (Musician), system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-lang, name: "Language: Harnic", system: {masteryLevelBase: 74}}
    - {model: commons-sohl-skill-script, name: "Script: Lakise", system: {masteryLevelBase: 86}}
    - {model: commons-sohl-mysticalability-alch, system: {masteryLevelBase: 53}}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 91}}
    - {model: commons-sohl-skill-herb, name: "Herblore: Poison", system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-pfmy, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {name: Halea, type: affiliation, system: {shortcode: halea, subType: divine}}
    - name: Halea
      type: skill
      system:
        subType: mystical
        shortcode: halea
        skillBaseFormula: sb(attr.wil, attr.rea)
        masteryLevelBase: 14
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
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 3
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Upper Arm
            shortcode: rupaloc
            bodyPartCode: rarmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Elbow
            shortcode: relbloc
            bodyPartCode: rarmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Forearm
            shortcode: rfraloc
            bodyPartCode: rarmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Hand
            shortcode: rhandloc
            bodyPartCode: rarmpart
            bleedingSusceptibility: none
            amputability: high
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Shoulder
            shortcode: lshldloc
            bodyPartCode: larmpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 3
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Upper Arm
            shortcode: lupaloc
            bodyPartCode: larmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Elbow
            shortcode: lelbloc
            bodyPartCode: larmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Forearm
            shortcode: lfraloc
            bodyPartCode: larmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Hand
            shortcode: lhandloc
            bodyPartCode: larmpart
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
            bleedingSusceptibility: medium
            amputability: low
            shockValue: 3
            probWeight: 40
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Knee
            shortcode: rkneeloc
            bodyPartCode: rlegpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Calf
            shortcode: rcalfloc
            bodyPartCode: rlegpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Foot
            shortcode: rfootloc
            bodyPartCode: rlegpart
            bleedingSusceptibility: none
            amputability: medium
            shockValue: 2
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Thigh
            shortcode: lthghloc
            bodyPartCode: llegpart
            bleedingSusceptibility: medium
            amputability: low
            shockValue: 3
            probWeight: 40
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Knee
            shortcode: lkneeloc
            bodyPartCode: llegpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Calf
            shortcode: lcalfloc
            bodyPartCode: llegpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Foot
            shortcode: lfootloc
            bodyPartCode: llegpart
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

![[fff3081|Gravith of Dray]]{float=top-left}

**Apparent Age**: Middle aged
**Culture**: Feudal
**Social Class**: Freeman (guilded)
**Height**: 5 ft 8 in
**Frame**: Medium
**Weight**: 153 lb
**Appearance**: Average
**Hair Colour**: Brown
**Eye Colour**: Hazel
**Voice**: Unpleasant
**Obvious Medical Traits**: Limp, right leg
**Apparent Occupation**: Embalmer
**Apparent Wealth**: Well off
**Weapons**: None
**Armor**: None
**Companions**: None
**Other obvious features**: Slight stoop

# Dossier {#dossier}

**Title**: FFF 308-1 Embalmer
**Birthday**: 18 Navek 677
**Appearance**: Age 42, height 5' 8", medium frame, weight 153 lb, average appearance, fair complexion, brown hair, hazel eyes
**Medical/Psyche**: Badly healed right leg, limp
**Size**: 6
**Armor**: Heavy wool tunic and leggings, leather shoes, dagger
**Other Equipment**: Belt pouch
**Valuables**: 237d in silver in a money pouch
**Notes**:

## Biography

Mysterious and secretive, Gravith of Dray has few he would call friends. His intimate knowledge of the many and varied "faces of death" and the unfortunate odor of corpses, which linger on his skin and clothes, inspire fear and revulsion in the uneducated. Rumors that he is a disciple of Morgath or Naveh surface regularly. His antisocial nature and gruff tone do little to quell the stories.

A fourth-generation embalmer, he learned his trade from his father. A bad limp, caused by a horse kick when he was a boy, and a slight stoop made him an object of ridicule and scorn as a child, resulting in his poor social skills. At nineteen, while picking up the body of a dead criminal at the local castle, he observed the lord torturing a captured spy. Innocently, Gravith piped up "you will kill him if you keep doing that." Intrigued, the lord asked Gravith when he would do, and soon, he was the official torturer. He conducted many experiments on unwilling victims. They all talked in the end. As a result, he developed a clearer understanding of death and dying.

Eventually, Gravith tired of torture; there was no more it could teach him. He began to study medicine, herbs and healing, eventually working as a field surgeon for a rather down-on-their-luck mercenary unit who couldn't afford a real physician. This taught him a great deal about weapons and the wounds they inflict. The function and frailty of the human body still fascinate him.

Today he maintains an honest franchise and is moderately active in his guild and in the Mangai. He lives and works alone; he has almost no ability to connect emotionally with other human beings and many shun him socially, but none deny his ability, or the unseemly joy he seems to find in his morbid work.

Gravith's knowledge of dead bodies and the many ways they can reach that state has been instrumental in solving a number of mysterious deaths investigated by the Pentacle. He appreciates the opportunity to put his skills to work in a productive way, and he truly values the few friendships he has acquired through the Astrologer.

## Adventure Hooks

Vicious Rumour. While investigating a mystery, the PCs come across stories of Morgathian or Navehan activities. The locals tell them that they think the embalmer is one of them. He is innocent and unconnected to the event, but if the PCs watch him they will see him engaging in weird and suspicious behaviour.

Torturer Extraordinaire. One of the PCs has been arrested. If they refuse to talk, Gravith is brought in to "loosen their lying tongue."

## Credits

This character is taken from "Friends, Foes, and Followers, Vol. 1" on Lythia.com (<https://www.lythia.com/game_aides/friends-foes-followers-volume-1/>), by Kerry Mould, with illustrations by Richard Luscheck and Juha Makkonen, and is "fanon", a derivative work of copyrighted material by Columbia Games Inc. and N. Robin Crossby.
