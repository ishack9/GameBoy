# Raspberry Pi Pico GameBoy

A handheld game console built with Raspberry Pi Pico (RP2040), featuring a 3D printed case, custom PCB, and ST7789 display.

## Features

* Raspberry Pi Pico (RP2040) — must use RP2040, other Pico versions are not compatible
* 1.69" ST7789 color display
* 7 buttons (D-pad + M, A, B)
* Buzzer for sound
* Fully 3D printed case
* Custom PCB design

## Components

|Component|Detail|
|-|-|
|Microcontroller|Raspberry Pi Pico (RP2040)|
|Display|ST7789V3 1.69"|
|Buttons|7x tactile switch|
|Audio|Buzzer|
|Case|3D printed (PLA)|

## Repository Structure

```
├── 3D Models/
│   ├── front-cover.stl
│   ├── back-cover.stl
│   └── keys.stl
├── PCB/
│   └── gameboy\_PCB.zip
├── Firmware/
│   ├── arcade.uf2
│   └── sample-config-V2-9341.uf2
├── Schematic.pdf
```

## How to Flash

### Step 1 — Flash the display config (one-time setup)

1. Unplug the GameBoy from your PC
2. Hold the **RESET** button on the back and plug it into your PC while still holding it — it will appear as a USB drive called `RPI-RP2`
3. Drag and drop `sample-config-V2-9341.uf2` into the drive
4. The device will disconnect automatically

### Step 2 — Flash the game engine (one-time setup)

1. Unplug the GameBoy from your PC
2. Hold the **RESET** button again and plug it back in
3. Drag and drop `arcade.uf2` into the drive
4. The device will disconnect and boot into the game engine

### Step 3 — Load a game

1. Unplug and replug while holding **RESET** again
2. Drag and drop any `.uf2` game file into the drive
3. The game will launch automatically

> Steps 1 and 2 are one-time setup only. Repeat Step 3 whenever you want to switch games.

## Games

Games are made with **Microsoft MakeCode Arcade** — a free, browser-based game editor.
You can find hundreds of community-made games at:
👉 https://arcade.makecode.com/

You can also create and play your own games on the same platform.

## Schematic

See `Schematic.pdf` for the full circuit diagram (designed in EasyEDA).

## ⚠ Compatibility Note

This project **only works with Raspberry Pi Pico (RP2040)**. Other Pico variants are not compatible due to pin and firmware differences.

