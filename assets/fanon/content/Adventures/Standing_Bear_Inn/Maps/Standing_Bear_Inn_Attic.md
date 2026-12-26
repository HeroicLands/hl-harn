---
shortcode: standingbearinnattic
name: {full: Standing Bear Inn Attic}
type: map
subType: battlemap
tags: [gm]
data:
  place: place-standingbearinnbuilding
  thumbnail: image-standingbearinninn3
  packFolder: standingbearinn
  fixup:
    - path: ".notes[7HSqFZxUUXJmEDdv].texture.src"
      type: address
      value: image-standingbearinn804a2ed7s31
    - path: ".notes[3yq99IiIX55ovNfK].texture.src"
      type: address
      value: image-standingbearinndabe35a8s32
    - path: ".levels[defaultLevel0000].background.src"
      type: address
      value: image-standingbearinninn3
  scene:
    name: Inn Attic
    navigation: false
    navOrder: 0
    navName: ""
    thumb: null
    width: 1123
    height: 1730
    padding: 0.1
    initial: {x: null, y: null, scale: 0.5}
    grid:
      size: 100
      type: 1
      color: "#000000"
      alpha: 0.2
      distance: 5
      units: ft
      style: solidLines
      thickness: 1
    tokenVision: true
    drawings:
      - _id: boOZxIUMqdEWmei3
        author: wxihGFCRUx8SMnah
        x: 575
        y: 888
        rotation: 0
        bezierFactor: 0
        fillType: 0
        fillColor: "#c7cc28"
        fillAlpha: 0.5
        strokeWidth: 8
        strokeColor: "#000000"
        strokeAlpha: 1
        texture: null
        fontFamily: Signika
        fontSize: 48
        textColor: "#ffffff"
        textAlpha: 1
        hidden: true
        locked: false
        flags:
          multilevel-tokens:
            in: true
            out: true
            teleportId: Inn2-3
            snapToGrid: true
            animate: false
            activateViaMapNote: false
            local: false
            source: false
            target: false
            macroEnter: false
            macroLeave: false
            macroMove: false
            level: false
            disabled: false
            tintColor: ""
        text: "▶ Inn2-3 ▶"
        shape: {type: r, width: 225, height: 87, points: [], radius: null}
        interface: true
        elevation: 0
        sort: 0
        levels: []
    tokens: []
    lights: []
    notes:
      - _id: "7HSqFZxUUXJmEDdv"
        entryId: jkVk6upnvlCeWcuE
        x: 750
        y: 650
        iconSize: 75
        fontFamily: Signika
        fontSize: 48
        textAnchor: 1
        textColor: "#ffffff"
        flags:
          autoIconFlags:
            autoIcon: true
            iconType: circle
            fontFamily: ""
            strokeWidth: "20"
            iconText: S31
            foreColor: "#ff0000ff"
            backColor: "#ffff00ff"
        texture:
          src: null
          tint: "#ffffff"
          scaleX: 1
          scaleY: 1
          anchorX: 0.5
          anchorY: 0.5
          fit: contain
          alphaThreshold: 0
        pageId: Od88MqzpEdoKbdIM
        text: "#s31"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
      - _id: "3yq99IiIX55ovNfK"
        entryId: jkVk6upnvlCeWcuE
        x: 750
        y: 1350
        iconSize: 75
        fontFamily: Signika
        fontSize: 48
        textAnchor: 1
        textColor: "#ffffff"
        flags:
          autoIconFlags:
            autoIcon: true
            iconType: circle
            fontFamily: ""
            strokeWidth: "20"
            iconText: S32
            foreColor: "#ff0000ff"
            backColor: "#ffff00ff"
        texture:
          src: null
          tint: "#ffffff"
          scaleX: 1
          scaleY: 1
          anchorX: 0.5
          anchorY: 0.5
          fit: contain
          alphaThreshold: 0
        pageId: evV2gVS8CrTtBuLm
        text: "#s32"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
    sounds: []
    tiles: []
    walls:
      - _id: "9jtTPJMTDBAIRvLS"
        c: [576, 391, 576, 879]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: NJl7A7FAoNuAr5QG
        c: [576, 879, 826, 879]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: sK6MwefRAL2JbfW1
        c: [826, 879, 938, 879]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: uFwKZ0LarzO8T9bA
        c: [938, 1866, 901, 1866]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: L69drDzQizH6nPP5
        c: [901, 1866, 813, 1866]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: UU2wnZmhb4JpWqVD
        c: [813, 1866, 701, 1866]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: P2mO6fOuOqhO4x2b
        c: [701, 1866, 613, 1866]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: hDBJhLS0GYowEIHq
        c: [613, 1866, 576, 1866]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: DlDA3w93UN5gW5t9
        c: [576, 1866, 576, 979]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: gQTMUydRX1cUUpSN
        c: [576, 979, 813, 979]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: MefQwxnOvdH2Rtsi
        c: [813, 979, 938, 979]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: DVbJOvtFWqlRBZKa
        c: [576, 391, 613, 391]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: f5x0UNjDDduxtoRv
        c: [613, 391, 651, 391]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: LwbfqLTW5ADFloVS
        c: [651, 391, 851, 391]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: ZDYrpY84tUFTApah
        c: [851, 391, 901, 391]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: AVC83OOKqRpForDI
        c: [901, 391, 938, 391]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: RRPunyyQj8CDwoc2
        c: [576, 879, 576, 979]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: cISclPvLDFGMpz8L
        c: [938, 391, 938, 1866]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
    playlist: null
    playlistSound: null
    journal: null
    weather: ""
    flags:
      hm-loc-sbi: {imported: "1.2.0"}
      scene-packer:
        source-module: hm-loc-sbi
        packed-with-version: "2.3.17"
        sourceId: Scene.tilIxYBX31HzazFY
        hash: "5273ef8b44f81939004f0b9472433ac58190980e"
      cf: {id: null, path: Harn Standing Bear Inn, color: "#000000"}
      core: {}
    folder: null
    sort: 0
    regions: []
    environment:
      globalLight:
        luminosity: 0
        enabled: true
        darkness: {max: 0.7, min: 0}
        alpha: 0.5
        bright: false
        color: null
        coloration: 1
        saturation: 0
        contrast: 0
        shadows: 0
      darknessLevel: 0
      darknessLock: false
      cycle: true
      base: {hue: 0, intensity: 0, luminosity: 0, saturation: 0, shadows: 0}
      dark: {hue: 0.7138888888888889, intensity: 0, luminosity: -0.25, saturation: 0, shadows: 0}
    fog: {colors: {explored: null, unexplored: null}, mode: 1}
    journalEntryPage: null
    active: false
    shiftX: 0
    shiftY: 0
    levels:
      - _id: defaultLevel0000
        name: Inn Attic
        background: {color: "#999999", src: null, tint: "#ffffff", alphaThreshold: 0.75}
        elevation: {bottom: 0, top: 20}
        foreground: {src: null, tint: "#ffffff", alphaThreshold: 0.75}
        fog: {src: null}
        textures:
          anchorX: 0.5
          anchorY: 0.5
          offsetX: 0
          offsetY: 0
          fit: fill
          scaleX: 1
          scaleY: 1
          rotation: 0
        visibility: {levels: []}
        sort: 0
        flags: {}
    initialLevel: defaultLevel0000
    transition: {type: null, duration: 1500, activeOnly: false}
---

# \[S31\] Seasonal Staff Quarters {#s31}

The full entry is in [[place-standingbearinnbuilding#s31|Standing Bear Inn Building]].

# \[S32\] Dormitory {#s32}

The full entry is in [[place-standingbearinnbuilding#s32|Standing Bear Inn Building]].
