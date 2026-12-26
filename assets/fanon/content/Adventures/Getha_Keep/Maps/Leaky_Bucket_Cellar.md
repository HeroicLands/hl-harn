---
shortcode: gethaleakybucketcellar
name: {full: Leaky Bucket Cellar}
type: map
subType: battlemap
tags: [gm]
data:
  place: place-gethaleakybucketinn
  thumbnail: image-gethakeepleakybucketcellar
  packFolder: getha
  fixup:
    - path: ".notes[cdXG4E9SIWm09lNh].texture.src"
      type: address
      value: image-gethakeep96667c0cl6
    - {path: ".tiles[qJBsGbM8HpYEVMiP].texture.src", type: address, value: image-gethakeeparrow}
    - {path: ".tiles[2clGUiby7ENqmXmv].texture.src", type: address, value: image-gethakeeparrow}
    - path: ".levels[defaultLevel0000].background.src"
      type: address
      value: image-gethakeepleakybucketcellar
  scene:
    name: Leaky Bucket Cellar
    navigation: false
    navOrder: 0
    navName: ""
    thumb: null
    width: 800
    height: 900
    padding: 0.25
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
    drawings: []
    tokens: []
    lights:
      - _id: yrram0mznlmxejz9
        x: 544
        y: 646
        rotation: 0
        hidden: false
        flags: {}
        config:
          dim: 10
          bright: 5
          angle: 360
          color: "#a2642a"
          alpha: 0.04
          animation: {speed: 1, intensity: 3, type: torch, reverse: false}
          darkness: {min: 0, max: 1}
          coloration: 1
          luminosity: 0.5
          saturation: 0
          contrast: 0
          shadows: 0
          attenuation: 0.5
          negative: false
          priority: 0
        walls: true
        vision: false
        elevation: 0
        levels: []
        locked: false
    notes:
      - _id: cdXG4E9SIWm09lNh
        entryId: zR4hVBMFE8IPf2gY
        x: 650
        y: 650
        iconSize: 50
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
            iconText: L6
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
        pageId: "5mWQkMGsB5rvad7G"
        text: "#l6"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
    sounds: []
    tiles:
      - _id: qJBsGbM8HpYEVMiP
        width: 100
        height: 100
        x: 701
        y: 951
        rotation: 180
        alpha: 1
        hidden: false
        locked: false
        occlusion: {alpha: 0, modes: []}
        video: {loop: true, autoplay: true, volume: 0}
        flags: {}
        texture:
          src: null
          scaleX: 1
          scaleY: 1
          tint: "#ffffff"
          anchorX: 0.5
          anchorY: 0.5
          fit: fill
          alphaThreshold: 0.75
        sort: 100
        restrictions: {light: false, weather: false}
        elevation: 0
        levels: []
      - _id: "2clGUiby7ENqmXmv"
        width: 100
        height: 100
        x: 550
        y: 850
        rotation: 270
        alpha: 1
        hidden: false
        locked: false
        occlusion: {alpha: 0, modes: []}
        video: {loop: true, autoplay: true, volume: 0}
        flags: {}
        texture:
          src: null
          scaleX: 1
          scaleY: 1
          tint: "#ffffff"
          anchorX: 0.5
          anchorY: 0.5
          fit: fill
          alphaThreshold: 0.75
        sort: 100
        restrictions: {light: false, weather: false}
        elevation: 0
        levels: []
    walls:
      - _id: afo9lbgwaemr49ia
        c: [800, 1000, 500, 1000]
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
      - _id: zgdfej2yc0rln6t3
        c: [500, 1000, 500, 500]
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
      - _id: p6kgxarjbur61906
        c: [500, 500, 800, 500]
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
      - _id: huh4qguohmn3v9zb
        c: [800, 500, 800, 800]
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
      - _id: ishlm9s479k8uwc2
        c: [800, 800, 600, 800]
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
      - _id: fa56j2iht08j8t1n
        c: [600, 800, 600, 900]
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
      - _id: "7uuv0xjhf82yh0d2"
        c: [600, 900, 800, 900]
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
      - _id: sfa25vyjwxcr9be2
        c: [800, 900, 800, 1000]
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
      hm-loc-getha: {imported: "1.1.0"}
      scene-packer:
        packed-with-version: "2.3.13"
        sourceId: Scene.HOlSnzlw0inUmIWK
        hash: "794319624b0c78aebf610f98927143fa6b555484"
        source-module: hm-loc-getha
      cf: {id: temp_7js6x30qupq, path: "Getha#/CF_SEP/Leaky Bucket Inn", color: "#000000"}
      core: {}
    folder: null
    sort: 0
    regions: []
    environment:
      globalLight:
        luminosity: 0
        enabled: false
        darkness: {max: 1, min: 0}
        alpha: 0.5
        bright: false
        color: null
        coloration: 1
        saturation: 0
        contrast: 0
        shadows: 0
      darknessLevel: 1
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
        name: Leaky Bucket Cellar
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

# \[L6\] Cellar {#l6}

The full entry is in [[place-gethaleakybucketinn#l6|Leaky Bucket Inn]].
