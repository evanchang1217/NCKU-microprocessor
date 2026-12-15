# LCD Runner Game on PIC18F4520

This final project for the Microprocessor course at National Cheng Kung University (NCKU) is a side-scrolling runner game written in C. It runs on a PIC18F4520 and displays the player, obstacles, and score on a 16×2 character LCD.

[Project demo video](https://drive.google.com/file/d/1E7fg595dm2SItZMzip_pxmMGmvyGeBRm/view) · [Project report and circuit diagram (Chinese)](微算機期末專題.pdf)

## How to Play

1. At the `Rotate To Choose` screen, turn the potentiometer to select the dinosaur, ghost, or goblin. Press the button to start.
2. Hold the button to jump over cacti in the bottom row. Release it to return to the bottom row and pass under birds.
3. Your score rises as you survive, and obstacles move faster over time. A collision displays `GAME OVER` and returns you to character selection.

## Hardware and Wiring

The LCD uses an 8-bit parallel interface. The potentiometer selects the character, and a separate potentiometer sets the LCD contrast.

| Signal | Connection |
| --- | --- |
| LCD data `D0`–`D7` | `RC0`–`RC7`, in order |
| LCD `RS` | `RB1` |
| LCD `E` | `RB2` |
| LCD `R/W` | Ground for write-only operation |
| Character selection potentiometer wiper | `RA0/AN0` |
| Jump and start button | `RB0/INT0`, pulled high and grounded when pressed |

See the [project report](微算機期末專題.pdf) for the full circuit, including power and contrast wiring.

## Build and Program

1. In MPLAB X IDE, create a standalone project for the `PIC18F4520` and select the MPLAB XC8 compiler.
2. Add [final_project.c](final_project.c) to the project's source files. The device configuration bits are defined in this file.
3. Connect a compatible PIC programmer and select **Make and Program Device** to build and flash the firmware.

[MPLAB X project setup](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/ides/x/projects/creating/project/) · [Build and program in MPLAB X](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/ides/x/projects/building/)

## Firmware Overview

- The ADC reads `AN0` during character selection. An external interrupt on `INT0` confirms the selection, and the game polls the same pin for jumps.
- Timer0 supplies the timing for animation, obstacle movement, and scoring.
- The firmware stores custom sprites in LCD character generator RAM (CGRAM). The selection screen loads a two-cell preview for each character. During play, the firmware uses six slots for the selected character's standing and running frames and two slots for obstacles.
