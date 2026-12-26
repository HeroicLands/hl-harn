---
shortcode: ranwynfarmuppermap
name: {full: Ranwyn Farm Upper}
type: map
subType: battlemap
tags: [gm]
data:
  place: place-ranwynsfarm
  thumbnail: image-hundholtmanorrawynfarmupper
  packFolder: hundholt
  fixup:
    - path: ".notes[XT8PXUgVwWratE59].texture.src"
      type: address
      value: image-hundholtmanord467f1a7r9
    - path: ".tiles[EDAt2lpDy7ItanE8].texture.src"
      type: address
      value: image-hundholtmanorarrow
    - path: ".levels[defaultLevel0000].background.src"
      type: address
      value: image-hundholtmanorrawynfarmupper
  scene:
    name: Rawyn Farm Upper
    navigation: false
    navOrder: 0
    navName: ""
    thumb: null
    width: 2400
    height: 2400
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
      - _id: bhpoec9rr9gbztsk
        x: 1338
        y: 932
        rotation: 0
        hidden: false
        flags: {}
        config:
          dim: 10
          bright: 5
          angle: 360
          color: "#a2642a"
          alpha: 0.05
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
      - _id: "62viz2lpd2g6cimh"
        x: 1489
        y: 1148
        rotation: 0
        hidden: false
        flags: {}
        config:
          dim: 10
          bright: 5
          angle: 360
          color: "#a2642a"
          alpha: 0.05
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
      - _id: XT8PXUgVwWratE59
        entryId: R0WCvQbFCiSW3Ma2
        x: 1550
        y: 950
        iconSize: 50
        fontFamily: Signika
        fontSize: 48
        textAnchor: 1
        textColor: "#ffffff"
        flags:
          autoIconFlags:
            autoIcon: true
            iconType: circle
            fontFamily: Roboto
            fontBold: true
            fontItalics: false
            strokeWidth: "20"
            iconText: R9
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
        pageId: WHC95fHgfZuXK9V1
        text: "#r9"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
    sounds: []
    tiles:
      - _id: EDAt2lpDy7ItanE8
        width: 100
        height: 100
        x: 1647
        y: 1103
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
      - _id: epkmyzax7rcho8j0
        c: [1600, 1200, 1600, 1000]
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
      - _id: br2p9xpruk9z0z4z
        c: [1600, 1000, 1600, 1000]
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
      - _id: nzcc67q077xi4eyz
        c: [1700, 1000, 1700, 800]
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
      - _id: "3vrfim343xfcly2s"
        c: [1500, 1200, 2100, 1200]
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
      - _id: "81tut1sx578wwnce"
        c: [2100, 1200, 2100, 800]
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
      - _id: "8tluwdynysrctmcm"
        c: [2100, 800, 1550, 800]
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
      - _id: cl15uvoj4lgq6999
        c: [1450, 800, 1300, 800]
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
      - _id: drd3zn32ppj7np6l
        c: [1300, 800, 1300, 1200]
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
      - _id: "7wfqnnlsngigd3t7"
        c: [1300, 1200, 1400, 1200]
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
      - _id: nwvg55uy5rh1om76
        c: [1600, 1000, 1700, 1000]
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
      - _id: "6qclref38eip3mjk"
        c: [1400, 1200, 1500, 1200]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: uatwctx4s0msc5uc
        c: [1550, 800, 1450, 800]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: ohm9KXmhDE8eR889
        c: [1700, 1000, 1700, 1200]
        move: 20
        sound: 20
        dir: 0
        door: 0
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
    playlist: null
    playlistSound: null
    journal: null
    weather: ""
    flags:
      hm-loc-hundholt: {imported: "1.0.2"}
      scene-packer:
        source-module: hm-loc-hundholt
        packed-with-version: "2.3.13"
        sourceId: Scene.mvz2EdGwkxih9LXM
        hash: "8dbf7784c2fdf15098180876f73e1466fc669055"
      cf: {id: temp_m80tji3md2, path: "Hundholt#/CF_SEP/Rawyn Farm", color: "#000000"}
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
        name: Rawyn Farm Upper
        background: {color: "#acc4dc", src: null, tint: "#ffffff", alphaThreshold: 0.75}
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

# \[R9\] Knight-Foresters' Room {#r9}

The full entry is in [[place-ranwynsfarm#r9|Ranwyn's Farm]].
