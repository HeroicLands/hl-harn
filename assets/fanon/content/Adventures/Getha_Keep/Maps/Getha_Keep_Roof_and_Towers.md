---
shortcode: gethakeeproofandtowers
name: {full: Getha Keep Roof and Towers}
type: map
subType: battlemap
tags: [gm]
data:
  place: place-gethakeeproof
  thumbnail: image-gethakeepgethakeep4
  packFolder: getha
  fixup:
    - path: ".notes[fC597FALJmxp7mOW].texture.src"
      type: address
      value: image-gethakeep3423cfe6k41
    - path: ".notes[XcowY3gBmhq7uvOz].texture.src"
      type: address
      value: image-gethakeepdfe48ec5k42
    - path: ".tiles[lYgKyDRBgayzIF6H].texture.src"
      type: address
      value: image-gethakeepcompassroseblack
    - path: ".tiles[9jS722FUMcG4O9aN].texture.src"
      type: address
      value: image-gethakeepcirclearrow
    - path: ".tiles[KKBT48WbkESRUWYt].texture.src"
      type: address
      value: image-gethakeepcirclearrow
    - path: ".levels[defaultLevel0000].background.src"
      type: address
      value: image-gethakeepgethakeep4
  scene:
    name: Getha Keep Roof and Towers
    navigation: false
    navOrder: 0
    navName: ""
    thumb: null
    width: 3000
    height: 3000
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
    drawings:
      - _id: fH4Qsml04H94zKyJ
        author: LJc1oOgukvummfb8
        x: 1163
        y: 1000
        rotation: 0
        bezierFactor: 0
        fillType: 0
        fillColor: "#ffffff"
        fillAlpha: 0
        strokeWidth: 0
        strokeColor: "#ffffff"
        strokeAlpha: 1
        texture: null
        text: "N"
        fontFamily: Signika
        fontSize: 96
        textColor: "#000000"
        textAlpha: 1
        hidden: false
        locked: false
        flags: {}
        shape: {type: r, width: 113, height: 75, points: [], radius: null}
        interface: true
        elevation: 0
        sort: 0
        levels: []
    tokens: []
    lights: []
    notes:
      - _id: fC597FALJmxp7mOW
        entryId: raZHjBv3v071eKb1
        x: 2450
        y: 1850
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
            iconText: K41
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
        pageId: NcT1k98AbhN2HCJi
        text: "#k41"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
      - _id: XcowY3gBmhq7uvOz
        entryId: raZHjBv3v071eKb1
        x: 2050
        y: 1750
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
            iconText: K42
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
        pageId: DvvU5Zdm6kygpVah
        text: "#k42"
        global: false
        elevation: 0
        sort: 0
        author: null
        levels: []
        locked: false
    sounds: []
    tiles:
      - _id: lYgKyDRBgayzIF6H
        width: 324
        height: 394
        x: 1250
        y: 800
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
      - _id: "9jS722FUMcG4O9aN"
        width: 100
        height: 100
        x: 2955
        y: 2862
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
      - _id: KKBT48WbkESRUWYt
        width: 100
        height: 100
        x: 1595
        y: 1484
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
      - _id: "1tdzhpdwr3b9bayu"
        c: [2800, 1300, 2800, 1700]
        move: 20
        sound: 20
        dir: 2
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: "9ckarw7upex7e0pw"
        c: [2925, 1700, 3200, 1700]
        move: 20
        sound: 20
        dir: 2
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: pxcz4x4f2phah95g
        c: [3200, 1700, 3200, 1300]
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
      - _id: c2mt1ofntm7n6129
        c: [3200, 1300, 2800, 1300]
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
      - _id: uxczgpkpmup7219l
        c: [1400, 2700, 1800, 2700]
        move: 20
        sound: 20
        dir: 1
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: pqj2lx7212trrfcc
        c: [1800, 2825, 1800, 3100]
        move: 20
        sound: 20
        dir: 1
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: wyr513ocpl0llrew
        c: [1800, 3100, 1400, 3100]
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
      - _id: "2a2acpnnyciitrq8"
        c: [1400, 3100, 1400, 2700]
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
      - _id: q648yo1bttjviawv
        c: [2400, 1700, 2400, 1700]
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
      - _id: cccxt3fpkyije8xp
        c: [2400, 1700, 2400, 1900]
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
      - _id: ajrdf88w2rkynq49
        c: [2400, 1900, 2700, 1900]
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
      - _id: euxaoivn873ywvlq
        c: [2700, 1900, 2700, 1700]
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
      - _id: zcfr9prfugnqusff
        c: [2700, 1700, 2500, 1700]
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
      - _id: rvmc4y8aqwo3zbv7
        c: [3000, 2300, 3000, 2700]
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
      - _id: "7beq0o75qk2aifs9"
        c: [1800, 1400, 1800, 1400]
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
      - _id: qkwfa5an820bxhtw
        c: [1800, 1400, 1800, 1300]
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
      - _id: u4joe7sgdog2pm68
        c: [1800, 1300, 1400, 1300]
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
      - _id: e26s8n970hp7anzl
        c: [1400, 1300, 1400, 1600]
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
      - _id: "7toai3m3yz3h3z5a"
        c: [1800, 1600, 1800, 1400]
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
      - _id: tez525hpjxhfq94u
        c: [1800, 1400, 1800, 1400]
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
      - _id: "3mrwap9p7a3f35xr"
        c: [1600, 1600, 1800, 1700]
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
      - _id: lyfvsoqi45fozdrr
        c: [1800, 1700, 1400, 1700]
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
      - _id: iruwm3nfiy56n3s4
        c: [1400, 1700, 1400, 1600]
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
      - _id: otkarf2jykun98is
        c: [2900, 2900, 2800, 2800]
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
      - _id: xcomks8pg1x54w0j
        c: [2800, 2800, 2800, 2800]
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
      - _id: "1hj8nuaws6tytejj"
        c: [2800, 2800, 2800, 2800]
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
      - _id: qgrx5ehfu7gzh2y3
        c: [2800, 2800, 2800, 3100]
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
      - _id: e7uj7n1dhi8xvkid
        c: [2800, 3100, 3200, 3100]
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
      - _id: y1f2idg6skb9dw88
        c: [3200, 3100, 3200, 2700]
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
      - _id: xvc8t45hs3b4bv4m
        c: [3200, 2700, 2800, 2700]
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
      - _id: "54gqe1dd0cqkiajp"
        c: [2800, 2700, 3000, 2800]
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
      - _id: t16t2usomvggpx88
        c: [2800, 2900, 1800, 2900]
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
      - _id: gsxtezt0k8ovxx5w
        c: [1800, 1500, 2800, 1500]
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
      - _id: "5iezt1dex7hpd9lr"
        c: [3000, 1700, 3000, 2200]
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
      - _id: mfh4pxo1io9v5fp0
        c: [3000, 2200, 3400, 2200]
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
      - _id: k42qyo8gckqj0bdn
        c: [3400, 2200, 3400, 2900]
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
      - _id: iw90uphjnxjqaus6
        c: [3400, 2900, 3200, 2900]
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
      - _id: awjtag3ybsdy1kdn
        c: [1600, 2700, 1600, 1700]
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
      - _id: ytmgbaof8mckqivq
        c: [2500, 1700, 2400, 1700]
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
      - _id: q0J5SHcZgTQjCsCn
        c: [2900, 2900, 2900, 3000]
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
      - _id: Yo2AQn9vi5IpC6Q4
        c: [2900, 3000, 3100, 3000]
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
      - _id: zoI9lYqSoUmSAyOi
        c: [3100, 3000, 3100, 2800]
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
      - _id: QhlWraOqPdPGx0eW
        c: [3100, 2800, 3000, 2800]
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
      - _id: j1FP7O9tyXgaLw2E
        c: [1600, 1600, 1500, 1600]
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
      - _id: rCqeUrdDoArZfRxS
        c: [1500, 1600, 1500, 1400]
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
      - _id: "8nJhlaMjQqYzQI2l"
        c: [1500, 1400, 1700, 1400]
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
      - _id: jVEgoMyoHfF91k3n
        c: [1700, 1400, 1700, 1500]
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
      - _id: p4eBRYHbWQXqBFEk
        c: [1900, 1900, 1900, 2500]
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
      - _id: GX4XX1vxw9Ve5nAp
        c: [1900, 2500, 2150, 2500]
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
      - _id: B9JHozXslORKmi1t
        c: [2150, 2500, 2150, 1900]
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
      - _id: VJjDPSICJOPMoto1
        c: [2150, 1900, 1900, 1900]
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
      - _id: oPfuIHX3nUcVMkbR
        c: [2450, 1900, 2450, 2500]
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
      - _id: "1z4AhXXinHijn8uR"
        c: [2450, 2500, 2700, 2500]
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
      - _id: xR49Jqk9JjnsoGdR
        c: [2700, 2500, 2700, 1900]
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
      - _id: pZ69Bh3eE75RbwkW
        c: [2262, 1900, 2262, 2000]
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
      - _id: jUg8FthV7CsWKdfw
        c: [2262, 2000, 2325, 2000]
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
      - _id: PUPEPWneR2B6ZtxE
        c: [2325, 2000, 2337, 1900]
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
      - _id: bNZmIw8PDJ42en2p
        c: [2337, 1900, 2262, 1900]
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
      - _id: dmedrGopkM7dZ7fX
        c: [2262, 2125, 2262, 2262]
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
      - _id: JwydKfp5YUC3qMmP
        c: [2262, 2262, 2337, 2262]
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
      - _id: AkIHrwGovDQ7FKxW
        c: [2337, 2262, 2337, 2137]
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
      - _id: "7EX451cE4HgKq0Ti"
        c: [2337, 2137, 2262, 2125]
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
      - _id: aGyp3HUYMOawWsci
        c: [2275, 2400, 2275, 2500]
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
      - _id: UiVVa2xVPmM6NeUd
        c: [2275, 2500, 2325, 2500]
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
      - _id: "98ZDZP0XjnlGyPmy"
        c: [2325, 2500, 2325, 2400]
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
      - _id: FOQIrYIda9rSvI3x
        c: [2325, 2400, 2275, 2400]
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
      - _id: ug4q3JzGO98Lscp7
        c: [2825, 2150, 2825, 2250]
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
      - _id: pjcZeatLP2igWPdO
        c: [2825, 2250, 2875, 2250]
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
      - _id: TRtthRf337j4jUec
        c: [2875, 2250, 2875, 2150]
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
      - _id: "1ksZIpG5nSluHxLn"
        c: [2875, 2150, 2825, 2150]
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
      - _id: wOMRejc4MXmxjrzZ
        c: [1712, 2137, 1712, 2262]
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
      - _id: dtShCCdSRFy9fnqL
        c: [1712, 2262, 1787, 2262]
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
      - _id: FYUPOAlSeEV4HAJ8
        c: [1787, 2262, 1787, 2137]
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
      - _id: "3u86oNKxV8eaiTei"
        c: [1787, 2137, 1712, 2137]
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
      - _id: "56qNXcOICpZzPd3T"
        c: [1700, 1500, 1800, 1600]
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
      - _id: pqM2Z9LWOlVpdCPF
        c: [3000, 2300, 3100, 2300]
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
      - _id: bOYCCtlGYjU7GfIK
        c: [3100, 2300, 3100, 2587]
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
      - _id: m7uBXOiei8oKgHqR
        c: [3100, 2587, 3300, 2587]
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
      - _id: uYRMzt3HvuIfx9f7
        c: [3300, 2587, 3300, 2300]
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
      - _id: gxGZlTFMSPhzwfIe
        c: [3300, 2300, 3100, 2300]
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
      - _id: "5hBayWcF0FgpwDxi"
        c: [1912, 1762, 1912, 1850]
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
      - _id: YVMeK5VjHJj8b0QX
        c: [1912, 1850, 2187, 1850]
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
      - _id: "3IlJAvZmBdKn8d4L"
        c: [2187, 1850, 2187, 1762]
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
      - _id: G57h5F782zf9D5po
        c: [2187, 1762, 1912, 1762]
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
      - _id: bdE9QSxfIxQw8cMe
        c: [2925, 1700, 2800, 1700]
        move: 0
        sound: 20
        dir: 1
        door: 0
        ds: 0
        flags: {}
        light: 20
        sight: 20
        threshold: {light: null, sight: null, sound: null, attenuation: false}
        animation: null
        levels: []
      - _id: "45V5mLRlLPk811lU"
        c: [1800, 2825, 1800, 2700]
        move: 0
        sound: 20
        dir: 2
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
        sourceId: Scene.86flybzgr5k2XKDU
        hash: e8f59c935f3562241d4b158e19acf3253553dab2
        source-module: hm-loc-getha
      cf: {id: temp_wl4393pot8, path: "Getha#/CF_SEP/Getha Keep", color: "#000000"}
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
        name: Getha Keep Roof and Towers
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

# \[K41\] Keep Falconer's Quarters {#k41}

The full entry is in [[place-gethakeeproof#k41|Getha Keep Roof and Towers]].

# \[K42\] Keep Mews {#k42}

The full entry is in [[place-gethakeeproof#k42|Getha Keep Roof and Towers]].
