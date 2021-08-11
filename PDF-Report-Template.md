# What to Show in PDF?

|                         | Pins | Vmax | Vrms | Imax | Irms | Iavg | Pmax | Pavg | Vmin |
|-------------------------|------|------|------|------|------|------|------|------|------|
| Resistor                | 2    | x    | x    | x    | x    |      | x    | x    |      |
| Capacitor               | 2    | x    | x    | x    | x    |      |      |      |      |
| Inductor (ploss?)       | 2    | x    |      | x    | x    |      |      |      |      |
| Diode/Zener*            | 2    | x    |      | x    | x    | x    | x    | x    | x    |
| Transistor (Vce, Vbe)   | 3    | x    | x    |      |      |      |      |      |      |
| Transistor (Ic, Ib, Ie) |      |      |      | x    | x    |      |      |      |      |
| Transistor              |      |      |      |      |      |      | x    | x    |      |
| MOSFET (Vds, Vgs)       | 3    | x    | x    |      |      |      |      |      |      |
| MOSFET (Id, Ig, Is)     |      |      |      | x    | x    |      |      |      |      |
| MOSFET                  |      |      |      |      |      |      | x    | x    |      |

*Vmax in diode is maximum forward voltage drop. Vmin is the reverse voltage



Simple example for resistor table is:


                      Resistor Table                           
| Designator | Value | Vmax | Vrms | Imax | Irms | Pmax | Pavg |
|------------|-------|------|------|------|------|------|------|
| R1         | 10k   |      |      |      |      |      |      |
| R2-mos     |       |      |      |      |      |      |      |


Simple example for MOSFET table is:

                     MOSFET Table
| Designator | Value | Param | Vmax | Vrms | Imax | Irms | Pmax | Pavg |
|------------|-------|-------|:----:|:----:|:----:|:----:|:----:|:----:|
| M2         | BSS84 |       |      |      |      |      | 1    | 0.2  |
| M2         | BSS84 | Id    |      |      | 3    | 1.2  |      |      |
| M2         | BSS84 | Ig    |      |      | 1    | 0.05 |      |      |
| M2         | BSS84 | Is    |      |      | 3    | 1.2  |      |      |
| M2         | BSS84 | Vds   | 50   | 30   |      |      |      |      |
| M2         | BSS84 | Vgs   | 15   | 8    |      |      |      |      |