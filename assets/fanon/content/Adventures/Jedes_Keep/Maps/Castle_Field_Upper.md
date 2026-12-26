---
shortcode: castlefieldupper
name: {full: Castle Field Upper}
type: map
subType: battlemap
tags: [gm]
data:
  place: place-jedescastlefield
  thumbnail: image-jedeskeepcastlefieldupper
  packFolder: jedes
  fixup:
    - path: ".notes[8r7duJhSziutGMoF].texture.src"
      type: address
      value: image-jedeskeep23f58e6c5
    - path: ".notes[4yRVkH2VOfzGPNYJ].texture.src"
      type: address
      value: image-jedeskeep78013e23c6
    - path: ".notes[b0AN3IpxMXdpNVSi].texture.src"
      type: address
      value: image-jedeskeep7c7dbb54c7
    - {path: ".tiles[pQYjSLQWA1cAgu9Q].texture.src", type: address, value: image-jedeskeeparrow}
    - path: ".levels[defaultLevel0000].background.src"
      type: address
      value: image-jedeskeepcastlefieldupper
  scene:
    name: Castle Field Upper
    navigation: false
    navOrder: 0
    navName: ""
    thumb: null
    width: 3000
    height: 2200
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
      - _id: SZupTesHKrzItUzT
        x: 1500
        y: 2150
        rotation: 0
        hidden: false
        flags: {}
        config:
          dim: 20
          bright: 10
          angle: 360
          color: "#7f4a14"
          alpha: 0.25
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
      - _id: "8r7duJhSziutGMoF"
        entryId: oQwxtQYEoZPtOKht
        x: 1350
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
            iconText: C5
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
        pageId: lbEC85Ot4qydUd4r
        text: "#c5"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
      - _id: "4yRVkH2VOfzGPNYJ"
        entryId: oQwxtQYEoZPtOKht
        x: 1650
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
            iconText: C6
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
        pageId: UEmxspInCFDQWlYe
        text: "#c6"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
      - _id: b0AN3IpxMXdpNVSi
        entryId: oQwxtQYEoZPtOKht
        x: 1500
        y: 2100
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
            iconText: C7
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
        pageId: "1EYrGTCQtSwqt94v"
        text: "#c7"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
    sounds: []
    tiles:
      - _id: pQYjSLQWA1cAgu9Q
        width: 100
        height: 100
        x: 1450
        y: 1650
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
      - _id: dviy6izu93sy2jdf
        c: [1200, 1000, 1600, 1000]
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
      - _id: "3eo4uqrpoeflon4j"
        c: [1700, 1000, 1800, 1000]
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
      - _id: aa2ypv7bqkhqs3np
        c: [1800, 1000, 1800, 1000]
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
      - _id: e08dptyvq7790bwc
        c: [1800, 1000, 1800, 1000]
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
      - _id: aadbgot53fsgow21
        c: [1200, 2200, 1200, 2200]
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
      - _id: e6oxkcm5hrodr3ye
        c: [1200, 2200, 1800, 2200]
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
      - _id: cq2sgjcjia7ood7v
        c: [1200, 1000, 1200, 1150]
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
      - _id: "4m7c40ybvaiol61a"
        c: [1200, 1250, 1200, 1400]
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
      - _id: k01hwlevv6e8c71m
        c: [1200, 1500, 1200, 1650]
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
      - _id: kxzcjjqdaeoj2udt
        c: [1200, 1750, 1200, 1950]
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
      - _id: "4giifs2yhh48avll"
        c: [1200, 2050, 1200, 2200]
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
      - _id: w5n8b9r404rc2wtf
        c: [1200, 2200, 1200, 2200]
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
      - _id: w9kzl1pewbq2skgq
        c: [1800, 1000, 1800, 1000]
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
      - _id: k0h6fpow02kafjyq
        c: [1800, 1000, 1800, 1650]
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
      - _id: dg8a4udtk0vx26ii
        c: [1800, 1750, 1800, 1950]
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
      - _id: ratl407b0ugfa7ei
        c: [1800, 2050, 1800, 2200]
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
      - _id: "3xnt0fndn8oe1rsp"
        c: [1800, 1000, 1800, 1000]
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
      - _id: "0brlam5zoaxrf8sh"
        c: [1800, 1000, 3100, 1000]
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
      - _id: dvg0v2co6idb5de5
        c: [3100, 1000, 3100, 1600]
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
      - _id: gq8hkqwuvgucvxaf
        c: [3100, 1600, 1800, 1600]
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
      - _id: vfu44wtq8nmzlghx
        c: [1300, 1600, 1700, 1600]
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
      - _id: oaq5x9we6n97k8lt
        c: [1500, 1000, 1500, 1600]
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
      - _id: upk1vk9fgm8z2s9o
        c: [1200, 1800, 1400, 1800]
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
      - _id: cmps6110iy6mdemx
        c: [1500, 1800, 1800, 1800]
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
      - _id: urrqa4g2frh87pur
        c: [1600, 1000, 1700, 1000]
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
      - _id: c51grzye4dw1cj6z
        c: [1200, 1150, 1200, 1250]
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
      - _id: "4qlxaslpdfahj7yi"
        c: [1200, 1400, 1200, 1500]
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
      - _id: lrvp0c1b5fdn2odi
        c: [1200, 1650, 1200, 1750]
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
      - _id: tf04yokwot4yt71g
        c: [1200, 1950, 1200, 2050]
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
      - _id: ntq6mvoh6vkezg63
        c: [1800, 1650, 1800, 1750]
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
      - _id: "3lt5dffeyfvwbr76"
        c: [1800, 1950, 1800, 2050]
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
      - _id: "5l9eylqhd3psjp4j"
        c: [1200, 1600, 1300, 1600]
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
      - _id: w5rgr32m25bxkzr6
        c: [1700, 1600, 1800, 1600]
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
      - _id: bp2ar0z98qfpnnqy
        c: [1400, 1800, 1500, 1800]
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
    playlist: null
    playlistSound: null
    journal: null
    weather: ""
    flags:
      hm-loc-jedes: {imported: "1.1.0"}
      scene-packer:
        source-module: hm-loc-jedes
        packed-with-version: "2.3.17"
        sourceId: Scene.fcqE64vGvGmdzBuG
        hash: f3cb7671f3c6fb98353e31e00c66d6054ec3c58d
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
        name: Castle Field Upper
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

# \[C5\] 1st Manus LH Bunkroom {#c5}

The full entry is in [[place-jedescastlefield#c5|Castle Field]].

# \[C6\] 2nd Manus LH Bunkroom {#c6}

The full entry is in [[place-jedescastlefield#c6|Castle Field]].

# \[C7\] Guard Commander's Quarters {#c7}

The full entry is in [[place-jedescastlefield#c7|Castle Field]].
