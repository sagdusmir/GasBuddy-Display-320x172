# OW GasBuddy Display and Home Assistant integration


[![GitHub release](https://img.shields.io/github/v/release/sagdusmir/GasBuddy-Display-320x172?style=flat-square&logo=github&color=blue)](https://github.com/sagdusmir/GasBuddy-Display-320x172/releases/latest)
[![GitHub Release Date](https://img.shields.io/github/release-date/sagdusmir/GasBuddy-Display-320x172?style=flat-square&logo=github&color=blue)](https://github.com/sagdusmir/GasBuddy-Display-320x172/releases)
[![GitHub commit activity (branch)](https://img.shields.io/github/commit-activity/t/sagdusmir/GasBuddy-Display-320x172/main?style=flat-square&logo=github&color=blue)](https://github.com/sagdusmir/GasBuddy-Display-320x172/commits/main/)
![GitHub license](https://img.shields.io/github/license/sagdusmir/GasBuddy-Display-320x172?style=flat-square&logo=gnu&color=green)
[![Scale make](https://img.shields.io/badge/Scale-OW_GasBuddy-critical)](https://www.grillsportverein.de/forum/threads/otto-wilde-g32-smarthome.369079/page-999)
[![HA support](https://img.shields.io/badge/Home_Assistant-recommended-informational?style=flat-square&logo=home-assistant&logoColor=white&color=orange)](https://home-assistant.io)

This repository is a variation of the hardware used for https://github.com/sagdusmir/G32-Grill-Display-320x172-BT, and lets you use a OW GasBuddy without connecting it to a G32 gas grill. In case you own a 2nd or 3rd GasBuddy or your G32 broke down on you, this is for you.

<br><img width="auto" alt="assembly 8" src="https://github.com/user-attachments/assets/63962193-de17-4f82-909c-10beb13fd26b" />

Focus: **mobile, cloud-independent, G32-independent** GasBuddy display — no cloud login, no Otto Wilde servers, no G32. Gas weight is read from the scale over UART. Direct connection between GasBuddy and this device is required for data communication and providing power.

<br>Bare device during testing:<br>

<img alt="Waiting for data" src="https://github.com/user-attachments/assets/111546de-728e-4d55-b2c9-2621366e3aa1" height="150">
<img alt="Weight (stable)" src="https://github.com/user-attachments/assets/7ce787bd-cf2a-4c44-9477-17e86403b273" height="150">
<img alt="Weight (with estimations)" src="https://github.com/user-attachments/assets/fba590d7-4069-487e-86dd-4b6b0c9427ca" height="150">
<img alt="Info Screen" src="https://github.com/user-attachments/assets/2e43ae65-6193-4e49-8d6d-b8ed81eb401d" height="150">
<img alt="Calibration Wizard 1" src="https://github.com/user-attachments/assets/0c6052d1-c81f-4c70-a572-ac35e10ca549" height="150">
<img alt="Calibration Wizard 2" src="https://github.com/user-attachments/assets/8fd18e69-6506-4639-9411-7b2b00718376" height="150">
<img alt="Calibration Wizard 3" src="https://github.com/user-attachments/assets/f715eefd-7fc7-4a90-8829-cfd422277bed" height="150">
<img alt="Calibration Wizard 4" src="https://github.com/user-attachments/assets/69bfee5c-aaab-481d-b894-ae7fac2a446c" height="150">
<img alt="Home Assistant device page: Controls, Sensors and Diagnostic" src="https://github.com/user-attachments/assets/c1edc575-086f-45c1-95d1-62cefc462ac5" height="150">
<br>
<br>

# Table of Contents

1. [Features](#features)
   - [Implemented functionality](#implemented-functionality)  
   - [Limitations](#limitations)
2. [Hardware](#hardware)
   - [BOM](#bom)
   - [Component Details](#component-details)
   - [Wiring and Assembly](#wiring-and-assembly)
      - [Wiring](#wiring)
      - [Assembly](#assembly)
3. [Uploading the software to the ESP](#uploading-the-software-to-the-esp)
4. [Troubleshooting](#troubleshooting)
5. [Acknowledgments](#acknowledgments)
6. [Disclaimer](#disclaimer)

## Features

### Implemented functionality

- **Gas level** monitoring (requires OW GasBuddy)
- **Gas consumption** is estimated and a resulting "time left" is given
- **Alarms** — visual indicator and optional buzzer for gas level and battery SOC. While either value is at or below its limit, the passive buzzer repeats the alert tone every 5 seconds. It stays quiet for the first 15 seconds after boot.
- Touchscreen configuration
  - tap the topmost status bar to get to the details screen
  - from the details screen you can launch the calibration wizard (which can be aborted at any step if you need to - nothing gets saved in that case)
  - the configuration wizard is fully functional using the device standalone (no Home Assistant required) and supports full and **used** gas bottles (gross weight needed for used bottles in the calibration process)
- Multiple **color schemes** (predefined + easy to add your own)
- **Connection & status icons** (WiFi, battery SOC, Warning)
- **Optional battery monitoring** the state of charge (SOC) of a connected battery can be displayed
- **Optional Home Assistant** connectivity that exposes most of the measurements and allows configuring some settings of the device that cannot be controlled using the UI on the device itself (min SOC level, min gas bottle level, color scheme, hide SOC, hide gas bottle level, screen powersave).

See [changelog.md](changelog.md).

### Limitations
* Volume level of the optional buzzer is a bit low.

### Missing
* good weather for identifying any bugs that might arise during use

## Hardware
### BOM

| Component                                    | Qty | Source                                   | Costs            |
|----------------------------------------------|-----|------------------------------------------|------------------|
| ESP32 Dev Board                              | 1   | Amazon, AliExpress                       |   ~15€ - 20€     |
| Connector to original GasBuddy               | 1   | Alibaba                                  |    ~2€ - arm+leg |
| Battery                                      | 1   | AliExpress                               |    ~8€ - 12€     |
| Power Switch with Reverse Voltage Protection | 1   | somewhere online                         |    ~5€ - 10€     |
| Step-Up/Step-Down Voltage Regulator          | 1   | somewhere online                         |    ~8€ - 10€     |
| USB 5V 2A Boost Converter + Charger circuit  | 1   | AliExpress                               |     ~2€ - 5€     |
| USB-C Connector                              | 1   | Amazon, eBay, AliExpress                 |       ~2€        |
| 2 pin Wire Connectors                        | n   | Amazon, eBay, AliExpress                 |       ~2€        |
| Diode                                        | 3   | eBay, somewhere online                   |       ~1€        |
| Screws	                                      | 4   | hardware store, eBay, Amazon, AliExpress |       ~1€        |
| Buzzer	                                      | 1	  | Amazon, eBay, AliExpress                 |       ~1€        |
| some wires (soft silicone wire recommended)  | n   | AliExpress, Amazon, eBay                 |       ~2€        |
| Kapton tape or electrical tape (optional)    | ?   | AliExpress, Amazon, eBay                 |       ~0€        |
| strain relief (optional)                     | 1   | a friend with a 3d printer               |    a beer        |
| custom shield PCB (optional)                 | 1   | somewhere online                         |      ~10€        |
| 4pin magnetic Pogo connector (optional)      | 1   | Aliexpress                               |       ~2€        |
| Case and Mount                               | 1   | a friend with a 3d printer               |    a beer        |
| zip ties (optional)                          | n   | your existing collection of zip ties     |       ~0€        |
| USB-C Connection Cable                       | 1   | your existing collection of cables       |       ~0€        |


### Component Details

* __ESP32 Dev Board__<br>
  You need a "__Waveshare ESP32-C6-Touch-LCD-1.47__". It is equipped with an ESP32-C6, WiFi, Bluetooth, a 320x172 Pixel 1.47" touchscreen, and everything you need. No additional memory card required. Attention: The non-touch version is a very different hardware.

* __Connector to original OW GasBuddy__<br>
  This is a "__LLT-M12-10004F3054__" (M12-4pin, female, UL2464 cable connector with thread lock) connector from LLT and might be hard to get. I found the manufacturer __Shenzhen Lilutong Electronic Technology Co., Ltd.__ on Alibaba. Feel free to <a href="https://www.sagdusmir.net" target="_blank"> contact me</a> in case you need one.
  <br>NOTE: I will stick to the colors used by OW. These connectors can be customised, and the colors might not match, or can be swapped in comparison to the OW connector.
  <br><img alt="LLT M12 4pin female connector" src="https://github.com/user-attachments/assets/49f237e8-048e-4d0e-814c-4695a358cc5c" width="200">

* __Battery__<br>
  A 3.7V LiPo/Li-Ion Battery (1 cell) will power the ESP32 Dev Board and the GasBuddy. Bigger is better and I went for 30000mAh. The GasBuddy alone consumes 145 mW of power.

* __Power Switch with Reverse Voltage Protection__<br>
  To minimize power draw, I am using a "Pololu Mini Pushbutton Power Switch, Reverse Voltage Protection, LV" (Pololu 2808) which should reduce power draw as much as possible. Unfortunately the module is a bit pricey.

* __Step-Up/Step-Down Voltage Regulator__<br>
  To provide power to the GasBuddy scale, I use a Pololu 5V Step-Up/Step-Down Voltage Regulator S7V8F5. This also has the required shutdown input to turn power off.

* __5V 2A Boost Converter + Charger circuit__<br>
  I recommend using a cheap board that has an auto power-save feature. The one that I ultimately decided on goes under the name "Type-C USB 5V 2A Boost Converter Step-Up Power Module Lithium Battery Charging Protection Board LED Display USB Charger". The boost portion is actually not used because I wanted to keep it simple and have the SOC measurement working without adding another voltage divider for the voltage at the battery.
  Adafruit PowerBoost 500C / 1000C modules seem to __NOT__ offer an automatic power-save feature, so this would completely drain the battery in a few days.
  <br><img alt="charger module" src="https://github.com/user-attachments/assets/db2495e7-48c3-438e-8649-f1bb896ee21a" width="200">


* __USB-C Connector__<br>
  To power the charger circuit it is very helpful to have a male USB-C plug breakout board to supply power. The solder pads / USB port on the backside of my PCB were only used for power output and I found no accessible pads to provide power directly to the charger circuit.
  <br><img alt="usb-c plug breakout board" src="https://github.com/user-attachments/assets/3e43f463-0009-4022-a160-d33692dad432" width="200">

* __2 pin Wire Connectors__<br>
  I used a few micro JST1.25 2pin connectors (male + female) to keep things modular. At least the battery should be easy to disconnect so you do not have to solder the wires while it is connected.

* __Diode__<br>
  Schottky Diodes with a low voltage drop of 0.3-0.4V (e.g. 1N5819) to direct power flow.

* __Screws__<br>
  The 3d models are designed for M2x20mm hex socket cap screw (allen).

* __Buzzer__<br>
  A __passive__ piezo buzzer.<br>Configured pins are GPIO5 and GPIO6. The buzzer should be rather small (e.g. 12085 with ⌀12mm x 8.5mm or similar). 

* __strain relief__<br>
  An easy to print 3d model (fdm) that is fixed into place by two zip ties after pressing the GasBuddy cable into the channel on the backside. This is fully optional but should protect the cable connection to the PCB of the digital scale. (ugly color for demonstration purposes only)
  <br><img alt="strain relief mounted" src="https://github.com/user-attachments/assets/45a32c2b-312b-459a-b7a1-faeead4ab57b" height="150"><br>

* __Custom PCB shield__<br>
  This greatly reduces the necessary wiring. The upcoming case will be tailored to the dev board with the custom PCB attached. Feel free to <a href="https://www.sagdusmir.net" target="_blank"> contact me</a> in case you need one of these.
  <br><img alt="custom pcb" src="https://github.com/user-attachments/assets/1a100f20-1545-4d6e-9d9b-ac46b06bbd68" height="150"><br>

* __4pin magnetic Pogo connector__<br>
   The datasheet (dimensions) of the connector I used can be found in this repository. It was called "2A DC magnetic Pogo-Pin-Connector 4-Pin". This adds an additional point of failure to the connection, but I do not plan to leave this device outside all the time and want to be able to bring it inside for charging. You can go without it - just leave it out and assemble the Mount with the wires sticking out at the top (and glue the mount to the case).

* __Case__<br>
   All necessary 3d models are included in this repository (*.step, *.3mf, and SolidCraft *.sc). Mainly this is the case assembly and a case mount. There are some options and you do not need to print every model in this repository. Some models require manual supports (the automatically generated supports are over the top and make things worse). The case assembly consists of 4 parts (main case, a Pogo connector bridge to hold it in place, a button plunger, and a Pololu holder that holds the Pololu 2808 in place). The case mount consists of two parts (inner insert and one of the shells for mounting).
  
### Wiring and Assembly

#### Wiring
<br>Wiring when using the usb-c port for delivering power (the most basic option):
<br><img alt="wiring sketch with powering via usb-c" src="https://github.com/user-attachments/assets/c3d30850-487e-4df9-ae1b-3df3aae1a287" width="200">
<br>Just connect the GasBuddy to the ESP32 Dev-Board (to be safe: add 1k resistors to the RX / TX connection). As always: the buzzer is optional.
<br>If you want to power this with a rechargeable battery, things get a bit more demanding and I came up with the following wiring suggestions...although there might be room for simplification.
<br>
<br>Wiring when using a rechargeable battery:
<br><img alt="wiring sketch" src="https://github.com/user-attachments/assets/ecc2deb0-5185-4ecb-a9db-9589be89d1c9" width="200">
<br>This is as complex as it gets but gives you the most freedom in arranging the components to your liking.
<br>
<br>Wiring when using a rechargeable battery with the optional custom PCB:
<br><img alt="wiring sketch with optional custom shield PCB" src="https://github.com/user-attachments/assets/6bf8a9df-1d9a-4cea-9d7a-1408c1f8dcba" width="200">
<br>This is essentially the same as without the PCB - but reduces the wiring by a lot.


#### Assembly

##### Wiring and Case
**I highly recommend the custom PCB** if you want to use the provided 3d models for the case. There is not too much space available. The following images should give you a rough idea:
<br>Check the case dimensions for the maximum depth of the Waveshare board with the attached PCB (having a removable connection - as you can see in this image - is very helpful for troubleshooting).
<br>Populate the PCB with the resistors, diodes, and the buzzer. I decided to use header pins to solder the Pololu S7V8F5 in place.
<br>There are different options for mounting the Pololu S7V8F5. Connect it either by wire, between the boards, or on top of the shield. Make sure to have the soldering pads match the pads on the shield - you can simply flip it to reverse the pad order if you need to.
<br>If you plan to include the Pogo connector: female connector on the device, male connector on the mount. When building multiple devices / mounts, it is always recommended to have them in the same orientation. In the images the red wire (+5V) is on the side towards the USB-C connector.
<br>If you got yourself one of those fancy LLT-M12 connector cables, you should verify the color coding and check if you need to take care of that. For my device I switched colors right after the LLC cable to have everywhere else match the colors at the connector on the GasBuddy PCB.
<br>Once wiring is done, you should make sure everything is working and tested successfully.
<br><img alt="PCB recommended" src="https://github.com/user-attachments/assets/1efc9c22-bafd-4ad0-babc-f0267b955a49" height="150">
<img alt="wiring with optional custom shield PCB closeup" src="https://github.com/user-attachments/assets/00399848-b081-4527-b3e2-581764d2572c" height="150" title="closeup of the Pololu S7V8F5 mounted between the dev board and the scale shield">
<img alt="wiring with optional custom shield pcb" src="https://github.com/user-attachments/assets/1f23ae11-e753-4404-919a-22e2f58d296e" height="150">
<img height="150" alt="testing before assembly" src="https://github.com/user-attachments/assets/45a91605-f1fe-4697-8c8e-04dfad7584bc" />

<br>The Pogo connector should be slid in from the front to the back until it clips in place. There is a 3d model "Pogo connector bridge" that should be used to secure the connector in place by pushing it down in front of the connector (the image of the black part). But this is a bit fiddly. Or you use glue after verifying the correct position. Make sure the connector sits flush with the case and is not tilted in any way (you can see my 1st try and the sloppy orientation: that did NOT work). Clean any existing support material at the top of the dovetail slot that might interfere a proper connection.
<br> <img  height="150" alt="assembly 2" src="https://github.com/user-attachments/assets/3e7ca747-9e26-4033-a89d-92c21ca5a04e" />
<img height="150" alt="pogo connector bridge installed" src="https://github.com/user-attachments/assets/1b17efde-a9f7-475b-af9f-63c30dbc2b49"/>
<img height="150" alt="assembly 2b" src="https://github.com/user-attachments/assets/d5e1d54a-37d4-422b-a784-b532334e08b2" />

<br>Once that is accomplished, the fun part begins. Slide the Pololu 2808 all the way down into the "Pololu holder" as seen in the image. Connect the battery and give it a final test.
<br><img height="150" alt="assembly 3" src="https://github.com/user-attachments/assets/57306264-cefe-46a7-9b6e-b641d524e252" />
<img height="150" alt="assembly 4" src="https://github.com/user-attachments/assets/500576b7-725e-428a-b26e-03d58397f17b" />
<img height="150" alt="assembly 4b" src="https://github.com/user-attachments/assets/a24beadf-6b6b-4619-8698-6abfdf07a3f2" />

<br>Make yourself familiar with how to slide the Pololu holder with the Pololu 2808 straight down the front of the display opening, parallel to the front of the main body of the case. Do not push it down - it is intended to stay in there. Remove it again (this is way easier without the battery in place). Now slide the battery down the case through the front of the display opening. Then push it back a bit to gain some space for the other components. Put the battery charger module between the front of the case and the battery. Push it down and below the button hole in the case. Carefully insert the button plunger from the inside and while keeping an eye on the button plunger, slide the Pololu holder down the front as you hopefully practiced before. If all looks good and the button plunger is still in place: push it down. The final position is shown in the images. The button should now be operational and power on/off the device.
<br><img height="150" alt="assembly 5" src="https://github.com/user-attachments/assets/a2be7caa-4ebe-4b9b-b6d9-8751c70d5b3c" />
<img height="150" alt="assembly 6" src="https://github.com/user-attachments/assets/72183e34-ea43-4acb-aba6-0b14e35b5896" />
<img height="150" alt="assembly 7" src="https://github.com/user-attachments/assets/1641120b-45a8-41fb-b8c2-eb8f8e13089b" />
<img height="150" alt="assembly 7b" src="https://github.com/user-attachments/assets/184b48a6-6077-4cad-be07-1d2528181b3d" />

<br>Last but not least: Power on the device (this will tell you when things go south) and install the display with the sandwiched PCB and secure it with screws from the back. Try not to pinch any wires.
<br><img height="150" alt="assembly 8" src="https://github.com/user-attachments/assets/63962193-de17-4f82-909c-10beb13fd26b" />
<img height="150" alt="complete" src="https://github.com/user-attachments/assets/c3daf6bc-ab00-4f7e-b5a5-7cb513f9ef57" />

##### Mount (different options)

<br>The provided 3d model for mounting consists of two parts. The shell (connection only or with hooks for the OW doors) and the insert. Check the mount insert for the available space and how long (short) the wires need to be. Beware of a different color coding of wires I mentioned earlier!
<br>You can bend the mount insert slightly while pushing the cable down the slot. If nothing sticks out (besides the mounting ears of the Pogo connector), you push this into the mount shell. It should click in place and it should stay in place if you tug on the cable. If not: check the 3d print if there is support material / debris somewhere left inside. Or use glue. :)
<br>And then the final test: does it make connection when the case is slid down onto the mount? If not: check alignment of connectors, check if connectors and surfaces are flush.
<br><img height="150" alt="mount - assembly" src="https://github.com/user-attachments/assets/16ce6e70-44c3-40e0-aaf1-029c17680d5b" />
<img height="150" alt="mount shell connection only" src="https://github.com/user-attachments/assets/f201940b-23fc-4324-a801-e221e8900121" />
<img height="150" alt="mount shell with hooks 0" src="https://github.com/user-attachments/assets/a915ff4d-0fc7-4e34-8e70-2a358a0a9cb7" />
<img height="150" alt="mount shell with hooks 1" src="https://github.com/user-attachments/assets/3c1c3494-e7af-41ce-8427-8fc4f1ea3717" />

<br>To simplify troubleshooting, there is an icon that indicates good / bad connection to the GasBuddy (looks like an "S"). It should turn green (depending on the selected color scheme) if communication with the GasBuddy was successful. 
<br><img height="150" alt="connection status icon" src="https://github.com/user-attachments/assets/b4a5bf1b-1518-4b1e-ae99-7ff21fef8aff" />

<br>You cen use the provided cable clip to guide the connection cable so it does not get pinched. It is designed to fit cables up to 6mm diameter and clips right into the inner door panels of the OW module doors.
<br><img height="150" alt="cable clip (OW door) preview" src="https://github.com/user-attachments/assets/a85cf2aa-cfb7-4a79-8b51-4c473446c1c7" />



##### Strain Relief for the GasBuddy connection

- I removed one of the original cable ties to be able to route the load cell cables without pinching them.
- seat the original connector of the connection cable and push the cable down the slot of the 3d printed part
- clip it into place and take care not to pinch any cables
- secure everything with two cable ties
<br>
<img height="150" alt="remove old cable tie" src="https://github.com/user-attachments/assets/edf6bd52-85de-42b5-a1a4-9d55fdabc47c" />
<img height="150" alt="push cable down the slot" src="https://github.com/user-attachments/assets/576f9bf4-6503-40e2-a516-eb7786be25fb" />
<img height="150" alt="clip it in place and do not pinch any cables" src="https://github.com/user-attachments/assets/ccba967a-aacc-42ac-87e8-6cb4588dc3e8" />
<img height="150" alt="secure with cable ties" src="https://github.com/user-attachments/assets/9cab551b-936e-43aa-8015-012ff5914031" />

## Uploading the software to the ESP

### Prebuilt firmware

Each [GitHub Release](https://github.com/sagdusmir/GasBuddy-Display-320x172/releases/latest) includes compiled images with placeholder WiFi, OTA, and Home Assistant values. The extra `.espbinpatch` suffix is the same firmware as a `.bin` — patch those secrets, then flash. Do not flash the download as-is.

| File | When to use |
|---|---|
| `*.factory.bin.espbinpatch` | First flash on a new or empty device (erases everything) |
| `*.ota.bin.espbinpatch` | Later updates if the device already works (keeps WiFi and other saved settings) |

1. Download the matching file from the latest release.
2. Use the ESP Bin Patcher link in the release notes (preconfigured) in **Chrome or Edge**.
3. Choose the downloaded file on that page.
4. Fill in the replacements (WiFi SSID, WiFi password, OTA password, Home Assistant API key).
   For the API key, paste your Home Assistant / ESPHome `api.encryption.key` (the Base64 value) as **New**.
5. Click **Patch firmware**, connect the board via USB, then **Install patched firmware**.
   - Factory file: choose **Erase everything**.
   - OTA file: choose **Keep saved settings**.

### Compile from source

1. Install ESPHome CLI
   ```bash
   pip install esphome
   ```
2. Clone this repository and change directory into that folder
   ```bash
   git clone https://github.com/sagdusmir/GasBuddy-Display-320x172.git && cd GasBuddy-Display-320x172
   ```
3. Connect the ESP32-C6 1.47 Inch Display Development Board via USB
4. Compile and flash the software
   ```bash
   esphome run gasbuddy-display.yaml
   ```
   You may be asked how the connection should be established.

## Troubleshooting

1. If compiling and flashing the ESP32 succeeds, but the screen is looking distorted afterwards, simply turn the power off and on again. Pressing the BOOT button in the device is not sufficient.

2. If you get A LOT of strange syntax errors, try to clean up the configured build folder via
   ```bash
   esphome clean gasbuddy-display.yaml
   ```





## Acknowledgments
This project would not have been possible without the work of the community. Special thanks go to:

[tobsch/g32-investigations](https://github.com/tobsch/g32-investigations) (additional information about BLE and serial communication)


## Disclaimer
This is third-party software developed by the community and is not officially developed or supported by Otto Wilde GmbH. Use at your own risk.

__This project is provided for educational and experimental purposes only.__


All hardware designs, schematics, code, instructions, and documentation are offered AS IS without any warranty of any kind, express or implied.
YOU BUILD AND USE THIS AT YOUR OWN RISK.
The author(s) and any contributors are not responsible for any injury, death, property damage, fire, electrical shock, data loss, voided warranties, legal violations, or any other consequences — direct, indirect, incidental, or consequential — that may result from building, modifying, or using this project or any derivative work.
Always follow local electrical/safety/building codes.


If you're not experienced with mains voltage, high current, lithium batteries, lasers, moving parts, etc., consult a qualified professional before proceeding.
Proceed only if you accept full personal responsibility.
