---
shortcode: sernoftargen
name: {full: Sern of Targen}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [trader]
  gender: male
  species: humanflk
  height: '5'' 6"'
  weight: 130 lbs
  frame: light
  appearance: {eye_color: brown, hair_color: brown, complexion: [], extra_features: []}
  harnworld: {realm: "", ritual: [halea]}
  packFolder: fffguilded
  occupation: Mercantyler
  items:
    - {key: crobe, model: commons-note-armorgear-crobe}
    - {key: cleg, model: commons-note-armorgear-cleg}
    - {key: ccap, model: commons-note-armorgear-ccap}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 44, skillBase: {value: 11}}}
    - {shortcode: dancing, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 36, skillBase: {value: 9}}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 32, skillBase: {value: 8}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 45, skillBase: {value: 9}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 33, skillBase: {value: 11}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 84, skillBase: {value: 14}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 83, skillBase: {value: 13}}
    - shortcode: language
      type: skill
      name: "Language: Orbaalese"
      system: {shortcode: languageorbaalese, masteryLevel: 39, skillBase: {value: 13}}
    - shortcode: language
      type: skill
      name: "Language: Taelda"
      system: {shortcode: languagetaelda, masteryLevel: 52, skillBase: {value: 13}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 80, skillBase: {value: 10}}
    - shortcode: script
      type: skill
      name: "Script: Runic"
      system: {shortcode: scriptrunic, masteryLevel: 80, skillBase: {value: 10}}
    - shortcode: halea
      type: skill
      system: {masteryLevel: 11, skillBase: {value: 11}, ritual: {piety: 23}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 45, skillBase: {value: 9}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 44, skillBase: {value: 11}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: hidework, type: skill, system: {masteryLevel: 18, skillBase: {value: 9}}}
    - {shortcode: law, type: skill, system: {masteryLevel: 56, skillBase: {value: 14}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 70, skillBase: {value: 14}}}
    - {shortcode: perfumery, type: skill, system: {masteryLevel: 22, skillBase: {value: 11}}}
    - {shortcode: textilecraft, type: skill, system: {masteryLevel: 20, skillBase: {value: 10}}}
    - name: Cloth Shirt
      type: armorgear
      system:
        material: Cloth
        locations: [Forearm, Elbow, Upper Arm, Shoulder, Thorax, Abdomen]
        protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    - {name: Writing kit, type: miscgear, system: {quantity: 1}}
    - name: Purse with a layer of pebbles to make it look heavier
      type: miscgear
      system: {quantity: 1}
    - {name: Signet ring, type: miscgear, system: {quantity: 1}}
  system:
    species: human
    sunsign: feniri
    move: {base: 8}
    abilities:
      strength: {base: 9}
      stamina: {base: 11}
      dexterity: {base: 13}
      agility: {base: 10}
      intelligence: {base: 13}
      aura: {base: 10}
      will: {base: 16}
      eyesight: {base: 3}
      hearing: {base: 13}
      smell: {base: 10}
      voice: {base: 12}
      comeliness: {base: 9}
      morality: {base: 10}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 12}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 84}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-srvl, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 32}}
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
      system: {shortcode: langharnic, masteryLevelBase: 83}
    - model: commons-sohl-skill-lang
      name: "Language: Orbaalese"
      system: {shortcode: langorbaalese, masteryLevelBase: 39}
    - model: commons-sohl-skill-lang
      name: "Language: Taelda"
      system: {shortcode: langtaelda, masteryLevelBase: 52}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 80}
    - model: commons-sohl-skill-script
      name: "Script: Runic"
      system: {shortcode: scriptrunic, masteryLevelBase: 80}
    - {model: commons-sohl-skill-hide, system: {masteryLevelBase: 18}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-pfmy, system: {masteryLevelBase: 22}}
    - {model: commons-sohl-skill-txtl, system: {masteryLevelBase: 20}}
    - {name: Halea, type: affiliation, system: {shortcode: halea, subType: divine}}
    - name: Halea
      type: skill
      system:
        subType: mystical
        shortcode: halea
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

**Name**: Sern of Targen
**Species**: Human
**Sex**: Male
**Apparent Age**: Mid thirties
**Culture**: Feudal
**Nationality (or Tribe)**: Kaldoric
**Social Class**: Guildsman
**Height**: 5 ft 6 in
**Frame**: Light
**Weight**: 130 lbs
**Appearance**: Average
**Hair Colour**: Brown
**Eye Colour**: Brown
**Voice**: Average
**Obvious Medical Traits**: Squint (Strabismus)
**Apparent Occupation**: Mercantyler
**Apparent Wealth**: Well-off
**Weapons**: Dagger
**Armor**: None
**Companions**: Scribe
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 47-04 Mercantyler
**Sunsign**: Feniri
**Languages**: Hârnic 13/83, Orbaalese 13/39, Taelda 13/52
**Scripts**: Lakise 10/80, Runic 10/80
**Religion**: Ritual: Halea 11/11, Piety: 23
**Armor**: Best quality fur-trimmed cloth robe, leggings, shirt, hat, leather shoes; writing kit, purse with a layer of pebbles to make it look heavier, signet ring; dagger

## Biography

Sern always wanted to prove that he was better than everyone else thought,
especially his father. All the others in Uldien thought he was stupid, probably
because he had been born with a lazy eye that always kept wandering and was
blind, too. So Sern squinted, since his other eye did not see particularly good,
either. The other children called him names and his father, who had been a very
respected merchant dealing in furs, was very disappointed that his only son was
such a disgrace. He had always hoped that his wife would bear him another son
that could take over the family business but Peoni did not grant his wish. So he
had to make do and taught Sern the trade.

The young Sern was very studious and learnt his numbers and letters very well
but his cursed eyes made him commit grave errors in appraising the goods. On bad
days, when the light was wan, he could not even distinguish between ermine and
mink, or spot holes and faults in the pelts. Every time he lost money in buying
furs, his father beat him mercilessly, claiming that the boy wanted to ruin him
with his laziness and lack of care.

Sern never told anyone what his real problem was. It was bad enough that he
looked like a freak, he did not want to admit that he really was one. He
laboured on under his father's disapproving gaze, hoping for a little praise but
fearing the next mistake. During last year's spring fur fair his father's weak
heart finally gave out. Sern would not shame his sire's memory by holding back
on the funeral, so he held the most lavish wake and funeral feast in living
memory. The costs nearly ruined him, so he had to find a short-term investment
that would see him through to the autumn fur fair. A travelling mercantyler from
Tharda offered him a huge load of rock salt at a very reasonable price. With his
bad eyesight, Sern did not see that the ware was polluted with several other
minerals. When he tried to push it in the Tashalan market, the salt proved to be
unmarketable. Even worse, no one had ever heard of the self-proclaimed Thardian
merchant. Sern could only apologize to the colleagues he had tried to sell the
faulty wares to and take them back to Uldien with him. Now he not only is deep
in debt, but also has to pay rent for the space occupied by the contaminated
salt in the bonding house.

Sern is desperate. He has already let go all his personnel apart from one scribe
to keep shop while he is away and unobtrusively sold off the better furniture
and tableware of precious metal. It is only a matter of time that one of his
usurer's notes returns and the creditor finds him unable to pay. He must find
another business opportunity fast – he can already hear his late father's
mocking laughter and feel the cold grasp of the manacles...

## Adventure Hooks

Cash crisis: After a particularly hard mission, he PCs have been payed a large
sum in usurer's notes signed by Sern of Targen. When they try to cash the notes
in, they are refused. The shopkeeper or usurer tells them in no uncertain terms
that he would sooner eat his own arm than accept the worthless parchment. If
they want to see their reward in hard silver they have to travel to Uldien and
talk to master Sern in person.

A once-in-a-lifetime-opportunity: While visiting one of the major fairs in
Kaldor, PCs laden down with money and treasure are accosted by a richly dressed
merchant who introduces himself as master Sern. He recoomends them on their
heroism/scholarship/nobility/ whatever sounds good and offers them a very
lucrative opportunity to invest in a “secure business venture” which will bring
at least 30% profit over the next five years. If asked for details he will talk
a lot about foreign import and luxury wares, but remain scant on the
particulars. If they really invest their hard-earned spoils they might even make
the offered profit, but they will not see a single farthing until the five years
mentioned have passed to the day...

## Credits

This character is taken from "Friends, Foes, and Followers, Uldien" on
Lythia.com (Author: Bernhard Bihler; Artist: Bernhard Bihler), and is "fanon", a
derivative work of copyrighted material by Columbia Games Inc. and N. Robin
Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 65 is the mean of the HM3 weapon skills Dagger 65.
- Ritual Halea 11 as a mystical skill, beside the Halea affiliation. Piety 23
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 84 as
  Discourse; Hidework 18 as Hideworking.
- HM3 skills with no SoHL counterpart, left off the sheet: Oratory 33, Unarmed 44.
- HM3 gear with no SoHL counterpart, left off the sheet: Cloth Shirt, Writing
  kit, Purse with a layer of pebbles to make it look heavier, Signet ring.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
