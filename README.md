# 5 V / 1 A isolated flyback power supply

A small power supply for a 90–265 V AC input and an isolated 5 V / 1 A output. I designed the schematic and the PCB, and soldered the parts. The board has not been powered or measured yet.

Individual project.

<p>
  <img src="images/board-top.jpg" width="49%" alt="Top side of the power supply board">
  <img src="images/board-bottom.jpg" width="49%" alt="Bottom side of the power supply board">
</p>
<p>
  <img src="images/copper-top.png" width="49%" alt="Top copper layer of the power supply board">
  <img src="images/copper-bottom.png" width="49%" alt="Bottom copper layer of the power supply board, seen from below">
</p>

*The two sides of the board and their copper. The blue picture is the bottom layer, seen from below.*

## Problem

People can touch the 5 V output, so it must be isolated from the mains. But the controller still has to know the output voltage. In my first design an optocoupler carried this information. The transformer of that design went out of stock, so I designed a new circuit without an optocoupler, around a transformer that I could buy.

## What I did

- **Circuit:** UCC28710 controller, 800 V MOSFET and a ready-made transformer. Most of the values come from the manufacturers' documents.
- **PCB:** Two layers, 114 × 57 mm, Altium Designer. The mains copper and the 5 V copper are at least 8.2 mm apart (the empty strip in the pictures). My target was 6.4 mm. Only the transformer and two Y capacitors cross this gap.
- **Assembly:** I had the board manufactured and soldered the parts myself. The bottom side has surface-mount parts and the top side has mostly through-hole parts.

## How it works

The mains voltage is rectified. With a 230 V input this gives about 325 V DC. While the MOSFET is on, the transformer stores energy. When the MOSFET turns off, this energy goes to the output. At that time, the voltage on the auxiliary winding of the transformer is proportional to the output voltage. The controller measures the 5 V output from this winding and drives the MOSFET with this information.

## Measurements

There are no electrical measurements yet. The solder joints and the orientation of the parts were checked on photos, and no reversed or misplaced part was found. These values come from calculation and simulation:

| | Value | Limit or target | Source |
|---|---|---|---|
| Output voltage | 4.78–5.24 V | 4.75–5.25 V | Calculation |
| Output ripple (peak to peak) | about 90 mV | 100 mV | Calculation |
| Efficiency | 73–78% | – | Calculation (estimate) |
| Highest MOSFET voltage at 265 V AC | 547–587 V | 800 V | Simulation |

## What is missing

- The board has not been powered. The next steps are measurements without power, a DC test at low voltage, and finally the mains.
- The calculated output voltage is close to its limits. One resistor may change after the first measurements.
- The isolation strength and EMI were not tested. The board is a laboratory prototype.

The schematic and the PCB files are not published here.
