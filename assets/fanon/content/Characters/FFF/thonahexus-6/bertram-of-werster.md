---
shortcode: bertramofwerster
name: {full: Bertram of Werster}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [trader]
  gender: male
  species: humanflk
  born: unknown
  height: '5'' 8"'
  weight: 137 lbs
  frame: medium
  appearance: {eye_color: brown, hair_color: brown, complexion: [], extra_features: []}
  harnworld: {realm: "", ritual: [halea]}
  packFolder: fffguilded
  occupation: Fur Merchant
  items:
    - {key: ltvest, model: commons-note-armorgear-ltvest}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - {key: slscloak, model: commons-note-armorgear-slscloak}
    - {key: kni, model: commons-note-weapongear-kni}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 36, skillBase: {value: 11}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 26, skillBase: {value: 9}}}
    - {shortcode: seamanship, type: skill, system: {masteryLevel: 28, skillBase: {value: 11}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 31, skillBase: {value: 13}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 46, skillBase: {value: 13}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 59, skillBase: {value: 13}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 26, skillBase: {value: 14}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 26, skillBase: {value: 14}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 84, skillBase: {value: 14}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 68, skillBase: {value: 15}}}
    - {shortcode: fishing, type: skill, system: {masteryLevel: 21, skillBase: {value: 14}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 10, skillBase: {value: 14}}}
    - {shortcode: law, type: skill, system: {masteryLevel: 11, skillBase: {value: 14}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 40, skillBase: {value: 13}}}
    - {shortcode: piloting, type: skill, system: {masteryLevel: 24, skillBase: {value: 14}}}
    - {shortcode: shipwright, type: skill, system: {masteryLevel: 18, skillBase: {value: 12}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 26, skillBase: {value: 12}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 74, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Ivinian"
      system: {shortcode: languageivinian, masteryLevel: 68, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Jarin"
      system: {shortcode: languagejarin, masteryLevel: 32, skillBase: {value: 14}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 59, skillBase: {value: 14}}
    - shortcode: halea
      type: skill
      system: {masteryLevel: 11, skillBase: {value: 14}, ritual: {piety: 17}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 67, skillBase: {value: 12}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 45, skillBase: {value: 9}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 28, skillBase: {value: 11}}}
    - {shortcode: club, type: skill, system: {masteryLevel: 28, skillBase: {value: 10}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 45, skillBase: {value: 14}}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 38, skillBase: {value: 13}}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 26, skillBase: {value: 11}}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 24, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 32, skillBase: {value: 12}}}
    - {name: Fine clothes, type: miscgear, system: {quantity: 1}}
  system:
    species: human
    sunsign: feniri
    move: {base: 9}
    abilities:
      strength: {base: 8}
      stamina: {base: 13}
      dexterity: {base: 15}
      agility: {base: 9}
      intelligence: {base: 13}
      aura: {base: 12}
      will: {base: 14}
      eyesight: {base: 13}
      hearing: {base: 15}
      smell: {base: 10}
      voice: {base: 15}
      comeliness: {base: 14}
      morality: {base: 12}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 15}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 46}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 84}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 67}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 59}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 68}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 31}}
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
    - {model: commons-sohl-skill-smsh, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-fish, system: {masteryLevelBase: 21}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 10}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 11}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-pilt, system: {masteryLevelBase: 24}}
    - {model: commons-sohl-skill-shpw, system: {masteryLevelBase: 18}}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 74}
    - model: commons-sohl-skill-lang
      name: "Language: Ivinian"
      system: {shortcode: langivinian, masteryLevelBase: 68}
    - model: commons-sohl-skill-lang
      name: "Language: Jarin"
      system: {shortcode: langjarin, masteryLevelBase: 32}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 59}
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

**Species**: Human
**Sex**: Male
**Apparent Age**: Thirties
**Culture**: Feudal
**Nationality (or Tribe)**: Melderyn
**Social Class**: Guildsman
**Height**: 5’ 8”
**Frame**: Average
**Weight**: 137 #
**Appearance**: Handsome
**Hair Colour**: Brown
**Eye Colour**: Brown
**Voice**: Pleasant if high pitched
**Obvious Medical Traits**: None
**Apparent Occupation**: Mercantyler
**Apparent Wealth**: Wealthy
**Weapons**: Knife
**Armor**: Leather Vest, Good Boots
**Companions**: None
**Other obvious features**: None

# Dossier {#dossier}

**Title**: Fur Merchant
**Sunsign**: Feniri
**Languages**: Harnic 74, Ivninian 68, Jarin 32
**Scripts**: Lakise 59
**Religion**: Ritual: Halea 11, Piety: 17
**Armor**: Fine clothes, leather vest, good boots and sealskin cloak. Knife.

## Biography

Bertram is the son of a knight bachelor of Melderyn. His cousin holds an manor
near Harden in Melderyn. Bertram never had much interest in the life of a knight
and managed to convince the clan to apprentice him to a mercantyler in Cherafir.
Bertram was in Cherafir when the Ivinians raided Thay, but his father was killed
defending the city. Bertram’s mother had died three years earlier, making
Bertram’s aunts his senior female relatives. Bertram’s aunts seem to be only
concerned with marriage and children, and their efforts in that direction have
only gotten more insistent over the years.

Bertram, being a well connected and well spoken young man, has done quite well
as a mercantyler. Five years ago, Bertram had amassed sufficient funds to
purchas a ship, the Sea Bee, a 48 foot nivik. Upon the advice of his pilot,
Jeve, Bertram decided to trade for furs in Orbaal. This has become a quite
profitable venture since Bertram has managed to make a deal with the King of
Melderyn’s clothier for the finest furs of the lot at a handsome price. It also
has the pleasant side effect of getting Bertram away from his aunts who are
always wanting him to meet some awful woman or other. Returning to Thay has
almost become a thing of dread.

## Adventure Hooks

St. Melik’s Broadsword: Last year, inclement weather forced the Sea Bee to take
shelter at the settlement of Genheim in Orbaal. The lord of Genheim, Davin, was
a quite gracious host and Bertram was able to enjoy a fine meal while the storm
raged outside. The hall was well decorated with shields and other trophies of
battle. Bertram met the man’s family, including three wives, a mother-in-law,
and his mother. When the Sea Bee made sail, Jeve informed Bertram that a shield
bearing the crest of the Chawla clan was in the hall. Seeing opportunity,
Bertram informed the church of Larani upon his return to Thay. The church of
Larani has decided to pay Bertram handsomely to transport a party to Genheim to
obtain the shield and any other of Saint Melik’s effects that they might find
there.

Travel to Orbaal: The PCs need passage either to or from Orbaal. Bertram takes
them on for a fair price.

Precious Cargo: Bertram has taken on a valuable cargo or important person and
needs extra guards.

Wedding Bells: Bertram has been set up for a wedding by his aunts. The PCs need
to make sure he attends.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- HM3 skill bases are computed from the abilities and the sunsign, because the
  sheet prints mastery levels only.
- Melee 32 is the mean of the HM3 weapon skills Club 28, Dagger 45, Shield 38,
  Spear 26, Sword 24.
- Ritual Halea 11 as a mystical skill, beside the Halea affiliation. Piety 17
  has no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 84 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Oratory 26,
  Weatherlore 26, Unarmed 28.
- HM3 gear with no SoHL counterpart, left off the sheet: Fine clothes.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
