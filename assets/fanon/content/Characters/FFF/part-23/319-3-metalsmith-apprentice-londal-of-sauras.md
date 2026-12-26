---
shortcode: londalofsauras
name: {full: Londal of Sauras}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [artisan]
  gender: male
  species: humanflk
  age: 15
  born: 705.68
  height: '5'' 11"'
  weight: 149 lbs
  frame: light
  appearance:
    eye_color: brown
    hair_color: brown
    skin_color: medium
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [peoni]}
  packFolder: fffguilded
  affiliations: {fffbaggagetrain: {rank: 1}}
  occupation: Blacksmith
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 24, skillBase: {value: 12}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 72, skillBase: {value: 12}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 86, skillBase: {value: 16}}
    - shortcode: peoni
      type: skill
      system: {masteryLevel: 14, skillBase: {value: 14}, ritual: {piety: 13}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 48, skillBase: {value: 12}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 51, skillBase: {value: 17}}}
    - shortcode: dagger
      type: skill
      name: Knife (Dagger)
      system: {shortcode: knifedagger, masteryLevel: 70, skillBase: {value: 17}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 48, skillBase: {value: 16}}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 48, skillBase: {value: 16}}}
    - {shortcode: fletching, type: skill, system: {masteryLevel: 34, skillBase: {value: 17}}}
    - {shortcode: metalcraft, type: skill, system: {masteryLevel: 52, skillBase: {value: 17}}}
    - shortcode: metalcraft
      type: skill
      name: Blacksmith (Metalcraft)
      system: {shortcode: blacksmithmetalcraft, masteryLevel: 64, skillBase: {value: 17}}
    - {shortcode: mining, type: skill, system: {masteryLevel: 30, skillBase: {value: 15}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 34, skillBase: {value: 17}}}
    - {shortcode: CTunic, type: armorgear}
    - name: Cloth Shirt
      type: armorgear
      system:
        material: Cloth
        locations: [Forearm, Elbow, Upper Arm, Shoulder, Thorax, Abdomen]
        protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    - {shortcode: CLeg, type: armorgear}
    - {name: Swaddle, type: miscgear, system: {quantity: 1}}
    - {shortcode: CCap, type: armorgear}
    - {shortcode: LtShoe, type: armorgear}
    - {shortcode: Kni, type: weapongear, system: {assocSkill: "Knife (Dagger)"}}
    - {shortcode: beltpouchl3, type: containergear}
    - {shortcode: pence, type: miscgear, system: {quantity: 8}}
  system:
    species: human
    sunsign: feniri
    move: {base: 12}
    abilities:
      strength: {base: 13}
      stamina: {base: 15}
      dexterity: {base: 18}
      agility: {base: 14}
      intelligence: {base: 14}
      aura: {base: 12}
      will: {base: 11}
      eyesight: {base: 15}
      hearing: {base: 14}
      smell: {base: 11}
      voice: {base: 10}
      comeliness: {base: 12}
      morality: {base: 10}
sohl:
  items:
    - {model: sohl-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: sohl-sohl-attribute-end, system: {scoreBase: 15}}
    - {model: sohl-sohl-attribute-dex, system: {scoreBase: 18}}
    - {model: sohl-sohl-attribute-agl, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-per, system: {scoreBase: 15}}
    - {model: sohl-sohl-attribute-snt, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-cml, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-aur, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-wil, system: {scoreBase: 11}}
    - {model: sohl-sohl-attribute-rea, system: {scoreBase: 14}}
    - {model: sohl-sohl-attribute-cre, system: {scoreBase: 12}}
    - {model: sohl-sohl-attribute-emp, system: {scoreBase: 8}}
    - {model: sohl-sohl-attribute-elo, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-mor, system: {scoreBase: 10}}
    - {model: sohl-sohl-attribute-voi, system: {scoreBase: 10}}
    - {model: sohl-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-awar, system: {masteryLevelBase: 52}}
    - {model: sohl-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-clmb, system: {masteryLevelBase: 60}}
    - {model: sohl-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-dscr, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-folklr, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-init, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-intr, system: {masteryLevelBase: 48}}
    - {model: sohl-sohl-skill-jump, system: {masteryLevelBase: 56}}
    - {model: sohl-sohl-skill-melee, system: {masteryLevelBase: 54}}
    - {model: sohl-sohl-skill-dge, system: {masteryLevelBase: 70}}
    - {model: sohl-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-sing, system: {masteryLevelBase: 33}}
    - {model: sohl-sohl-skill-stlth, system: {masteryLevelBase: 39}}
    - {model: sohl-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: sohl-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: sohl-sohl-skill-thro, system: {masteryLevelBase: 60}}
    - {model: sohl-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: sohl-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: sohl-sohl-mysticalability-sprt}
    - model: sohl-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 72}
    - model: sohl-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 86}
    - {model: sohl-sohl-skill-fltch, system: {masteryLevelBase: 34}}
    - {model: sohl-sohl-skill-mtlc, system: {masteryLevelBase: 52}}
    - model: sohl-sohl-skill-mtlc
      name: Blacksmith (Metalcraft)
      system: {shortcode: mtlcblacksmithmetalcraft, masteryLevelBase: 64}
    - {model: sohl-sohl-skill-wpnc, system: {masteryLevelBase: 34}}
    - {model: sohl-sohl-armorgear-ctunic}
    - {model: sohl-sohl-armorgear-cleg}
    - {model: sohl-sohl-armorgear-ccap}
    - {model: sohl-sohl-armorgear-ltshoe}
    - {model: sohl-sohl-weapongear-kni}
    - {model: sohl-sohl-containergear-beltpouchl3}
    - {model: sohl-sohl-miscgear-pence, system: {quantity: 8}}
    - {name: Peoni, type: affiliation, system: {shortcode: peoni, subType: divine}}
    - name: Peoni
      type: skill
      system:
        subType: mystical
        shortcode: peoni
        skillBaseFormula: "sb(attr.wil, attr.rea)"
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
**Apparent Age**: Youth
**Culture**: Feudal
**Social Class**: Freeman (guilded)
**Height**: 5 ft 11 in
**Frame**: Light
**Weight**: 149 lb
**Appearance**: Average
**Hair Colour**: Brown
**Eye Colour**: Hazel
**Voice**: Average
**Obvious Medical Traits**: Birthmarks
**Apparent Occupation**: Blacksmiths Apprentice
**Apparent Wealth**: Little
**Weapons**: Knife
**Armour**: None
**Companions**: Tumis of Queldstan, Baggage train
**Other obvious features**: Birthmarks

# Dossier {#dossier}

**Title**: FFF 319-3 Metalsmith Apprentice
**Birthday**: 8 Kelen 705 (Feniri)
**Appearance**: Age 15, height 5’ 11”, light frame, weight 149 lb, average appearance, medium complexion, brown hair, brown eyes
**Medical/Psyche**: Birthmarks/Pyromania Mild (55)
**Size**: 6
**Languages**: Hârnic 12/72
**Scripts**: Lakise 16/86
**Religion**: Peoni Ritual: 14/14; Piety: 13
**Armor**: Wool tunic, shirt, pants, swaddle and cap, leather shoes, eating knife.
**Other Equipment**: Belt pouch
**Valuables**: 8d in silver
**Notes**:

## Biography

Blacksmith Apprentice

Londal, the third son of an innkeeper, was fortunate that his father found him
an apprenticeship with the master blacksmith Tumis of Queldstan, who smithed for
the Company of the Copper Hook. Queldstan mostly smiths from the back of a
baggage train cart and specializes in smithing from austere environments. He is
also very knowledgeable about making and utilizing bog iron. Londal is learning
smithing in the traditional sense, by starting with a crawl-walk-run,
methodology. However, most don’t learn from the back of a wagon, drenched in
swamp water, and suffering from extremes of hot or cold in the natural
environment.

Londal has been accepted as a member of the baggage train, and he has made
friends with Dube the porter and the mute teamster “Foulk the Loud”, who will
patiently listen to Londal’s gripes. Ebon of Vastin, the baggage train
laundress, mothers him. Most of the rest treat him like an annoying younger
brother. He holds the T’kelen (Sergeant) Rasczak, leader of the Roughnecks, in
great esteem. Londal has been known to get in trouble, horsing around with the
squire Ryle Risalsin. Londal looks for ways to impress the Copper Hook
Roughnecks, but should spend more time trying to impress his blacksmith master.

Besides the chores assigned to him by Tumis, Londal also has many tedious tasks
for the baggage train, usually involving the care of the oxen and maintenance of
the carts. He is often referred to by both members of the baggage train and the
Roughnecks as “Fetch” or “Gopher”, especially when they are looking for someone
to perform menial tasks, which there never seems to be an end to.

Londal has a slightly unhealthy fascination with fire, which would probably have
come to others' attention by now if he were not as frequently wet as he is or
found in the company of smiths and Agrikans. So far, no one has noticed this
tendency.

## Adventure Hooks

Fetching a bucket of water. The PCs find themselves creek side when a youngish
whistling man emerges from the brush carrying a couple of buckets. He looks at
the PCs, turns, and runs hollering as he goes from whence; he came.

Thick as thieves. The PCs are approached in an inn by a pair of teen boys who
seem eager to get into a game of chance, be it cards, dice, or tiddlywinks, so
long as gambling is involved. They are also willing to get their hands on
inebriants.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 23" on
Lythia.com (Writer: Phil Calkins; Editors: Lauri Tuiskuharju, Joe Adams, Kerry
Mould; Artist: Richard Luschek; Layout: Kerry Mould; Art Sponsor: Phil & Hunter
Calkins), and is "fanon", a derivative work of copyrighted material by Columbia
Games Inc. and N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 54 is the mean of the HM3 weapon skills Dagger 51, Knife (Dagger) 70,
  Shield 48, Spear 48.
- Ritual Peoni 14 as a mystical skill, beside the Peoni affiliation. Piety 13
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 48 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 65, Oratory
  24, Unarmed 60, Mining 30.
- HM3 gear with no SoHL counterpart, left off the sheet: Cloth Shirt, Swaddle.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
