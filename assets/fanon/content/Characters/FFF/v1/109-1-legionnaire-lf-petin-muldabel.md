---
shortcode: petinmuldabel
name: {full: Petin Muldabel}
type: being
subType: character
tags: []
data:
  icon: image-fff1091tok
  templatePriority: 1
  archetypes: [warrior]
  gender: male
  species: humanflk
  age: 38
  born: 681.200
  height: 6' 3"
  weight: 278 lbs
  frame: massive
  appearance:
    eye_color: hazel
    hair_color: brown
    skin_color: medium
    complexion: [clear]
    extra_features: []
  harnworld: {realm: "", ritual: [halea]}
  packFolder: fffmilitary
  occupation: Legionnaire (LF)
  items:
    - {key: pursebuckram, model: commons-note-containergear-pursebuckram}
    - {key: ltunic, model: commons-note-armorgear-ltunic}
    - {key: lleg, model: commons-note-armorgear-lleg}
    - {key: ltshoe, model: commons-note-armorgear-ltshoe}
    - {key: plhhelm, model: commons-note-armorgear-plhhelm}
    - {key: gcoat, model: commons-note-armorgear-gcoat}
    - {key: ltvest, model: commons-note-armorgear-ltvest}
    - {key: shrtswd, model: commons-note-weapongear-shrtswd}
    - {key: dgr, model: commons-note-weapongear-dgr}
    - {key: spr, model: commons-note-weapongear-spr, data: {quantity: 0}}
    - {key: rndsh, model: commons-note-weapongear-rndsh}
    - {key: pence, model: commons-note-miscgear-pence, data: {quantity: 90}}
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 65, skillBase: {value: 14}}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 63, skillBase: {value: 12}}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 69, skillBase: {value: 15}}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 35, skillBase: {value: 13}}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 69, skillBase: {value: 17}}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 64, skillBase: {value: 15}}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 38, skillBase: {value: 10}}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 27, skillBase: {value: 10}}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 30, skillBase: {value: 9}}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 31, skillBase: {value: 10}}}
    - shortcode: language
      type: skill
      name: "Language: Harnic"
      system: {masteryLevel: 69, skillBase: {value: 9}}
    - {shortcode: halea, type: skill, system: {masteryLevel: 11, skillBase: {value: 11}}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 91, skillBase: {value: 9}}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 58, skillBase: {value: 14}}}
    - {shortcode: dodge, type: skill, system: {masteryLevel: 55, skillBase: {value: 11}}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 59, skillBase: {value: 14}}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 64, skillBase: {value: 15}}}
    - shortcode: shield
      type: skill
      name: Round (Shield)
      system: {shortcode: roundshield, masteryLevel: 88, skillBase: {value: 15}}
    - shortcode: shield
      type: skill
      name: Tower (Shield)
      system: {shortcode: towershield, masteryLevel: 88, skillBase: {value: 15}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 90, skillBase: {value: 17}}}
    - {shortcode: sword, type: skill, system: {masteryLevel: 59, skillBase: {value: 15}}}
    - shortcode: sword
      type: skill
      name: Shortsword (Sword)
      system: {shortcode: shortswordsword, masteryLevel: 78, skillBase: {value: 15}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 52, skillBase: {value: 11}}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 45, skillBase: {value: 11}}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 33, skillBase: {value: 12}}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 34, skillBase: {value: 13}}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 62, skillBase: {value: 14}}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 36, skillBase: {value: 13}}}
    - {shortcode: SprThr, type: missilegear, name: Spear (thrown)}
  system:
    species: human
    sunsign: hirin
    move: {base: 11}
    abilities:
      strength: {base: 18}
      stamina: {base: 11}
      dexterity: {base: 14}
      agility: {base: 11}
      intelligence: {base: 10}
      aura: {base: 13}
      will: {base: 8}
      eyesight: {base: 14}
      hearing: {base: 14}
      smell: {base: 10}
      voice: {base: 8}
      comeliness: {base: 12}
      morality: {base: 13}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 8}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 64}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-dnce}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw}
    - {model: commons-sohl-skill-folklr}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 91}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 38}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 69}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-dge, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 34}}
    - {model: commons-sohl-skill-ridg}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 31}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 35}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 62}}
    - {model: commons-sohl-skill-spirit}
    - {model: commons-sohl-skill-swim}
    - {model: commons-sohl-skill-thtcs}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 69}}
    - {model: commons-sohl-skill-bflkbite}
    - {model: commons-sohl-skill-bflkgrab}
    - {model: commons-sohl-skill-bflkheadbutt}
    - {model: commons-sohl-skill-bflkkick}
    - {model: commons-sohl-skill-limbblock}
    - {model: commons-sohl-skill-press}
    - {model: commons-sohl-skill-bflkpunch}
    - {model: commons-sohl-skill-trip}
    - {model: commons-sohl-mysticalability-sprt}
    - {model: commons-sohl-skill-lang, name: "Language: Harnic", system: {masteryLevelBase: 69}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {model: commons-sohl-armorgear-gtnc}
    - {name: Halea, type: affiliation, system: {shortcode: halea, subType: divine}}
    - name: Halea
      type: skill
      system:
        subType: mystical
        shortcode: halea
        skillBaseFormula: sb(attr.wil, attr.rea)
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

![[fff1091|Petin Muldabel]]{float=top-left}

**Apparent Age**: Middle aged
**Culture**: Imperial
**Social Class**: Freeman (unguilded)
**Height**: 6 ft 3 in
**Frame**: Massive
**Weight**: 278 lb
**Appearance**: Average
**Hair Colour**: Brown
**Eye Colour**: Hazel
**Voice**: Unpleasant
**Obvious Medical Traits**: None
**Apparent Occupation**: Man-at-arms
**Apparent Wealth**: Moderate
**Weapons**: Spear & dagger
**Armor**: Round shield
**Companions**: Andel, his scribe, two servants and a man-at-arms
**Other obvious features**: None

# Dossier {#dossier}

**Title**: FFF 109-1 Legionnaire LF
**Birthday**: 20 Azura 681
**Appearance**: Age 38, height 6' 3", massive frame, weight 278 lb, average appearance, medium complexion, brown hair, hazel eyes
**Medical/Psyche**: Overweight
**Size**: 9
**Armor**: Rough cloth tunic and leggings, leather shoes, plate half-helm, spear and dagger. Carried on the mule: Quilt gambeson, leather vest, round shield, and short sword.
**Other Equipment**: Belt pouch
**Valuables**: 90d in silver in a money pouch
**Notes**:

## Biography

Originally from Hibut, in the Thardic Republic, Petin has worked as a mercenary for most of his adult life. After completing his obligatory four years of service, he was 'invited' to leave and not return. Although not an alcoholic, his fondness for ale and good food and overly relaxed attitude to the whole work-and-duty thing made him a slovenly soldier. Only his massive strength and quick reflexes saved him from being killed over the years.

In 715, Andel Gebar, Permanent Secretary to the Chief Clerk of the Exchequer, retained Petin as a personal bodyguard. The pay is low, but the hours are good, there is plenty of food and the threat is limited. Over the ensuing five years, Petin has let himself 'relax' even more an enjoy life. He rarely wears his quilt or leather armor anymore, he finds them excessively hot and tight. His shield and short sword can most often be found tied to the back of one of the mules. Despite this lax attitude, Petin is still a deadly opponent as several brigands and ruffians have discovered. For a large man, he can move quickly over short distances and there is nothing wrong with his combat skills. More than one opponent has found themselves disarmed, knocked off their feet and with his spear point at their throat before they could even react.

Petin is content with his job. He doesn't particularly like or dislike Andel, he is just a paymaster. He and Kernt (his fellow bodyguard) get on well and could seek out more lucrative jobs, but they both know it doesn't get much cushier than this. He is much more protective of Dramin and, especially, Riatha (the cook). They take good care of him and he takes good care of them.

## Adventure Hooks

You Want To Go Where? Andel has decided he wants to visit a number of remote border manors where brigand/gargun/barbarian activity has been high. Petin insists (as "head" of security) that he needs more men. Reluctantly, Andel agrees, "as long as they don't cost too much." Hearing that the PCs can handle themselves (and are currently down on their luck and thus cheap), he approaches them with an offer of a short-term job.

Rude and Pompous. The PCs are minding their own business on a busy street when a big guard comes through leading a well-dressed man on a horse. He is very liberal with the spear butt and offends one of the higher status PCs. Who is this man on the horse? Do the PCs risk offending him or wait and deal with the guard later?

Always Looking for a Better Deal. The PCs need a new guard. They meet Petin in a tavern. He is tired of dealing with Andel's attitude and is looking for work. He has a strong back, but a big appetite.

## Credits

This character is taken from "Friends, Foes, and Followers, Vol. 1" on Lythia.com (<https://www.lythia.com/game_aides/friends-foes-followers-volume-1/>), by Kerry Mould, with illustrations by Richard Luscheck and Juha Makkonen, and is "fanon", a derivative work of copyrighted material by Columbia Games Inc. and N. Robin Crossby.
