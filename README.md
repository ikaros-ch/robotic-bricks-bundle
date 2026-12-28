# Robotic Bricks Bundle

155 custom parts for building micro:bit robots in [BrickCraft](https://github.com/ikaros-ch/brickcraft) and [BrickLink Studio](https://www.bricklink.com/v3/studio/download.page) (Stud.io): ELECFREAKS boards, robots, motors, sensors, Octopus modules, cables and a few kit pieces, and the Adafruit CLUE, with palettes of what is in five ELECFREAKS kits.

**[Download robotic-bricks.brick](https://github.com/ikaros-ch/robotic-bricks-bundle/releases/latest/download/robotic-bricks.brick)** (37 MB)

## Install in BrickCraft

This needs BrickCraft 6.0.0 or later. If yours is older, use *Help > Check for Updates* first, or download it from [BrickCraft's releases](https://github.com/ikaros-ch/brickcraft/releases).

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

In Stud.io 2.26.11 on Windows, a model with all 153 parts, saved by BrickCraft 6.0.0, opens without errors. Save models for Stud.io with BrickCraft 6.0.0 or newer: older versions write the screws, screw holes, washer and nut into an `.io` in a way that Stud.io can't read, so they have no connections there.

## Palettes

Nine palettes to choose from the dropdown above the parts, in BrickCraft and in Stud.io. The kits' parts are in their colours, with how many of each there are.

| Palette | What is in it |
|---|---|
| PlanetX Sensors | 44 sensors, cameras, buttons, lights, displays and other modules, with their RJ11 cables and the M3 screw and washer |
| Octopus Sensors | 73 sensors, buttons, lights, displays and other modules, with their 3-pin and 4-pin cables and the M3 screw and washer |
| ELECFREAKS Boards | Nezha V1, Nezha Pro (V2) and Wukong, the robots Cutebot, Cutebot Pro and TPBot, and the motors, servos and cables that go with them |
| Microcontrollers | BBC micro:bit and Adafruit CLUE |
| ELECFREAKS Nezha 48 in 1 Inventor's Kit | 84 kinds of piece |
| ELECFREAKS Nezha Inventor's Kit V2 | 86 kinds of piece |
| ELECFREAKS Nezha Pro Space Science Kit | 80 kinds of piece |
| ELECFREAKS TPBot Science and Technology Pack | 34 kinds of piece |
| ELECFREAKS Wukong 32 in 1 Wonder Building Kit | 84 kinds of piece |

If you already have a palette with one of these names, BrickCraft shows yours. Until version 1.5.2 the first four were two: *ELECFREAKS Electronics* and *ELECFREAKS Octopus*.

## Robots that drive

In BrickCraft 7.0.0 or newer, TPBot, Cutebot and Cutebot Pro drive in *Play*, with a motor on each side. Their speed is from ELECFREAKS' program and wiki, and so is the strength of the Cutebot Pro's motors (version 2); that of the other two is a guess. From BrickCraft 7.6.3 on, the Geekservos and the Nezha Pro Smart Motor have the speed and strength that their makers and sellers give; older versions use the same rough numbers for all of them.

The boards, motors and sensors weigh in *Play* what ELECFREAKS' wiki, Pimoroni, Keyestudio and Adafruit say. Where nobody gives a weight, it is that of a module with the same housing, or a guess by size.

In BrickCraft 7.4.0 or newer, *Play* and *Movement* have a *Realistic* switch. With it, the Nezha, Wukong, Cutebot and TPBot boards only run with a micro:bit or CLUE in their slot, and what hangs on them needs a cable.

## Cables and sockets

In BrickCraft, *Flexible* gets seven cables: RJ11, servo, motor, 3-pin, 4-pin (I2C), RJ11 to 3-pin and RJ11 to 4-pin. *RJ11 to 3-pin* runs from a sensor's RJ11 socket to a 3-pin port. *RJ11 to 4-pin* runs from a sensor's RJ11 socket to a board's four I2C pins (G, 3V, 19, 20), like the cable that comes with ELECFREAKS' AI Lens. Choose one, click the mark on a module, then the mark on the board. The cable has its plugs and bends again when you move a part. The micro:bit and the Adafruit CLUE push into the slot of the Nezha Expansion Board V1, Nezha Pro Breakout Board, Wukong, Cutebot, Cutebot Pro and TPBot, and the OLED display's pins into the I2C header of the Wukong, the Cutebot and the Cutebot Pro. The Cutebot Ultrasonic Sensor fits only the Cutebot and the Cutebot Pro, in the front row of their double socket.

A screw's shaft is a bar and every screw hole a clip, so the M3×10 and M4 screws snap into the screw holes of the modules, into the washer and the nut, and into LEGO pin holes. On parts that have pin holes too (the RJ11 sensors, Cutebot Pro and the Nezha Pro Breakout Board), the screw holes work in BrickCraft only. Clips and bars have no size there, so a screw also snaps into a hole that is too small for the real one.

In Stud.io most parts snap together by their pins, holes, clips and bars (screw snapping is not tested there). Place these by hand, as they have no connection data there: the micro:bit, the Adafruit CLUE, TPBot, the Cutebot and its ultrasonic sensor, the Octopus Christmas Tree LED, EL Driver, OLED Display, Rainbow LED Strip, RFID Sensor, Snowflake Buzzer, Water Pump and Wind Speed Sensor, the cables, maps and stickers, the screwdriver and the pin puller. The cables are straight and rigid.

## Lights

In BrickCraft, the lights of the Nezha V1 and Nezha Pro boards, the Cutebot (headlights, the two LEDs under its wings and the two line sensor lights), Cutebot Pro (headlights, the four small lights in front and the two rainbow LEDs under the board), the LED modules, the LED ring and the OLED screen can be switched one by one: select the part and tick them under *Lights* at the side, each in its own colour and brightness. The LEDs of the BBC micro:bit, the Wukong (its four rainbow LEDs and the eight blue lights under the board), TPBot (the eleven lights in its visor and the power light behind), the 4-Digit 7-Segment Display and the 8×16 LED Matrix are shown as a picture there: choose a colour and draw on it. The micro:bit's picture also has its microphone light and, from the back of the board, the power and USB lights.

The Adafruit CLUE has four: its screen, the two white LEDs beside the light sensor (one switch for both, as on the board), and on its back the NeoPixel and the red LED.

## My bundles

| Bundle | What is in it | Get it |
|---|---|---|
| Robotic bricks | 155 parts for micro:bit robots, with their RJ11, 3-pin, I2C, RJ11 to 3-pin, RJ11 to 4-pin, servo and motor cables, their lights, and 9 palettes | [Download](https://github.com/ikaros-ch/robotic-bricks-bundle/releases/latest/download/robotic-bricks.brick) |

A `.brick` file is a zip. This one holds the files of this repository: `parts`, `connectivity`, `collider` and `palettes` for both programs, and `bundle.json`, `part-extras.txt` and `flexible` with the names, sockets, lights and cables for BrickCraft.

## Boards, robots, motors and sensors

50 files that came without an author or a licence. They look like ELECFREAKS' own models of their products. Most of their connection files (pins and holes) are rewritten here in the format that Stud.io reads from its custom parts folder; the connections are the same. The Nezha Expansion Board V1's connections, and the collision boxes of both Nezha boards, are new.

| Part | Name in Stud.io | File |
|---|---|---|
| 4-Channel Line-Tracking Sensor | 四路巡线 | `mbbb97f15_2022429_102206` |
| 4-Digit 7-Segment Display | 7段4位数码管 | `mbbb97f15_2022721_045623` |
| AI Camera | AI摄像头 | `mbbb97f15_2022421_065204` |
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

26 parts made with BrickCraft. The servos, the DC motor and Cutebot Pro with Ports are changed copies of models from the table above. The Cutebot and its ultrasonic sensor are drawn from the pictures and sizes in ELECFREAKS' wiki; their heights are partly worked out from the photo. The bodies and boards of TPBot and both Cutebot Pros are ELECFREAKS' own models; their wheels, lights and small details are redrawn from photos and the wiki, in the real colours.

| Part | Name in Stud.io | File |
|---|---|---|
| 3-Pin Cable | 3-Pin Cable | `bc-flex-3pin-cable` |
| 4-Pin I2C Cable | 4-Pin I2C Cable | `bc-flex-4pin-cable` |
| Cross Screwdriver | Cross Screwdriver | `kit-screwdriver` |
| Cutebot | Cutebot | `cutebot` |
| Cutebot Ultrasonic Sensor | Cutebot Ultrasonic Sensor | `cutebot-sonar` |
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
| Washer M3 | Washer M3 | `kit-washer` |

## Octopus modules

69 more modules of ELECFREAKS' Octopus series, drawn for BrickCraft from the pictures and size drawings in ELECFREAKS' wiki (the line-following, water level, OLED and Sonar:bit modules are in the table above). Outlines, screw holes and plug sockets follow the drawings; what stands on the board is simplified, and modules that the wiki shows only in a photo are approximate. The 3-pin and 4-pin cables plug into them, except into these nine, which have no such socket: Christmas Tree LED, Color Sensor, MAX6675 Thermocouple, Rainbow LED Strip, Segment Display, Snowflake Buzzer, Solar Power Module, Water Pump and Wind Speed Sensor. Their 3.2 mm screw holes take no LEGO pin: an M3×10 screw goes through a washer and a LEGO beam's pin hole into the module.

| Part | Name in Stud.io | File |
|---|---|---|
| Octopus 8x16 Matrix | Octopus 8x16 Matrix | `octopus-matrix-8x16` |
| Octopus Active Buzzer | Octopus Active Buzzer | `octopus-active-buzzer` |
| Octopus Adjustable Photocell | Octopus Adjustable Photocell | `octopus-adjustable-photocell` |
| Octopus ADKeypad | Octopus ADKeypad | `octopus-adkeypad` |
| Octopus BME280 Sensor | Octopus BME280 Sensor | `octopus-bme280` |
| Octopus Capacitive Soil Sensor | Octopus Capacitive Soil Sensor | `octopus-capacitive-soil` |
| Octopus Christmas Tree LED | Octopus Christmas Tree LED | `octopus-christmas-tree` |
| Octopus CO2 Gas Sensor | Octopus CO2 Gas Sensor | `octopus-co2` |
| Octopus Color Sensor | Octopus Color Sensor | `octopus-color-sensor` |
| Octopus Crash Sensor | Octopus Crash Sensor | `octopus-crash-sensor` |
| Octopus DS18B20 Temperature | Octopus DS18B20 Temperature | `octopus-ds18b20` |
| Octopus Dust Sensor | Octopus Dust Sensor | `octopus-dust-sensor` |
| Octopus EL Driver | Octopus EL Driver | `octopus-el-driver` |
| Octopus Fan Motor | Octopus Fan Motor | `octopus-fan-motor` |
| Octopus Flame Sensor | Octopus Flame Sensor | `octopus-flame` |
| Octopus Gesture Sensor | Octopus Gesture Sensor | `octopus-gesture-sensor` |
| Octopus Hunt Sensor | Octopus Hunt Sensor | `octopus-hunt` |
| Octopus IR Receiver | Octopus IR Receiver | `octopus-ir-receiver` |
| Octopus Joystick | Octopus Joystick | `octopus-joystick` |
| Octopus Laser | Octopus Laser | `octopus-laser` |
| Octopus LED Blue | Octopus LED Blue | `octopus-led-blue` |
| Octopus LED Green | Octopus LED Green | `octopus-led-green` |
| Octopus LED Red | Octopus LED Red | `octopus-led-red` |
| Octopus LED White | Octopus LED White | `octopus-led-white` |
| Octopus LED Yellow | Octopus LED Yellow | `octopus-led-yellow` |
| Octopus Light Sensor | Octopus Light Sensor | `octopus-light-sensor` |
| Octopus Magnetic Switch | Octopus Magnetic Switch | `octopus-magnetic-switch` |
| Octopus MAX6675 Thermocouple | Octopus MAX6675 Thermocouple | `octopus-max6675` |
| Octopus MP3 Module | Octopus MP3 Module | `octopus-mp3` |
| Octopus MQ2 Gas Sensor | Octopus MQ2 Gas Sensor | `octopus-mq2` |
| Octopus MQ3 Gas Sensor | Octopus MQ3 Gas Sensor | `octopus-mq3` |
| Octopus MQ5 Gas Sensor | Octopus MQ5 Gas Sensor | `octopus-mq5` |
| Octopus Noise Sensor | Octopus Noise Sensor | `octopus-noise-sensor` |
| Octopus Passive Buzzer | Octopus Passive Buzzer | `octopus-passive-buzzer` |
| Octopus pH Sensor | Octopus pH Sensor | `octopus-ph-sensor` |
| Octopus Photo Interrupter | Octopus Photo Interrupter | `octopus-photo-interrupter` |
| Octopus Photocell | Octopus Photocell | `octopus-photocell` |
| Octopus PIR Sensor | Octopus PIR Sensor | `octopus-pir` |
| Octopus PM2.5 Sensor | Octopus PM2.5 Sensor | `octopus-pm25` |
| Octopus Push Button | Octopus Push Button | `octopus-push-button` |
| Octopus Push Lock Switch | Octopus Push Lock Switch | `octopus-push-lock-switch` |
| Octopus Rain and Steam Sensor | Octopus Rain and Steam Sensor | `octopus-rain-steam` |
| Octopus Rainbow LED | Octopus Rainbow LED | `octopus-rainbow-led` |
| Octopus Rainbow LED Strip | Octopus Rainbow LED Strip | `octopus-led-strip` |
| Octopus Real-time Clock | Octopus Real-time Clock | `octopus-rtc` |
| Octopus Relay 3V | Octopus Relay 3V | `octopus-relay-3v` |
| Octopus Relay 5V | Octopus Relay 5V | `octopus-relay-5v` |
| Octopus RFID Sensor | Octopus RFID Sensor | `octopus-rfid` |
| Octopus Rotation Knob | Octopus Rotation Knob | `octopus-rotation-knob` |
| Octopus Rotation Trimmer | Octopus Rotation Trimmer | `octopus-rotation-trimmer` |
| Octopus Segment Display | Octopus Segment Display | `octopus-segment-display` |
| Octopus Slider Potentiometer | Octopus Slider Potentiometer | `octopus-slider-potentiometer` |
| Octopus Snowflake Buzzer | Octopus Snowflake Buzzer | `octopus-snowflake-buzzer` |
| Octopus Soil Moisture Sensor | Octopus Soil Moisture Sensor | `octopus-soil-moisture` |
| Octopus Solar Power Module | Octopus Solar Power Module | `octopus-solar-power` |
| Octopus Sound Sensor | Octopus Sound Sensor | `octopus-sound` |
| Octopus Speech Recognition | Octopus Speech Recognition | `octopus-speech-recognition` |
| Octopus Temperature and Humidity | Octopus Temperature and Humidity | `octopus-temperature-humidity` |
| Octopus TFT Display | Octopus TFT Display | `octopus-tft-display` |
| Octopus Tilt Sensor | Octopus Tilt Sensor | `octopus-tilt` |
| Octopus TMP36 Temperature | Octopus TMP36 Temperature | `octopus-tmp36` |
| Octopus Touch Pad | Octopus Touch Pad | `octopus-touch-pad` |
| Octopus UV Sensor | Octopus UV Sensor | `octopus-uv-sensor` |
| Octopus Vibration Motor | Octopus Vibration Motor | `octopus-vibration-motor` |
| Octopus Vibration Sensor | Octopus Vibration Sensor | `octopus-vibration-sensor` |
| Octopus Voltage Divider | Octopus Voltage Divider | `octopus-voltage-divider` |
| Octopus Water Pump | Octopus Water Pump | `octopus-water-pump` |
| Octopus Waterproof Temperature | Octopus Waterproof Temperature | `octopus-waterproof-temperature` |
| Octopus Wind Speed Sensor | Octopus Wind Speed Sensor | `octopus-wind-speed` |

## Newer PlanetX modules

Eight more PlanetX modules, made for BrickCraft the same way. All but the AI Lens Pro sit on the board and ends of the models above. The Air Pump has no picture in the wiki, so its pump is a guess. The AI Lens Pro stands on a tab with three pin holes. The wiki's Smart Brick Motor is the Nezha Pro Smart Motor listed above.

| Part | Name in Stud.io | File |
|---|---|---|
| AI Lens Pro | AI Lens Pro | `planetx-ai-lens-pro` |
| Air Pump | Air Pump | `planetx-air-pump` |
| CO2 Sensor | CO2 Sensor | `planetx-co2` |
| DS18B20 Temperature Sensor | DS18B20 Temperature Sensor | `planetx-ds18b20` |
| LED Module (blue) | LED Module (blue) | `planetx-led-blue` |
| MQ3 Gas Sensor | MQ3 Gas Sensor | `planetx-mq3` |
| MQ5 Gas Sensor | MQ5 Gas Sensor | `planetx-mq5` |
| RTC Clock Module | RTC Clock Module | `planetx-rtc` |

## Wukong Expansion Board

Redrawn for this bundle from photos of a newer board, without the buzzer switch of the first version. The LEGO base takes the colour you give the part; the board always stays bluish white and everything on it keeps its own colour. The base, pins and connectors are from ELECFREAKS' own model. The base's four corner holes hold the board's screws, so no pin goes in there.

## BBC micro:bit

The micro:bit V2 (V2.21), drawn for this bundle from photos of the board: the front with its buttons, logo and LEDs, and the back with the speaker, chips, antenna, connectors and print. The triangles in the corner and next to the A and B buttons take the colour you give the part, as real boards come in several; everything else keeps its own colour.

| Part | Name in Stud.io | File |
|---|---|---|
| BBC micro:bit | microbit | `mab683cca_20211022_103853` |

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
