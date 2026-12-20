# Simple Calculator on an ATmega32A

A handheld calculator built on an ATmega32A microcontroller for a CSE362 (Digital System Interfacing) team project (2 members): a 4x4 keypad for input, a 16x2 character LCD for output, the arithmetic and the interface logic in embedded C, and the circuit designed and simulated in Proteus before it was built.

## What the calculator does

- Adds, subtracts, multiplies and divides, with operator precedence, so `2+3*4` gives 14 rather than 20.
- Keeps the result of the last operation in a memory register, so it can be reused in the next one.
- Accepts decimal numbers: holding the `0` key for one second enters a decimal point.
- Shows the input and the result on the LCD and takes its input from the keypad.

## Hardware

| Part | Role |
| --- | --- |
| ATmega32A | Reads the keypad, runs the arithmetic, drives the LCD |
| 16x2 character LCD | Displays the numbers and the result |
| 4x4 matrix keypad | Digits, operators and the memory function |
| Potentiometer | Contrast adjustment on the LCD's VO pin |
| 9V battery + 7805 regulator | 5V supply for the microcontroller and the LCD |
| Custom PCB | The assembled board the circuit was soldered onto |

The LCD is driven in 4-bit mode. During testing the only calibration needed was the LCD contrast through the potentiometer; the board itself stayed stable across the test session.

## Repository layout

```
firmware/
  calculator.hex                Compiled firmware image (Intel HEX)
  calculator-vector-table.hex   A smaller build that contains only the vector table
proteus/
  *.pdsprj                      Proteus project files and Proteus's own autosaved backups
  *.workspace                   Proteus workspace/layout files
  schematic/                    Exported design files (ROOT.DSN, ROOT.CDB, PROJECT.XML, SCRIPTS/PWRRAILS.DAT)
  schematic-later/              A second export of the same design, saved later
docs/
  CSE362-simple-calculator-slides.pptx   Project presentation
```

About the two HEX files: `calculator.hex` is the full build (412 records, the reset and interrupt vectors at `0x0000` pointing into the application code that follows). `calculator-vector-table.hex` is a 64-byte build holding only the vector table at `0x0000`-`0x003F`, kept for the record. Both are build artifacts; the C source is not part of this repository.

## Opening the design in Proteus

The `.pdsprj` files in `proteus/` open directly in Proteus (ISIS). `schematic/` and `schematic-later/` hold exported copies of the same design: `ROOT.DSN` is the schematic, `ROOT.CDB` the component database and `PROJECT.XML` the project description, with the `SCRIPTS` folder holding the power-rail data. Load the firmware into the ATmega32A in the schematic and the simulation runs the same calculator logic as the board.

## Flashing the firmware

```
avrdude -p m32 -c <programmer> -P <port> -U flash:w:firmware/calculator.hex:i
```

Substitute the programmer and port for the one in use.

## Result

The calculator performed the four basic operations correctly, including expressions with more than one operator, and the LCD showed both the inputs and the results. The memory function carried results between operations and decimal input worked through the long-press on `0`. That was the outcome of the hardware build; the Proteus simulation and the firmware image are kept here alongside it.

## Status

Coursework from CSE362 Digital System Interfacing, a team project of 2 members. The circuit, the firmware and the presentation are the team's work; the files here are kept as the record of it.
