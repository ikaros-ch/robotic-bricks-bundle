# Robotic Bricks Bundle

75 custom parts for building micro:bit robots in [BrickCraft](https://github.com/ikaros-ch/brickcraft) and [BrickLink Studio](https://www.bricklink.com/v3/studio/download.page) (Stud.io): ELECFREAKS boards, robots, motors, sensors, cables and a few kit pieces, and the Adafruit CLUE, with palettes of what is in five ELECFREAKS kits.

**[Download robotic-bricks.brick](https://github.com/ikaros-ch/robotic-bricks-bundle/releases/latest/download/robotic-bricks.brick)** (35 MB)

## Install in BrickCraft

This needs BrickCraft 5.4.0 or later. If yours is older, use *Help > Check for Updates* first, or download it from [BrickCraft's releases](https://github.com/ikaros-ch/brickcraft/releases).

1. Download `robotic-bricks.brick` and double-click it, or drop it on BrickCraft's window. You can also install it from the list in *File > Import > Bundles of parts (.brick)…*.
2. The parts are in the palette under *Custom*, the cables in *Flexible*, and the [palettes](#palettes) in the dropdown above the parts.

*Remove* in the same Bundles window takes everything away again. Stud.io has the parts too after a restart, as both programs read the same folder.

In BrickCraft 5.2.0 and earlier, copy the folders as described for Stud.io. Versions 5.1.1 and 5.2.0 have the RJ11, servo and motor cables built in, but not the micro:bit slots, 3-pin and 4-pin cables.

## Install in Stud.io only

1. Close Stud.io.
2. Download this repository (**Code > Download ZIP**) and unpack it.
3. Copy the folders `parts`, `connectivity` and `collider` into Stud.io's custom parts folder. Make the folder if it isn't there:
   - Windows: `%LOCALAPPDATA%\Stud.io\CustomParts`
   - Mac: `~/.local/share/Stud.io/CustomParts` (a hidden folder; not tested)
4. For the palettes, copy the files in `palettes` into Stud.io's folder for them, on Windows `%LOCALAPPDATA%\Stud.io\Buckets\Folders`.
5. Open Stud.io and search for a part by its name in the tables below, or choose a palette.

In Stud.io 2.26.11 on Windows, models with these parts open without errors (the Adafruit CLUE and the two RJ11 adapter cables are not tested there yet).

## Palettes

Six palettes to choose from the dropdown above the parts, in BrickCraft and in Stud.io. The kits' parts are in their colours, with how many of each there are.

| Palette | What is in it |
|---|---|
| ELECFREAKS Electronics | 57 boards, robots, motors, sensors and cables |
| ELECFREAKS Nezha 48 in 1 Inventor's Kit | 84 kinds of piece |
| ELECFREAKS Nezha Inventor's Kit V2 | 86 kinds of piece |
| ELECFREAKS Nezha Pro Space Science Kit | 80 kinds of piece |
| ELECFREAKS TPBot Science and Technology Pack | 34 kinds of piece |
| ELECFREAKS Wukong 32 in 1 Wonder Building Kit | 84 kinds of piece |

If you already have a palette with one of these names, BrickCraft shows yours.

## Cables and sockets

In BrickCraft, *Flexible* gets seven cables: RJ11, servo, motor, 3-pin, 4-pin (I2C), RJ11 to 3-pin and RJ11 to 4-pin. *RJ11 to 3-pin* runs from a sensor's RJ11 socket to a 3-pin port. *RJ11 to 4-pin* runs from a sensor's RJ11 socket to a board's four I2C pins (G, 3V, 19, 20), like the cable that comes with ELECFREAKS' AI Lens. Choose one, click the mark on a module, then the mark on the board. The cable has its plugs and bends again when you move a part. The micro:bit and the Adafruit CLUE push into the slot of the Nezha Expansion Board V1, Nezha Pro Breakout Board, Wukong, Cutebot Pro and TPBot, and the OLED display's pins into the I2C header of the Wukong and the Cutebot Pro.

In Stud.io most parts snap together by their pins and holes. Place these by hand, as they have no connection data there: the micro:bit, the Adafruit CLUE, TPBot, the Octopus OLED Display, the cables, maps and stickers, the screws and nut, the screwdriver and the pin puller. The cables are straight and rigid.

## Lights

In BrickCraft, the lights of the Nezha V1, Nezha Pro and Wukong boards, the LED modules, the LED ring and the OLED screen can be switched one by one: select the part and tick them under *Lights* at the side, each in its own colour and brightness. The LEDs of the BBC micro:bit, the 4-Digit 7-Segment Display and the 8×16 LED Matrix are shown as a picture there: choose a colour and draw on it.

The Adafruit CLUE has four: its screen, the two white LEDs beside the light sensor (one switch for both, as on the board), and on its back the NeoPixel and the red LED.

## My bundles

| Bundle | What is in it | Get it |
|---|---|---|
| Robotic bricks | 75 parts for micro:bit robots, with their RJ11, 3-pin, I2C, RJ11 to 3-pin, RJ11 to 4-pin, servo and motor cables, their lights, and 6 palettes | [Download](https://github.com/ikaros-ch/robotic-bricks-bundle/releases/latest/download/robotic-bricks.brick) |

A `.brick` file is a zip. This one holds the files of this repository: `parts`, `connectivity`, `collider` and `palettes` for both programs, and `bundle.json`, `part-extras.txt` and `flexible` with the names, sockets, lights and cables for BrickCraft.

## Boards, robots, motors and sensors

51 files that came without an author or a licence. They look like ELECFREAKS' own models of their products. Most of their connection files (pins and holes) are rewritten here in the format that Stud.io reads from its custom parts folder; the connections are the same. The Nezha Expansion Board V1's connections, and the collision boxes of both Nezha boards, are new.

| Part | Name in Stud.io | File |
|---|---|---|
| 4-Channel Line-Tracking Sensor | 四路巡线 | `mbbb97f15_2022429_102206` |
| 4-Digit 7-Segment Display | 7段4位数码管 | `mbbb97f15_2022721_045623` |
| AI Camera | AI摄像头 | `mbbb97f15_2022421_065204` |
| BBC micro:bit | microbit | `mab683cca_20211022_103853` |
| BME280 Environment Sensor | BME280 | `bme280` |
| Button Module | 按钮 | `mab683cca_20211019_085740` |
| Colour Sensor | 颜色识别传感器 | `m74022ba7_202559_030054` |
| Crash Sensor | 碰撞传感器 | `mab683cca_20211019_075848` |
| Cutebot Pro | Cutebot Pro | `m74022ba7_20231226_093942` |
| DHT11 Temperature and Humidity Sensor | DHT11 | `mab683cca_20211019_090316` |
| Dust Sensor | 灰尘传感器 | `mbbb97f15_2022119_065438` |
| Electromagnet | 电磁铁 | `m74022ba7_20241219_062602` |
| Fan Module | 风扇 | `mab683cca_20211019_091024` |
| Gesture Sensor | 手势识别 | `mab683cca_20211021_064122` |
| LED Module (green) | LED-绿 | `mab683cca_20211019_080822` |
| LED Module (red) | LED-红 | `mab683cca_20211019_094708` |
| LED Module (yellow) | LED-黄 | `mab683cca_20211019_073750` |
| LED Ring | 灯环 | `mab683cca_20211019_081911` |
| Light Sensor | 光线 | `mab683cca_20211019_083559` |
| Line-Tracking Sensor | 巡线传感器 | `mab683cca_20211019_080303` |
| M3×10 Screw | M3×10螺丝 | `m74022ba7_20231225_063515` |
| MQ2 Gas Sensor | MQ2 | `m74022ba7_202559_021937` |
| Nezha Expansion Board V1 | 哪吒扩展板V1 | `mab683cca_20211016_113542` |
| Nezha Pro Breakout Board (V2) | UntitledModel | `me67ba613_2024627_030005` |
| Nezha Pro Smart Motor | Untitled Model | `me67ba613_2024626_090145` |
| Noise Sensor | 噪音 | `mab683cca_20211019_083344` |
| OLED Display | OLED | `mab683cca_20211019_090036` |
| Pin with 3 Holes | 三孔两头销 | `mbbb97f15_2023131_040733` |
| PIR Motion Sensor | 人体红外 | `mab683cca_20211019_082829` |
| Planet Series 8×16 LED Matrix | 行星系列传感器8×16点阵屏 | `mbbb97f15_2022929_111254` |
| Planet Series Laser Module | 行星系列传感器激光头 | `mbbb97f15_2022929_103139` |
| Planet Series MP3 Module | 行星系列传感器MP3 | `mbbb97f15_2022929_103734` |
| PM2.5 Sensor | PM2.5 | `mdf390ccd_20221121_021140` |
| Potentiometer | 电位器 | `mab683cca_20211019_060723` |
| PS2 Receiver | PS2 | `m74022ba7_20241219_061457` |
| RFID Module | RFID | `mbbb97f15_20221112_042924` |
| Right-Angle Beam 2×3 | 2X3直角梁 | `mbbb97f15_202324_053230` |
| Servo | 单个舵机模型 | `mab683cca_2021910_041354` |
| Soil Moisture Sensor | 土壤 | `mab683cca_20211019_083750` |
| Steering Beam 13 Holes | 13孔转向梁 | `m74022ba7_20241125_104304` |
| Steering Beam 5 Holes | 5孔转向梁 | `mbbb97f15_2023131_093246` |
| Steering Beam 9 Holes | 9孔转向梁 | `m74022ba7_20241125_033054` |
| TPBot | TPBOT | `m74022ba7_2023411_063952` |
| U-Shaped Beam | U型梁 | `mbbb97f15_2023131_065248` |
| Ultrasonic Sensor | 超声波传感器 | `m74022ba7_20231228_120224` |
| Ultrasonic Sensor | 超声波 | `mab683cca_20211019_074636` |
| UV Sensor | 紫外线传感器 | `mbbb97f15_20221025_054703` |
| Voice Recognition Module | 语音识别模块 | `mbbb97f15_2022922_044957` |
| Water Level Sensor | 水位传感器 | `mab683cca_20211019_084558` |
| Wi-Fi Module | WIFI模块 | `m74022ba7_202559_113240` |
| Wukong Expansion Board | wukong~2 | `m637a72ab_202199_032235` |

## Added for BrickCraft

23 parts made with BrickCraft. The servos, the DC motor and Cutebot Pro with Ports are changed copies of models from the table above.

| Part | Name in Stud.io | File |
|---|---|---|
| 3-Pin Cable | 3-Pin Cable | `bc-flex-3pin-cable` |
| 4-Pin I2C Cable | 4-Pin I2C Cable | `bc-flex-4pin-cable` |
| Cross Screwdriver | Cross Screwdriver | `kit-screwdriver` |
| Cutebot Pro with Ports | Cutebot Pro with Ports | `cutebot-pro-ports` |
| DC Motor Cable | DC Motor Cable | `bc-flex-motor-cable` |
| Geekservo Continuous Servo, Green | Geekservo Continuous Servo, Green | `geekservo-continuous-green` |
| Line Tracking Map | Line Tracking Map | `nezha-line-map` |
| Nezha DC Motor | Nezha DC Motor | `nezha-dc-motor` |
| Nezha Servo | Nezha Servo | `nezha-servo` |
| Nut M4 | Nut M4 | `kit-nut` |
| Octopus Line-Following Sensor | Octopus Line-Following Sensor | `octopus-line-sensor` |
| Octopus OLED Display | Octopus OLED Display | `octopus-oled` |
| Octopus Water Level Sensor | Octopus Water Level Sensor | `octopus-water-sensor` |
| Pin Puller | Pin Puller | `kit-pin-puller` |
| RJ11 Cable | RJ11 Cable | `bc-flex-rj11-cable` |
| RJ11 Cable 40 cm | RJ11 Cable 40 cm | `bc-flex-rj11-cable-400` |
| RJ11 to 3-Pin Cable | RJ11 to 3-Pin Cable | `bc-flex-gvs-rj11-cable` |
| RJ11 to 4-Pin Cable | RJ11 to 4-Pin Cable | `bc-flex-i2c-rj11-cable` |
| Screw M4 x 16 Countersunk Cross Head | Screw M4 x 16 Countersunk Cross Head | `kit-screw` |
| Servo Cable | Servo Cable | `bc-flex-servo-cable` |
| Sonar:bit Ultrasonic Sensor | Sonar:bit Ultrasonic Sensor | `octopus-sonar-bit` |
| Space Map | Space Map | `kit-space-map` |
| Space Stickers | Space Stickers | `kit-space-stickers` |

## Adafruit CLUE

A board with the micro:bit's shape and edge connector, and a colour screen.

| Part | Name in Stud.io | File |
|---|---|---|
| Adafruit CLUE | Adafruit CLUE | `adafruit-clue` |

This part is made from the 3D model ["Adafruit CLUE Board"](https://sketchfab.com/3d-models/adafruit-clue-board-0095d182e5ea4040a32f4887ea4798ba) by [TrevAllCaps (@trevBeat)](https://sketchfab.com/trevBeat) on Sketchfab, licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

Changes made to it: turned into an LDraw part (scaled, turned and moved), with LDraw's colours, the print on the board as two pictures, the status LED red as on the real board (it was green), and collision boxes, lights and the edge connector added.

The licence is for this part only. If you share the part, keep these credits with it; they are also at the top of its file.

## Credits

The ELECFREAKS product models and designs belong to [ELECFREAKS](https://www.elecfreaks.com). The [CLUE](https://www.adafruit.com/product/4500) is designed by Limor Fried/Ladyada for [Adafruit Industries](https://www.adafruit.com), and its [board design](https://github.com/adafruit/Adafruit-CLUE-PCB) is published under Creative Commons Attribution/Share-Alike; the 3D model of it is by [TrevAllCaps](https://sketchfab.com/trevBeat) (CC BY 4.0, [see above](#adafruit-clue)).

This is a fan-made bundle: it isn't made or endorsed by ELECFREAKS, Adafruit, TrevAllCaps, the LEGO Group, BrickLink or the Micro:bit Educational Foundation.
