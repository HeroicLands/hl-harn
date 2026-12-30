---
shortcode: kennaoflennis
name: {full: Kenna of Lennis}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [trader]
  gender: female
  species: humanflk
  height: '5'' 3"'
  weight: 133 lbs
  frame: medium
  appearance: {eye_color: hazel, hair_color: dark_brown, complexion: [], extra_features: []}
  harnworld: {realm: "", ritual: [peoni]}
  packFolder: fffguilded
  occupation: Innkeeper
  items:
    - {key: ltvest, model: commons-note-armorgear-ltvest}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: dancing, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 52, skillBase: {value: 13}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 64, skillBase: {value: 16}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: lovecraft, type: skill, system: {masteryLevel: 64, skillBase: {value: 16}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 42, skillBase: {value: 14}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 75, skillBase: {value: 15}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 74, skillBase: {value: 14}}
    - shortcode: language
      type: skill
      name: "Language: Jarinese"
      system: {shortcode: languagejarinese, masteryLevel: 28, skillBase: {value: 14}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 85, skillBase: {value: 15}}
    - shortcode: peoni
      type: skill
      system: {masteryLevel: 15, skillBase: {value: 15}, ritual: {piety: 8}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 80, skillBase: {value: 16}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 78, skillBase: {value: 13}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 72, skillBase: {value: 18}}}
    - {shortcode: brewing, type: skill, system: {masteryLevel: 84, skillBase: {value: 21}}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 72, skillBase: {value: 18}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 39, skillBase: {value: 13}}}
    - shortcode: animalcraft
      type: skill
      name: "Horsecraft, Driving (Animalcraft)"
      system: {masteryLevel: 30, skillBase: {value: 15}}
    - {shortcode: textilecraft, type: skill, system: {masteryLevel: 48, skillBase: {value: 16}}}
    - name: Cloth Shirt
      type: armorgear
      system:
        material: Cloth
        locations: [Forearm, Elbow, Upper Arm, Shoulder, Thorax, Abdomen]
        protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    - name: Cloth Skirt
      type: armorgear
      system:
        material: Cloth
        locations: [Hip, Groin, Thigh, Knee, Calf]
        protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    - {name: Bright ribbons tied into hair, type: miscgear, system: {quantity: 1}}
  system:
    species: human
    sunsign: skorus
    move: {base: 12}
    abilities:
      strength: {base: 13}
      stamina: {base: 15}
      dexterity: {base: 18}
      agility: {base: 14}
      intelligence: {base: 13}
      aura: {base: 12}
      will: {base: 16}
      eyesight: {base: 13}
      hearing: {base: 11}
      smell: {base: 16}
      voice: {base: 14}
      comeliness: {base: 16}
      morality: {base: 10}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 14}}
    - {model: commons-sohl-skill-archery, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 72}}
    - {model: commons-sohl-skill-dnce, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 80}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 72}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 78}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 64}}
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
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 74}
    - model: commons-sohl-skill-lang
      name: "Language: Jarinese"
      system: {shortcode: langjarinese, masteryLevelBase: 28}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 85}
    - {model: commons-sohl-skill-brew, system: {masteryLevelBase: 84}}
    - model: commons-sohl-skill-anmcft
      name: "Horsecraft, Driving (Animalcraft)"
      system: {shortcode: anmcfthorsecraftdrivinganimalcraft, masteryLevelBase: 30}
    - {model: commons-sohl-skill-txtl, system: {masteryLevelBase: 48}}
    - {name: Peoni, type: affiliation, system: {shortcode: peoni, subType: divine}}
    - name: Peoni
      type: skill
      system:
        subType: mystical
        shortcode: peoni
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 15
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

**Name**: Kenna of Lennis
**Species**: Human
**Sex**: Female
**Apparent Age**: Late twenties
**Culture**: Feudal
**Nationality (or Tribe)**: Kaldoric
**Social Class**: Guildsman
**Height**: 5 ft 3 in
**Frame**: Average
**Weight**: 133 lbs
**Appearance**: Handsome
**Hair Colour**: Dark brown
**Eye Colour**: Hazel
**Voice**: Pleasant
**Obvious Medical Traits**: Ambidextrous
**Apparent Occupation**: Innkeeper
**Apparent Wealth**: Wealthy
**Weapons**: Dagger
**Armor**: None
**Companions**: Inn staff
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 40-02 Innkeeper
**Sunsign**: Skorus
**Languages**: Hârnic 14/74, Jarinese 14/28
**Scripts**: Lakise 15/85
**Religion**: Ritual: Peoni 15/15, Piety: 8
**Armor**: Good-quality cloth shirt and skirt, leather vest & shoes; bright ribbons tied into hair; dagger

## Biography

Ten years ago, Kenna was only a lowly serving wench at the Tower Inn in Tashal.
She was poor but honest and happy. Working alongside the prostitutes tolerated
at the inn took some getting used to and fighting off the advan-ces of drunk
patrons who thought her for sale as well was sometimes hard, but her life was
steady. Then, one warm summer evening, she met Lynward of Lennis, journeyman
innkeeper with grand plans to take over his own establish-ment, and completely
fell for his glib tongue. They got married within a tenday and moved to Uldien
before the summer was out.

Marriage turned out to be far less blissful than Kenna had anticipated. At first
Lynward was a steady worker, cleaning up the old “Bear & Staff” along with her
and setting up a brewhouse of quality. Thus began the down-slide. Once the ale
and beer started flowing, Lynward took to extensively sampling the brew. He
turned out to be a drunk, and a mean drunk moreover, beating his wife and
neglecting his duties. At first, Kenna endured everything. She tought that he
would recover eventually, once the inn was truly up and running. She worked
herself half to death running the inn, balancing the finances, and hiding the
marks of the regular beatings from the customers. It would all work out fine in
the end. He would become a loving husband once the children were born. After two
years, she became pregnant. She was finally happy, even Lynward stopped hitting
her – at first. After half a year, he fell into his old habits and kicked her
hard during a drunken stupor. She lost the baby – and finally woke up to the
nightmare her life had become.

She realized that he would never change, that her marriage would only
deteriorate further, until nothing was left of her dreams. She would have none
of that. From her days as a serving wench in Tashal she remembered some of the
names mentioned by the whores only in hushed tones. Names of important men –
dangerous men who took the lives of others and set themselves above the law. A
short trip later to procure rare spices at the summer fair in the capital, she
had arranged the contract on her husband's life – freedom was finally to be
hers.

Once again her aspirations turned sour. The Lia-Kavair held up their part of the
bargain. But they did not stop at the payment originally bargained for. They
demanded more and more. She had to oblige them or suffer the consequences – so
she reopened the old pit for contraband, took on prostitutes for the fur fairs,
and paid the hush money extorted from her, all the while playing the carefree,
happy widow. But Kenna is plotting once again, trying to find a way out of the
current maze she is caught in and Naveh take anyone trying to keep her down...

## Adventure Hooks

Will no one rid me of this meddlesome woman? Halime of Falesh has finally tired
of Kenna and wants the Uldien chapter revitalised. The PCs, either Lia-Kavair
themselves or hired/forced by the guild, are tasked with taking care of Kenna of
Lendis. Upon arriving in Uldien, they soon realize that Kenna is better prepared
for them than anticipated. She seems to have her own sources close to the
Lia-Kavair who forewarned her of the PCs' arrival, and she has either hired some
muscle as protection or confided in Baron Karsin. They are captured on trying to
carry out the hit and offered a chance to save their hides by turning traitor on
the Lia-Kavair.

Things that go bump in the night: While staying at the Bear & Staff, one of the
PCs is awakened by a soft noise in the dead of night. If he investigates
further, he can catch sight of several hooded figures carrying bundles and sacks
into the inn's cellar. At this point almost anything can happen: the PCs might
be caught by the brigands delivering their booty, they might confront Kenna and
fight the Lia-Kavair for her, they might inform on her with the authorities, or
they might simply go back to sleep...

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
- Melee 72 is the mean of the HM3 weapon skills Dagger 72.
- Ritual Peoni 15 as a mystical skill, beside the Peoni affiliation. Piety 8 has
  no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 75 as
  Discourse.
- HM3 skills with no SoHL counterpart, left off the sheet: Lovecraft 64, Oratory
  42, Unarmed 45.
- HM3 gear with no SoHL counterpart, left off the sheet: Cloth Shirt, Cloth
  Skirt, Bright ribbons tied into hair.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
