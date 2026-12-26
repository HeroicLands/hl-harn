---
shortcode: standingbearstablesmap
name: {full: Standing Bear Stables Map}
type: map
subType: battlemap
tags: [gm]
data:
  place: place-standingbearstables
  thumbnail: image-standingbearinnstable
  packFolder: standingbearinn
  fixup:
    - path: ".notes[F1yZhzsWfp3CbA8b].texture.src"
      type: address
      value: image-standingbearinn26ea1351h1
    - path: ".notes[LMp8qPypK0u2XeGS].texture.src"
      type: address
      value: image-standingbearinn68cf7984h2
    - path: ".notes[25uZSqoyKyV9MTPv].texture.src"
      type: address
      value: image-standingbearinn7927caebh3
    - path: ".levels[defaultLevel0000].background.src"
      type: address
      value: image-standingbearinnstable
  scene:
    name: Stables
    navigation: false
    navOrder: 0
    navName: ""
    thumb: null
    width: 2000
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
      - _id: MLyuhj2ZITpNDDrO
        x: 644
        y: 1028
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
      - _id: F1yZhzsWfp3CbA8b
        entryId: URWmGjbfwo5HcQTT
        x: 900
        y: 1700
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
            iconText: H1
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
        pageId: WXjvJI9n6LqYsnSk
        text: "#h1"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
      - _id: LMp8qPypK0u2XeGS
        entryId: URWmGjbfwo5HcQTT
        x: 900
        y: 1050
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
            iconText: H2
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
        pageId: FKx9MDrUG7nZxXvi
        text: "#h2"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
      - _id: "25uZSqoyKyV9MTPv"
        entryId: URWmGjbfwo5HcQTT
        x: 1900
        y: 1600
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
            iconText: H3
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
        pageId: OSUWEPFtksuExZCn
        text: "#h3"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
    sounds: []
    tiles: []
    walls:
      - _id: orHTa22gKzVMtpKd
        c: [1200, 900, 1200, 837]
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
      - _id: rZCGv1G4Iedaop7G
        c: [1200, 837, 1137, 837]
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
      - _id: "4DYVRXQ8sZKOGow5"
        c: [1137, 837, 1050, 825]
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
      - _id: F9LXg42GyLmPs851
        c: [1050, 825, 950, 825]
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
      - _id: qbZe5dl6vm1ixzaY
        c: [950, 825, 862, 825]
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
      - _id: ch8UWi05A7mNkeXP
        c: [862, 825, 762, 825]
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
      - _id: jIJMSg7uOvntKOxs
        c: [762, 825, 687, 825]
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
      - _id: FYWrrObJu8LAHljA
        c: [687, 825, 625, 825]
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
      - _id: aeULPbm0tX4A2J3u
        c: [625, 825, 625, 1312]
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
      - _id: OHO2MKafI0K4x68k
        c: [625, 1312, 625, 1362]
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
      - _id: Eq6soKQ9YaPCjaCe
        c: [625, 1362, 625, 1512]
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
      - _id: zCJ9MCBGWiUi67Ed
        c: [625, 1512, 625, 1562]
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
      - _id: QFNlHdtQHZxItFWg
        c: [625, 1562, 625, 1700]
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
      - _id: o5O9f2eFZJbhhx3W
        c: [625, 1700, 625, 1737]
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
      - _id: "7TLjK8nlHjoEsVna"
        c: [625, 1737, 625, 1875]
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
      - _id: wzC4CZfFVyczGn0V
        c: [625, 1875, 625, 1925]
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
      - _id: vngTq0ryab4n9sQV
        c: [625, 1925, 612, 2075]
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
      - _id: folXnup3qymDWEM6
        c: [612, 2075, 625, 2125]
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
      - _id: fEeXPUQOkM1g2DZo
        c: [625, 2125, 625, 2287]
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
      - _id: NvOMsY8wJKssUkSI
        c: [625, 2287, 625, 2325]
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
      - _id: aluLCho1P1W9MEPS
        c: [625, 2325, 625, 2487]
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
      - _id: d2kyyqHP51Tms0IO
        c: [625, 2487, 625, 2525]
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
      - _id: B9Q0KHRYUy9YdKxS
        c: [625, 2525, 625, 2600]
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
      - _id: vKRmRyK3IX7m7pGh
        c: [625, 2600, 1187, 2600]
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
      - _id: d11Cyqu1nOo4dPui
        c: [1187, 2600, 1187, 2525]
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
      - _id: zCtxd2YIis1jDC2G
        c: [1187, 2525, 1187, 2487]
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
      - _id: "9Q7n3n27yshsK4VS"
        c: [1187, 2487, 1200, 2325]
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
      - _id: PfoHFag3CRZx8M8a
        c: [1200, 2325, 1200, 2287]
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
      - _id: O9ifbzcjv3C2AQui
        c: [1200, 2287, 1200, 2125]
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
      - _id: r6R8r8yavdFlNsKG
        c: [1200, 2125, 1200, 2075]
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
      - _id: eZmJzA4sniFxhFJK
        c: [1200, 2075, 1200, 1925]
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
      - _id: YSB415GpkznLz997
        c: [1200, 1925, 1200, 1887]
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
      - _id: qu1InPXWwtPmV5nZ
        c: [1200, 1887, 1200, 1800]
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
      - _id: "9aZ48PCr2BcHWyhR"
        c: [1200, 1800, 1200, 1712]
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
      - _id: kmvG4RRVYkTE55xg
        c: [1200, 1712, 1200, 1612]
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
      - _id: oc5udZi1hNaQSuJc
        c: [1200, 1612, 1200, 1550]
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
      - _id: EIQx78sn5B7PBH7y
        c: [1200, 1550, 1200, 1512]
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
      - _id: BqMFMYKJwe7pQ10Z
        c: [1200, 1512, 1200, 1362]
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
      - _id: "25cVArK9X4UWe9yr"
        c: [1200, 1362, 1200, 1312]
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
      - _id: "6WhEASijo2tUCieq"
        c: [1200, 1312, 1200, 1000]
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
      - _id: To3D1tGjUZFYp2T6
        c: [1200, 1000, 1200, 900]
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
      - _id: gz0V5Dxyp4KSBlmC
        c: [2200, 1600, 2200, 812]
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
      - _id: Kdpih3L39rULyRgP
        c: [2200, 812, 1625, 812]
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
      - _id: ehAeSm9xkTImswoe
        c: [1625, 812, 1612, 2575]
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
      - _id: zE7LCvAHW6rSFUk3
        c: [1612, 2575, 2200, 2587]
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
      - _id: HrLDZEBsVyBaXX2d
        c: [2200, 2587, 2200, 1800]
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
      - _id: xUXi94MSfJp6kYrZ
        c: [2200, 1800, 2200, 1700]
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
      - _id: "8rLV5JEBjojzYeBH"
        c: [2200, 1700, 2200, 1600]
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
      - _id: "2A9f12pw1cmQmgsy"
        c: [625, 1437, 837, 1437]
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
      - _id: zT43Z39j9rSulxN6
        c: [625, 1637, 825, 1637]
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
      - _id: qxCvDncl8fA4bVZK
        c: [625, 1800, 825, 1800]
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
      - _id: hgfdFFyuDwrq0vIY
        c: [625, 2000, 837, 2000]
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
      - _id: xrfcc95fFICIDmvR
        c: [625, 2212, 825, 2200]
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
      - _id: "3MlAanc5Tnn0qop8"
        c: [625, 2400, 837, 2400]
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
      - _id: bwvnWnZiRqDWLcO9
        c: [837, 2312, 837, 2487]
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
      - _id: ciNh3sFhzXhezs33
        c: [975, 2500, 975, 2600]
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
      - _id: twGrlJHQuX0CYe8Q
        c: [975, 2100, 975, 2300]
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
      - _id: hDavIwk5AKpXo5GR
        c: [975, 2200, 1200, 2212]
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
      - _id: l7toWEPwTBgJhuZs
        c: [987, 2000, 1200, 2000]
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
      - _id: kqxZhXgl54yhDMWy
        c: [987, 1800, 1200, 1800]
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
      - _id: nV595xIDsuHStueG
        c: [987, 1612, 1200, 1612]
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
      - _id: "7HcT9ElnbvckluYH"
        c: [975, 1537, 987, 1612]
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
      - _id: QLkUwjSyaqAAzLSB
        c: [987, 1437, 1200, 1437]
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
      - _id: nZnlLnHTqhrocQmp
        c: [837, 1350, 837, 1525]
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
      - _id: rchXnqbH5WCAiA7n
        c: [975, 1237, 975, 1325]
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
      - _id: nLNntkeXW6RByybP
        c: [837, 1237, 837, 1350]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: "7jq5Yz7hTqGRtu0J"
        c: [975, 1325, 987, 1437]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: UuYvg9vNi1EWQIDD
        c: [987, 1437, 975, 1537]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: dpn5U4qXHgmfEk36
        c: [837, 1525, 825, 1637]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: Q669XuXAvqjB0lhu
        c: [837, 1900, 837, 2100]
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
      - _id: MIcA02GZIP8oM5CH
        c: [987, 1800, 975, 1900]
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
      - _id: n6iofE0yYpR2PY0o
        c: [825, 1800, 837, 1900]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: HlOCAMrSWvaubjmP
        c: [975, 1900, 987, 2000]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: OXfFQ9Z2QTCt3zWd
        c: [837, 2100, 825, 2200]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: zeOQ3Z3ccoE6r3ek
        c: [825, 2200, 837, 2312]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: N5MVydMFfoeeJoPL
        c: [837, 2487, 837, 2600]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: "4ITcWZrWUmAphIXJ"
        c: [987, 2400, 1187, 2400]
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
      - _id: KFEWOkLd2iQitXH9
        c: [987, 2400, 975, 2500]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: pmERkL9CO6MM5NQ2
        c: [975, 2300, 987, 2400]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: pK51PLCitwcbp1k1
        c: [987, 2000, 975, 2100]
        move: 20
        sound: 20
        dir: 0
        door: 1
        ds: 0
        flags: {}
        light: 0
        sight: 0
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: cP2nmS8z3Hjn8nXb
        c: [875, 1237, 625, 1237]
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
      - _id: "9eUr5pvXCjJ2sRaA"
        c: [875, 1237, 975, 1237]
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
      - _id: SdtyqxGrVNU23wOB
        c: [975, 1237, 1200, 1237]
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
      - _id: mF5YoR4aVscOnwjo
        c: [512, 612, 2487, 612]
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
      - _id: "3BmrLvR0vgrywvmJ"
        c: [2487, 612, 2487, 2987]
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
      - _id: "3fXRdD928pFJ9ctX"
        c: [2487, 2987, 512, 2987]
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
      - _id: lnUX48MVvVvll4Da
        c: [512, 2987, 512, 612]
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
      - _id: P7AoBliauEA8MR54
        c: [1412, 612, 1437, 2987]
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
        sourceId: Scene.zZsakKzcLKpxs9a7
        hash: "4553aec60be979f9eff3f3ca7e2f7134e5093291"
      undefined: {hash: d1868745ddb7d133ef1ee1d238d553b49718144a}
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
        name: Stables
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

# \[H1\] Stable {#h1}

The full entry is in [[place-standingbearstables#h1|Standing Bear Stables]].

# \[H2\] Ostler's Quarters {#h2}

The full entry is in [[place-standingbearstables#h2|Standing Bear Stables]].

# \[H3\] Stables - Hayloft {#h3}

The full entry is in [[place-standingbearstables#h3|Standing Bear Stables]].
