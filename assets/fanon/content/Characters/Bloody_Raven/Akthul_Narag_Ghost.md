---
shortcode: akthulnaragghost
name: {full: "Akthul Narag (Ghost)"}
type: being
subType: npc
tags: [draft]
data:
  id: vD8mcwPLMmHFKFwk
  templatePriority: null
  archetypes: [commoner]
  gender: male
  occupation: "Khuzdul Ghost"
  packFolder: bloodyraven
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
    - name: Left Forearm
      type: armorlocation
      system:
        isFumble: true
        isAmputate: true
        impactType: forearm
        effectiveImpact.ei5: M1
        effectiveImpact.ei9: S2
        effectiveImpact.ei13: S3
        effectiveImpact.ei17: G4
        probWeight.high: 40
        probWeight.mid: 20
        probWeight.low: 30
    - name: Right Forearm
      type: armorlocation
      system:
        isFumble: true
        isAmputate: true
        impactType: forearm
        effectiveImpact.ei5: M1
        effectiveImpact.ei9: S2
        effectiveImpact.ei13: S3
        effectiveImpact.ei17: G4
        probWeight.high: 40
        probWeight.mid: 20
        probWeight.low: 30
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
    - {shortcode: climbing, type: skill}
    - {shortcode: stealth, type: skill}
    - {shortcode: jumping, type: skill}
    - {shortcode: throwing, type: skill}
    - {shortcode: intrigue, type: skill}
    - {shortcode: awareness, type: skill}
    - {shortcode: oratory, type: skill}
    - {shortcode: rhetoric, type: skill}
    - {shortcode: singing, type: skill}
    - {shortcode: initiative, type: skill}
    - {shortcode: unarmed, type: skill}
    - {shortcode: dodge, type: skill}
    - {shortcode: telepathy, type: psionic, name: Telepathy (F3), system: {masteryLevel: 62}}
    - {shortcode: sensitivity, type: psionic, name: Sensitivity (F1), system: {masteryLevel: 59}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 54, skillBase: {value: 12}}}
    - name: Kleptomania
      type: trait
      data: {icon: sohl-none-icon-sack}
      system: {notes: Moderate, type: Psyche}
    - {name: Manifestation, type: skill, system: {type: Communication, masteryLevel: 39}}
  system:
    species: khuzdul ghost
    sunsign: ulandus
    move: {base: 70}
    abilities:
      strength: {base: 0}
      stamina: {base: 0}
      dexterity: {base: 0}
      agility: {base: 0}
      intelligence: {base: 14}
      aura: {base: 9}
      will: {base: 13}
      eyesight: {base: 0}
      hearing: {base: 0}
      smell: {base: 0}
      voice: {base: 0}
      comeliness: {base: 0}
      morality: {base: 0}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 0}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 0}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 0}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 0}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 0}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 0}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 0}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 0}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 0}}
    - model: commons-sohl-skill-spirit
      name: "Telepathy (F3)"
      system: {shortcode: psitelepathyf3, masteryLevelBase: 62}
    - model: commons-sohl-skill-spirit
      name: "Sensitivity (F1)"
      system: {shortcode: psisensitivityf1, masteryLevelBase: 59}
    - model: commons-sohl-skill-spirit
      name: "Mental Conflict"
      system: {shortcode: psimentalconflict, masteryLevelBase: 54}
    - model: commons-sohl-skill-spirit
      name: "Manifestation"
      system: {shortcode: psimanifestation, masteryLevelBase: 39}
---

# Appearance {#appearance}

No appearance is recorded in the source beyond what the dossier says.

# Dossier {#dossier}

During the rush to close up the outpost, one of the Khuzdul slipped and fell
from the escape ladder. He struck his head, dying instantly. His companions
checked on him and when they determined he was dead, they laid his body to rest
in the hall. Unfortunately, in the rush, his soul was not properly commended to
Siem. As a result, the poor fellow’s soul has been condemned to walk the outpost
forever looking for the way out. The ghost of Akthul Narag will most commonly be
encountered on the upper level, especially in and around the site of his death
at the base of the escape ladder. His next most preferred location is in the
main hall where his body was laid to rest. Nothing remains of his body.

Akthul is one of the Innocent Dead and can be laid to rest by convincing him he
is dead.

## Conversion notes

This SoHL actor is a first-pass conversion of the HM3 actor of the same name.

- Attributes copy the HM3 scores (Endurance from Stamina, Reasoning from
  Intelligence, Scent from Smell); Perception is derived from Eyesight, Hearing
  and Smell, and Creativity, Empathy and Eloquence are set at the population
  mean, since no shared skill fixes them.
- Telepathy (F3) (HM3 psionic, ML 62) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Sensitivity (F1) (HM3 psionic, ML 59) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Mental Conflict (HM3 psionic, ML 54) is carried as a copy of the Spirit skill
  at that mastery; SoHL has no psionic talents.
- Manifestation (HM3 psionic, ML 39) is carried as a copy of the Spirit skill at
  that mastery; SoHL has no psionic talents.
- A ghost has no body, so no body structure is authored and the HM3 zero scores
  for the physical attributes stand.
- The HM3 trait Kleptomania has no SoHL counterpart: SoHL has no matching
  trauma or trait item, so the trait is not recorded in the character's data.
