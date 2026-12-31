---
shortcode: faegonofvapetor
name: {full: Faegon of Vapetor}
type: being
subType: character
tags: []
data:
  templatePriority: 1
  archetypes: [mage]
  gender: male
  species: sindarinflk
  height: '5'' 6"'
  weight: 130 lbs
  frame: light
  appearance:
    eye_color: violet
    hair_color: blonde
    skin_color: fair
    complexion: []
    extra_features: []
  harnworld: {realm: "", ritual: [siem]}
  packFolder: fffmages
  occupation: Sjari Mage
  items:
    - {key: ctunic, model: commons-note-armorgear-ctunic}
    - {key: cleg, model: commons-note-armorgear-cleg}
    - {key: qtnc, model: commons-note-armorgear-qtnc}
    - {key: ltcap, model: commons-note-armorgear-ltcap}
    - {key: ltscoat, model: commons-note-armorgear-ltscoat}
    - {key: beltwaist, model: commons-note-miscgear-beltwaist}
    - {key: rhgntl, model: commons-note-armorgear-rhgntl}
    - {key: ltcboot, model: commons-note-armorgear-ltcboot}
    - {key: hartbow, model: weapongear-hartbow, hm3: {system: {assocSkill: "Hartbow (Bow)"}}}
    - key: lkni
      model: commons-note-weapongear-lkni
      hm3: {system: {assocSkill: "Longknife (Sword)"}}
    - {key: keltan, model: weapongear-keltan, hm3: {system: {assocSkill: "Keltan (Dagger)"}}}
    - {key: beltpouchl3, model: commons-note-containergear-beltpouchl3}
    - {key: tndrbx, model: commons-note-miscgear-tndrbx}
    - {key: gldcrwn, model: commons-note-miscgear-gldcrwn, data: {quantity: 6}}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 480}}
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
    - {shortcode: acrobatics, type: skill, system: {masteryLevel: 90, skillBase: {value: 18}}}
    - {shortcode: climbing, type: skill, system: {masteryLevel: 75, skillBase: {value: 17}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 65, skillBase: {value: 13}}}
    - {shortcode: dancing, type: skill, system: {masteryLevel: 61, skillBase: {value: 20}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 71, skillBase: {value: 18}}}
    - {shortcode: legerdemain, type: skill, system: {masteryLevel: 48, skillBase: {value: 17}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 97, skillBase: {value: 17}}}
    - {shortcode: swimming, type: skill, system: {masteryLevel: 79, skillBase: {value: 20}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 74, skillBase: {value: 15}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 57, skillBase: {value: 14}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 86, skillBase: {value: 16}}}
    - {shortcode: lovecraft, type: skill, system: {masteryLevel: 88, skillBase: {value: 17}}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 91, skillBase: {value: 15}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 64, skillBase: {value: 16}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 69, skillBase: {value: 15}}}
    - shortcode: rhetoric
      type: skill
      name: Command (Rhetoric)
      system: {shortcode: commandrhetoric, masteryLevel: 98, skillBase: {value: 15}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 72, skillBase: {value: 15}}}
    - shortcode: language
      type: skill
      name: "Language: Sindarin"
      system: {masteryLevel: 95, skillBase: {value: 15}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {shortcode: languageharnic, masteryLevel: 85, skillBase: {value: 15}}
    - shortcode: language
      type: skill
      name: "Language: Jarinese"
      system: {shortcode: languagejarinese, masteryLevel: 85, skillBase: {value: 15}}
    - shortcode: script
      type: skill
      name: "Script: Lakise"
      system: {masteryLevel: 86, skillBase: {value: 16}}
    - shortcode: script
      type: skill
      name: "Script: Runic"
      system: {shortcode: scriptrunic, masteryLevel: 86, skillBase: {value: 16}}
    - shortcode: script
      type: skill
      name: "Script: Selenian"
      system: {shortcode: scriptselenian, masteryLevel: 86, skillBase: {value: 16}}
    - shortcode: siem
      type: skill
      system: {masteryLevel: 36, skillBase: {value: 16}, ritual: {piety: 41}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 99, skillBase: {value: 16}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 97, skillBase: {value: 19}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 100, skillBase: {value: 20}}}
    - {shortcode: bow, type: skill, system: {masteryLevel: 69, skillBase: {value: 15}}}
    - shortcode: bow
      type: skill
      name: Hartbow (Bow)
      system: {shortcode: hartbowbow, masteryLevel: 98, skillBase: {value: 15}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 64, skillBase: {value: 17}}}
    - shortcode: dagger
      type: skill
      name: Keltan (Dagger)
      system: {shortcode: keltandagger, masteryLevel: 88, skillBase: {value: 17}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 69, skillBase: {value: 17}}}
    - shortcode: sword
      type: skill
      name: Longknife (Sword)
      system: {shortcode: longknifesword, masteryLevel: 98, skillBase: {value: 17}}
    - {shortcode: brewing, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 60, skillBase: {value: 15}}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 42, skillBase: {value: 15}}}
    - {shortcode: piloting, type: skill, system: {masteryLevel: 58, skillBase: {value: 19}}}
    - {shortcode: seamanship, type: skill, system: {masteryLevel: 95, skillBase: {value: 20}}}
    - {shortcode: shipwright, type: skill, system: {masteryLevel: 67, skillBase: {value: 19}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 45, skillBase: {value: 16}}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 45, skillBase: {value: 15}}}
    - {name: Sjari, type: skill, system: {type: Magic, masteryLevel: 88, skillBase: {value: 17}}}
    - shortcode: disembodiment
      type: psionic
      name: Disembodiment (F2)
      system: {masteryLevel: 39, skillBase: {value: 17}}
    - shortcode: sensitivity
      type: psionic
      name: Sensitivity (F1)
      system: {masteryLevel: 64, skillBase: {value: 17}}
    - shortcode: telekinesis
      type: psionic
      name: Telekinesis (F3)
      system: {masteryLevel: 47, skillBase: {value: 17}}
    - {name: Transformation, type: psionic, system: {masteryLevel: 45, skillBase: {value: 17}}}
    - shortcode: transmutation
      type: psionic
      name: Transmutation (F4)
      system: {masteryLevel: 32, skillBase: {value: 17}}
    - {shortcode: siemblessing, type: invocation}
    - {shortcode: siemcommune, type: invocation}
    - {shortcode: siempassageofthesoul, type: invocation}
    - {name: Aeric’s Whisper (I), type: spell, system: {convocation: Sjari, level: 1}}
    - {name: Balm of Gresam (I), type: spell, system: {convocation: Sjari, level: 1}}
    - {name: Dispel (I), type: spell, system: {convocation: Sjari, level: 1}}
    - {shortcode: eyeofkemdal, type: spell, system: {convocation: Sjari}}
    - {shortcode: tongueofpvara, type: spell, system: {convocation: Sjari}}
    - {name: Aiden’s Hastening (II), type: spell, system: {convocation: Sjari, level: 2}}
    - {shortcode: feel, type: spell, system: {convocation: Sjari}}
    - {name: Well of Anisiron (III), type: spell, system: {convocation: Sjari, level: 3}}
    - {shortcode: quiversmsh, type: miscgear}
    - {shortcode: ArwHbw, type: missilegear, system: {assocSkill: "Hartbow (Bow)", quantity: 24}}
  system:
    species: sindarin
    sunsign: lado
    move: {base: 20}
    abilities:
      strength: {base: 13}
      stamina: {base: 13}
      dexterity: {base: 19}
      agility: {base: 20}
      intelligence: {base: 15}
      aura: {base: 18}
      will: {base: 14}
      eyesight: {base: 14}
      hearing: {base: 16}
      smell: {base: 13}
      voice: {base: 15}
      comeliness: {base: 17}
      morality: {base: 14}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 15}}
    - {model: commons-sohl-skill-archery, system: {masteryLevelBase: 84}}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 57}}
    - {model: commons-sohl-skill-chrm, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-cmd, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-cook, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-dnce, system: {masteryLevelBase: 61}}
    - {model: commons-sohl-skill-dscr, system: {masteryLevelBase: 69}}
    - {model: commons-sohl-skill-draw, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-guil, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 99}}
    - {model: commons-sohl-skill-shok, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 86}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 71}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 80}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 100}}
    - {model: commons-sohl-skill-pysn, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-ridg, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 72}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 97}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-spirit, system: {initSkillMult: 3}}
    - {model: commons-sohl-skill-swim, system: {masteryLevelBase: 79}}
    - {model: commons-sohl-skill-thtcs, system: {initSkillMult: 1}}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 74}}
    - {model: commons-sohl-skill-bflkbite, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkgrab, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkheadbutt, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkkick, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-limbblock, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-press, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-bflkpunch, system: {initSkillMult: 2}}
    - {model: commons-sohl-skill-trip, system: {initSkillMult: 2}}
    - {model: commons-sohl-mysticalability-sprt}
    - model: commons-sohl-skill-spirit
      name: Mental Conflict
      system: {shortcode: psimentalconflict, masteryLevelBase: 91}
    - model: commons-sohl-skill-spirit
      name: Disembodiment
      system: {shortcode: psidisembodiment, masteryLevelBase: 39}
    - model: commons-sohl-skill-spirit
      name: Sensitivity
      system: {shortcode: psisensitivity, masteryLevelBase: 64}
    - model: commons-sohl-skill-spirit
      name: Telekinesis
      system: {shortcode: psitelekinesis, masteryLevelBase: 47}
    - model: commons-sohl-skill-spirit
      name: Transformation
      system: {shortcode: psitransformation, masteryLevelBase: 45}
    - model: commons-sohl-skill-spirit
      name: Transmutation
      system: {shortcode: psitransmutation, masteryLevelBase: 32}
    - {model: commons-sohl-skill-acro, system: {masteryLevelBase: 90}}
    - {model: commons-sohl-skill-lgdm, system: {masteryLevelBase: 48}}
    - model: commons-sohl-skill-dscr
      name: Command (Rhetoric)
      system: {shortcode: dscrcommandrhetoric, masteryLevelBase: 98}
    - model: commons-sohl-skill-lang
      name: "Language: Sindarin"
      system: {shortcode: langsindarin, masteryLevelBase: 95}
    - model: commons-sohl-skill-lang
      name: "Language: Harnic"
      system: {shortcode: langharnic, masteryLevelBase: 85}
    - model: commons-sohl-skill-lang
      name: "Language: Jarinese"
      system: {shortcode: langjarinese, masteryLevelBase: 85}
    - model: commons-sohl-skill-script
      name: "Script: Lakise"
      system: {shortcode: scriptlakise, masteryLevelBase: 86}
    - model: commons-sohl-skill-script
      name: "Script: Runic"
      system: {shortcode: scriptrunic, masteryLevelBase: 86}
    - model: commons-sohl-skill-script
      name: "Script: Selenian"
      system: {shortcode: scriptselenian, masteryLevelBase: 86}
    - {model: commons-sohl-skill-brew, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-pilt, system: {masteryLevelBase: 58}}
    - {model: commons-sohl-skill-smsh, system: {masteryLevelBase: 95}}
    - {model: commons-sohl-skill-shpw, system: {masteryLevelBase: 67}}
    - {model: commons-sohl-containergear-quiversmsh}
    - {name: Siem, type: affiliation, system: {shortcode: siem, subType: divine}}
    - name: Siem
      type: skill
      system:
        subType: mystical
        shortcode: siem
        skillBaseFormula: "sb(attr.wil, attr.rea)"
        masteryLevelBase: 36
    - name: Blessing (II)
      type: mysticalability
      system:
        shortcode: blessingii
        subType: divineincantation
        assocSkillCode: siem
        assocAffiliationCode: siem
        levelBase: 2
    - name: Commune (II)
      type: mysticalability
      system:
        shortcode: communeii
        subType: divineincantation
        assocSkillCode: siem
        assocAffiliationCode: siem
        levelBase: 2
    - name: Passage of the Soul (II)
      type: mysticalability
      system:
        shortcode: passageofthesoulii
        subType: divineincantation
        assocSkillCode: siem
        assocAffiliationCode: siem
        levelBase: 2
    - name: Aeric’s Whisper (I)
      type: mysticalability
      system:
        shortcode: aericswhisperi
        subType: arcaneincantation
        assocSkillCode: sjari
        assocAffiliationCode: sjari
        levelBase: 1
    - name: Balm of Gresam (I)
      type: mysticalability
      system:
        shortcode: balmofgresami
        subType: arcaneincantation
        assocSkillCode: sjari
        assocAffiliationCode: sjari
        levelBase: 1
    - name: Dispel (I)
      type: mysticalability
      system:
        shortcode: dispeli
        subType: arcaneincantation
        assocSkillCode: sjari
        assocAffiliationCode: sjari
        levelBase: 1
    - name: Eye of Kemdal (I)
      type: mysticalability
      system:
        shortcode: eyeofkemdali
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 1
    - name: Tongue of Pvara (I)
      type: mysticalability
      system:
        shortcode: tongueofpvarai
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 1
    - name: Aiden’s Hastening (II)
      type: mysticalability
      system:
        shortcode: aidenshasteningii
        subType: arcaneincantation
        assocSkillCode: sjari
        assocAffiliationCode: sjari
        levelBase: 2
    - name: Feel (III)
      type: mysticalability
      system:
        shortcode: feeliii
        subType: arcaneincantation
        assocSkillCode: neutral
        assocAffiliationCode: neutral
        levelBase: 3
    - name: Well of Anisiron (III)
      type: mysticalability
      system:
        shortcode: wellofanisironiii
        subType: arcaneincantation
        assocSkillCode: sjari
        assocAffiliationCode: sjari
        levelBase: 3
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

**Species**: Sindarin
**Sex**: Male
**Apparent Age**: Adult
**Culture**: Feudal
**Social Class**: Freeman (guilded)
**Height**: 5 ft 6 in
**Frame**: Light
**Weight**: 130 lb
**Appearance**: Handsome
**Hair Colour**: Blond
**Eye Colour**: Violet
**Voice**: Pleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Sea Captain
**Apparent Wealth**: Wealthy
**Weapons**: Longknife, keltan
**Armor**: Quilt tunic, leather surcoat
**Companions**: First mate and pilot
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 708-1 Non-Pvaric Sjari
**Birthday**: 25 Morgat ??? (Lado)
**Appearance**: Age unknown, height 5’6”, light frame, weight 130 lb, handsome appearance, fair complexion, blond hair, violet eyes
**Medical/Psyche**: Alcoholic
**Size**: 5
**Languages**: Sindarin 15/95, Hârnic 15/85, Jarinese 15/85
**Scripts**: Lakise 16/86, Runic 16/86, Selenian 16/86
**Religion**: Ritual: Siem 16/36; Piety: 41
**Invocations**: Blessing II, Commune II, Passage of the Soul II
**Convocations**: Sjari 17/88 (★★★★)
**Spells**: Aeric’s Whisper I, Balm of Gresam I, Dispel I, Eye of Kemdal I, Tongue of Pvara I, Aiden’s Hastening II, Feel III, Well of Anisiron III
**Psionics**: Disembodiment 17/39, Sensitivity 17/64, Telekinesis 17/47, Transformation 17/45, Transmutation 17/32
**Armor**: Cloth tunic and leggings, long quilt tunic, Elven made leather hat, surcoat, belt, gauntlets and calf boots (all dyed purple); hartbow, quiver with 24 arrows, longknife and keltan.
**Other Equipment**: Belt pouch, tinder box
**Valuables**: £6 (gold crowns) and 480d in silver coin
**Notes**:

## Biography

Born to sail the seas, Faegon commands the Celig Tur, a swift, sturdy karune,
suitable for mercantile, military, or diplomatic missions. Wealthy and
independent, the captain is very selective about the work he accepts, typically
employed by nobles from Evael, Melderyn or Emelrene.

Sailors come and go on the Celig Tur. Faegon has an excellent reputation as a
talented and fair captain who pays well. This makes it easy for him to recruit
sailors in any of the ports he frequents. The core members of his crew are
Caphriel, his first mate [FFF 328-3] and Gyle, his pilot [FFF 325-3]. They
quickly whip any new recruits into shape resulting in a well-disciplined crew.

By human standards, Faegon is ancient. Born in the Shava Forest, his memories
are clouded and largely lost to the passage of time, remembered now only through
stories and songs. His current life as a sea captain has lasted more than a
century

Faegon has grown weary of this world and become increasingly morose. He drinks
far more than he should. Although he can hold his ale, he is an alcoholic. When
he is deep in his cups, he can be sentimental, often breaking out in song.

Incredibly quick and graceful, Faegon is an exceptional archer and swordsman. He
is friendly but can be quite stubborn. He does not conceal that he is Sindarin
and has an otherworldly, mystic sense about him. Many find him uncomfortable to
be around; this is an unconscious reflection of his psionic and magical
abilities. A skilled practitioner of Sjari (Sindarin) magic, he never uses it
openly.

## Adventure Hooks

Old Friend. An older PC met Faegon decades ago. They meet again. Faegon looks
exactly the same. He seems saddened that the PC has aged so much. Faegon will
gladly assist the PCs with transportation or other reasonable request.

Never Forgive. One of the PCs killed an old friend of Faegon (circumstances up
to the GM). The Sindarin has taken it personally. While the Celig Tur is in
drydock for extended maintenance, he takes the opportunity to hunt down the PC.
He proves a relentless foe.

Visit The Sindarin. Word reaches the PCs that there is a ship in harbour that is
planning to make the rare voyage to Ulfshafen. This may be a once in a lifetime
opportunity. The captain is odd and otherworldly. He questions the PCs
extensively on their reasons for going there, and what they hope to find. He
agrees to take them, but warns, they will not likely get beyond the Jarin
Quarter.

## Credits

This character is taken from "Friends, Foes, and Followers, Part 19" on
Lythia.com (Writers: Patrick McDonald, Kerry Mould; Artist: Richard Luschek;
Reviewer: Rob Barnes; Layout: Kerry Mould; Art Sponsor: Patrick McDonald), and
is "fanon", a derivative work of copyrighted material by Columbia Games Inc. and
N. Robin Crossby.

## Conversion notes

This SoHL actor is derived from the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are solved from the HM3 skill
  bases of the skills SoHL shares.
- Melee 80 is the mean of the HM3 weapon skills Dagger 64, Keltan (Dagger) 88,
  Sword 69, Longknife (Sword) 98.
- Archery 84 is the mean of the HM3 bow skills Bow 69, Hartbow (Bow) 98.
- Mental Conflict (HM3 psionic, ML 91) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Disembodiment (HM3 psionic, ML 39) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Sensitivity (HM3 psionic, ML 64) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Telekinesis (HM3 psionic, ML 47) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Transformation (HM3 psionic, ML 45) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Transmutation (HM3 psionic, ML 32) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- Ritual Siem 36 as a mystical skill, beside the Siem affiliation. Piety 41 has
  no SoHL counterpart.
- HM3 skills carried under the SoHL skill nearest to them: Rhetoric 69 as
  Discourse; Command (Rhetoric) 98 as Discourse; Bow 69 as Archery; Hartbow
  (Bow) 98 as Archery.
- HM3 skills with no SoHL counterpart, left off the sheet: Condition 65,
  Lovecraft 88, Oratory 64, Unarmed 97, Weatherlore 45, Sjari 88.
- Invocations are carried as divine incantations at the circle HM3 states,
  tested against the ritual skill named for the deity.
- Spells are carried as arcane incantations at the level HM3 states, tested
  against the convocation skill.
- HM3 gear with no SoHL counterpart, left off the sheet: Leather Gauntlets,
  Hartbow, Arrow (Heartbow), Keltan.
- The body and movement are SoHL's Basic Folk; skills the HM3 actor does not
  state open at Basic Folk's initial mastery.
