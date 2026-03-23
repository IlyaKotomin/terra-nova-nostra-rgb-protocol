# Dark Project Terra Nova / Nostra (ALU81A)

## HID RGB Control Protocol (Reverse Engineered)

---

## Motivation

I wanted my keyboard to change RGB colors as fast as possible.

The simplest solution was to skip intermediate layers and use the protocol directly - so I decided to reverse-engineer it and communicate with the keyboard over HID.

---

## Protocol Overview

### Report Structure

| Byte | Value     | Field      | Description                                                                                                                                               |
| ---- | --------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0    | `0x07-0x08` | Report ID  | ??? - HID report identifier (I have no idea whats the diff, i just send the same command 2 times, first one with `0x07`, second one with `0x08`) |
| 1    | `0x41`      | Command    | Fixed - RGB set command                                                                                                                                   |
| 2    | `0x00–0x2C` | Mode       | Effect mode (see Modes table)                                                                                                                             |
| 3    | `0x00`      | Reserved   | Always zero, also have no idea about this one                                                                                                                                               |
| 4    | `0x00–0xFF` | Speed      | Animation speed (0x00=slowest, 0xFF=fastest)                                                                                                              |
| 5    | `0x00–0xFF` | Hue        | Color hue (`0x00`=red, `0x55`=green, 0xAA=blue)                                                                                                               |
| 6    | `0x00–0xFF` | Saturation | Color purity (`0xFF`=pure color, `0x00`=white/grey)                                                                                                           |
| 7    | `0x00–0x64` | Brightness | Global brightness, 0–100 integer percent                                                                                                                  |
| 8–31 | `0x00` * 24 | Padding    | Always zero                                                                                                                                               |

---

## Example Payloads

### Solid red, 100% brightness, max speed

```
07 41 02 00 ff 00 ff 64  00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00
```

### Solid white, 100% brightness, max speed

```
07 41 02 00 ff 00 00 64  00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00
```

### Pixel Fractal, blue, 80% brightness, speed=120

```
07 41 2c 00 78 aa ff 50  00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00
```

### Disable (all LEDs off)

```
07 41 00 00 ff 00 00 64  00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00
```

---

## Color Model

### RGB -> HSV Conversion

The keyboard stores color as HSV. To convert an RGB input:

```
hue  = round(H° / 360.0 × 255)   ->  maps [0°, 360°)  to [0x00, 0xFF]
sat  = round(S  × 255)           ->  maps [0.0, 1.0]  to [0x00, 0xFF]
val  = brightness_percent        ->  0–100 integer (NOT the HSV V channel)
```

> **Note:** Brightness (byte 7) is a separate global dimmer - it is **not** the V channel of HSV. The HSV V from the color conversion is discarded.

---

### Common Color Values

| Color   | RGB       | Hue `[5]` | Sat `[6]` | Bri `[7]` (100%) |
| ------- | --------- | --------- | --------- | ---------------- |
| Red     | `#FF0000` | `0x00`    | `0xFF`    | `0x64`           |
| Green   | `#00FF00` | `0x55`    | `0xFF`    | `0x64`           |
| Blue    | `#0000FF` | `0xAA`    | `0xFF`    | `0x64`           |
| White   | `#FFFFFF` | `0x00`    | `0x00`    | `0x64`           |
| Cyan    | `#00FFFF` | `0x80`    | `0xFF`    | `0x64`           |
| Yellow  | `#FFFF00` | `0x2B`    | `0xFF`    | `0x64`           |
| Magenta | `#FF00FF` | `0xD5`    | `0xFF`    | `0x64`           |
| Off     | -         | any       | any       | `0x00`           |

---

## Modes

| ID     | Dec | Name                      |
| ------ | --- | ------------------------- |
| `0x00` | 0   | Disable                   |
| `0x01` | 1   | Direct Control            |
| `0x02` | 2   | Solid Color               |
| `0x03` | 3   | Alphas Mods               |
| `0x04` | 4   | Gradient Up Down          |
| `0x05` | 5   | Gradient Left Right       |
| `0x06` | 6   | Breathing                 |
| `0x07` | 7   | Band Sat                  |
| `0x08` | 8   | Band Val                  |
| `0x09` | 9   | Band Pinwheel Sat         |
| `0x0A` | 10  | Band Pinwheel Val         |
| `0x0B` | 11  | Band Spiral Sat           |
| `0x0C` | 12  | Band Spiral Val           |
| `0x0D` | 13  | Cycle All                 |
| `0x0E` | 14  | Cycle Left Right          |
| `0x0F` | 15  | Cycle Up Down             |
| `0x10` | 16  | Rainbow Moving Chevron    |
| `0x11` | 17  | Cycle Out In              |
| `0x12` | 18  | Cycle Out In Dual         |
| `0x13` | 19  | Cycle Pinwheel            |
| `0x14` | 20  | Cycle Spiral              |
| `0x15` | 21  | Dual Beacon               |
| `0x16` | 22  | Rainbow Beacon            |
| `0x17` | 23  | Rainbow Pinwheels         |
| `0x18` | 24  | Raindrops                 |
| `0x19` | 25  | Jellybean Raindrops       |
| `0x1A` | 26  | Hue Breathing             |
| `0x1B` | 27  | Hue Pendulum              |
| `0x1C` | 28  | Hue Wave                  |
| `0x1D` | 29  | Typing Heatmap            |
| `0x1E` | 30  | Digital Rain              |
| `0x1F` | 31  | Solid Reactive Simple     |
| `0x20` | 32  | Solid Reactive            |
| `0x21` | 33  | Solid Reactive Wide       |
| `0x22` | 34  | Solid Reactive Multiwide  |
| `0x23` | 35  | Solid Reactive Cross      |
| `0x24` | 36  | Solid Reactive Multicross |
| `0x25` | 37  | Solid Reactive Nexus      |
| `0x26` | 38  | Solid Reactive Multinexus |
| `0x27` | 39  | Splash                    |
| `0x28` | 40  | Multisplash               |
| `0x29` | 41  | Solid Splash              |
| `0x2A` | 42  | Solid Multisplash         |
| `0x2B` | 43  | Pixel Rain                |
| `0x2C` | 44  | Pixel Fractal             |

---

## Captured Evidence

| Input                         | Mode `[2]` | Speed `[4]` | Hue `[5]` | Sat `[6]` | Bri `[7]` |
| ----------------------------- | ---------- | ----------- | --------- | --------- | --------- |
| Solid red,   br=100%, spd=max | `0x02`     | `0xFF`      | `0x00`    | `0xFF`    | `0x64`    |
| Solid green, br=100%, spd=max | `0x02`     | `0xFF`      | `0x55`    | `0xFF`    | `0x64`    |
| Solid blue,  br=100%, spd=max | `0x02`     | `0xFF`      | `0xAA`    | `0xFF`    | `0x64`    |
| Solid white, br=100%, spd=max | `0x02`     | `0xFF`      | `0x00`    | `0x00`    | `0x64`    |
| Solid white, br=0%,   spd=max | `0x02`     | `0xFF`      | `0x00`    | `0x00`    | `0x00`    |
| Disable                       | `0x00`     | `0xFF`      | `0x00`    | `0x00`    | `0x64`    |
| Pixel Fractal, white, br=100% | `0x2C`     | `0xFF`      | `0x00`    | `0x00`    | `0x64`    |
