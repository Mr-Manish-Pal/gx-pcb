# ESP32 Ultrasonic Board - Rev 2.0

Size 34 x 50 mm, 2 layer, 4 x M2 mounting holes. ESP32 antenna upar ki taraf board se bahar nikalta hai.

## Folder
- KiCad/         : ESP32_Ultrasonic_R2.kicad_pro kholo (KiCad 7 ya naya). 3D models andar hi hain.
- Schematic/     : wired schematic (PDF, PNG)
- Board/         : top aur bottom layer (PDF)
- 3D/            : STEP file (CAD/enclosure ke liye), 3D_Viewer.html, images
- Manufacturing/ : Gerbers.zip, BOM.csv, Pick_and_Place.csv

## Rev 1 se kya badla
- F1: 750 mA resettable fuse USB 5 V par
- 4 M2 mounting holes
- TP1 3V3, TP2 GND, TP3 5V test points
- J2: seedhe pin header ki jagah locking JST-XH 2.5 mm connector
- Schematic wires wala, PCB isi se judi hai

## J2 pin order
1 = 3.3V, 2 = GND, 3 = SDA (IO19), 4 = SCL (IO21). Sensor ki marking se milao.

## Check status
- Schematic se netlist: 101 pins design se match
- PCB DRC (KiCad 7): 0 unconnected, 0 errors, sirf warnings (library config, silkscreen)
- ERC nahi chala: KiCad me Inspect > Electrical Rules Checker chalao
- Board abhi banakar test nahi hua. EMI/WiFi certification test nahi hua.

## Order se pehle
1. KiCad me ERC aur DRC chalao.
2. Gerber viewer me Gerbers.zip dekho.
3. Parts: USB-C HRO TYPE-C-31-M-12, F1 1206 PTC (hold 750 mA, 6 V ya zyada), JST B4B-XH-A.
4. Pick_and_Place.csv ke rotation assembly house ke preview me check karo.
5. Pehle 5 prototype banwao, bulk order baad me.

## 3D ke baare me
ESP32 module aur USB-C ke 3D shape saral andaazan model hain (KiCad library me inka model nahi tha).
Baaki parts KiCad library ke model hain. Enclosure banane se pehle in do parts ki height datasheet se milao.

## Test
Power se pehle 3V3-GND short check karo. Phir TP3 = ~5 V, TP1 = ~3.3 V.
