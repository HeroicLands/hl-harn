---
shortcode: gethagatehouseinncellar
name: {full: Gatehouse Inn Cellar}
type: map
subType: battlemap
tags: [gm]
data:
  place: place-gethagatehouseinn
  thumbnail: image-gethakeepgatehouseinncellar
  packFolder: getha
  fixup:
    - path: ".notes[iJU7lXUyaVKGqFqy].texture.src"
      type: address
      value: image-gethakeep96667c0cl6
    - {path: ".tiles[g7CJAmOtq9bffU8h].texture.src", type: address, value: image-gethakeeparrow}
    - {path: ".tiles[BSbkGfjngsqRlp3l].texture.src", type: address, value: image-gethakeeparrow}
    - path: ".levels[defaultLevel0000].background.src"
      type: address
      value: image-gethakeepgatehouseinncellar
  scene:
    name: Gatehouse Inn Cellar
    navigation: false
    navOrder: 0
    navName: ""
    thumb: null
    width: 1000
    height: 1000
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
      - _id: xi58765glyqzhbe4
        x: 702
        y: 738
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
          darkness: {min: 0.2, max: 1}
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
      - _id: iJU7lXUyaVKGqFqy
        entryId: zR4hVBMFE8IPf2gY
        x: 800
        y: 800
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
      - _id: g7CJAmOtq9bffU8h
        width: 100
        height: 100
        x: 650
        y: 500
        rotation: 0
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
          anchorX: 0
          anchorY: 0
          fit: fill
          alphaThreshold: 0.75
        sort: 100
        restrictions: {light: false, weather: false}
        elevation: 0
        levels: []
      - _id: BSbkGfjngsqRlp3l
        width: 100
        height: 100
        x: 850
        y: 650
        rotation: 90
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
      - _id: hvp16qw9545n7r2a
        c: [600, 500, 900, 500]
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
      - _id: ka55q8uksg8kas22
        c: [900, 500, 900, 1100]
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
      - _id: hio9fq11t2ebadfv
        c: [900, 1100, 500, 1100]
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
      - _id: mkke3h88pxp13k3d
        c: [500, 1100, 500, 700]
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
      - _id: "1tadkfwndqb3k4ki"
        c: [500, 700, 800, 700]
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
      - _id: o1ssigyy77btozmn
        c: [800, 700, 800, 600]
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
      - _id: "6v8orfjjyhl1zu67"
        c: [800, 600, 600, 600]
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
      - _id: gyxo70fehih4kst9
        c: [600, 600, 600, 500]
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
        sourceId: Scene.pRtbLuvHHIIHe5ie
        hash: "5c59b032aa82111393a4830c2ce8d4d7834a2bcb"
        source-module: hm-loc-getha
      cf: {id: temp_ml72r2o1m8h, path: "Getha#/CF_SEP/Gatehouse Inn", color: "#000000"}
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
        name: Gatehouse Inn Cellar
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
