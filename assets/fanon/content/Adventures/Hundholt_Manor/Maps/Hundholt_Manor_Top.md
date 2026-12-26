---
shortcode: hundholtmanortopmap
name: {full: Hundholt Manor Top}
type: map
subType: battlemap
tags: [gm]
data:
  place: place-hundholtmanortop
  thumbnail: image-hundholtmanorhundholtmanortop
  packFolder: hundholt
  fixup:
    - path: ".notes[coBKCXRt1cEjPNlW].texture.src"
      type: address
      value: image-hundholtmanor12f0bb90c3
    - path: ".notes[yUV6cKqEfa2scYph].texture.src"
      type: address
      value: image-hundholtmanor46bd7066a3
    - path: ".tiles[cOMpZiqmxP4tpKwa].texture.src"
      type: address
      value: image-hundholtmanorarrow
    - path: ".levels[defaultLevel0000].background.src"
      type: address
      value: image-hundholtmanorhundholtmanortop
  scene:
    name: Hundholt Manor Top
    navigation: false
    navOrder: 0
    navName: ""
    thumb: null
    width: 3500
    height: 3300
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
      - _id: ozaxqmpcnnn0rorp
        x: 3245
        y: 2034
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
      - _id: "2zyhxjpxamkitfs5"
        x: 3500
        y: 2456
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
      - _id: "0ta73gwwuo38qj0r"
        x: 3750
        y: 2200
        rotation: 0
        hidden: false
        flags: {}
        config:
          dim: 20
          bright: 10
          angle: 360
          color: "#7f4a14"
          alpha: 0.05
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
      - _id: coBKCXRt1cEjPNlW
        entryId: "7FzRQ0bC1l9PpvAz"
        x: 3450
        y: 2250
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
            iconText: C3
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
        pageId: GFUDQUoKGk0D1r1d
        text: "#c3"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
      - _id: yUV6cKqEfa2scYph
        entryId: "7FzRQ0bC1l9PpvAz"
        x: 2750
        y: 3350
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
            iconText: A3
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
        pageId: Re5vUdJVHZlkTnnh
        text: "#a3"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
    sounds: []
    tiles:
      - _id: cOMpZiqmxP4tpKwa
        width: 100
        height: 100
        x: 3350
        y: 2450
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
    walls:
      - _id: yc4wf9ayen30qpyt
        c: [2650, 3250, 2950, 3250]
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
      - _id: ul5qu9hkloi2953k
        c: [2950, 3250, 2950, 3550]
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
      - _id: "2vi0v2sohphwdgay"
        c: [2950, 3550, 2650, 3550]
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
      - _id: c20y5r7xt076zi84
        c: [2650, 3550, 2650, 3250]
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
      - _id: k2s4hrc7rzgpy38n
        c: [3800, 2000, 3800, 1900]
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
      - _id: "6jnh86gi0wt6ts9j"
        c: [3800, 1900, 3700, 1900]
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
      - _id: sw9nydy221s8uwdp
        c: [3600, 1900, 3400, 1900]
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
      - _id: "0k9b7ezdg5mgpqh8"
        c: [3300, 1900, 3200, 1900]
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
      - _id: fgk33zi9a469ihqc
        c: [3200, 1900, 3200, 2200]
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
      - _id: l3dtcudyvqf0dcww
        c: [3200, 2300, 3200, 2500]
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
      - _id: m26x3la4z34pwwin
        c: [3200, 2500, 3300, 2500]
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
      - _id: "1urxquzdgbn2n7om"
        c: [3400, 2500, 3600, 2500]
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
      - _id: di4hc7hsaxi22h3m
        c: [3700, 2500, 3800, 2500]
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
      - _id: rpvzz5p741ac3955
        c: [3800, 2500, 3800, 2400]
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
      - _id: "30jwkup61l6la9u1"
        c: [3800, 2300, 3800, 2100]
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
      - _id: x44amxhsnnsk4ufi
        c: [3700, 1900, 3600, 1900]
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
      - _id: vxxhe33fs62uf7lv
        c: [3400, 1900, 3300, 1900]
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
      - _id: y7bbnf9xju5uhvg7
        c: [3200, 2200, 3200, 2300]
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
      - _id: "3lzjk3t893t8mg4l"
        c: [3300, 2500, 3400, 2500]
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
      - _id: p0bx5mbxubb77j0b
        c: [3600, 2500, 3700, 2500]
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
      - _id: jm9wsfj4r7if6d8a
        c: [3800, 2400, 3800, 2300]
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
      - _id: "7x7fxlfjd6gjmux9"
        c: [3800, 2100, 3800, 2000]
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
      - _id: jzFfXbfjUurvPU49
        c: [3400, 2400, 3200, 2400]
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
        sourceId: Scene.b6dG7DbPEYyeosJo
        hash: ceb328c4b0f09448c7f54fa8b6deb412385d3c63
      cf: {id: temp_yzazwcmmxm, path: "Hundholt#/CF_SEP/Hundholt Manor", color: "#000000"}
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
        name: Hundholt Manor Top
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

# \[A3\] Watch Post {#a3}

The full entry is in [[place-hundholtmanortop#a3|Hundholt Manor Top Level]].

# \[C3\] Bailiff's Chambers {#c3}

The full entry is in [[place-hundholtmanortop#c3|Hundholt Manor Top Level]].
