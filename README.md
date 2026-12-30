# engineering-portfolio
Mechanical engineering portfolio (McMaster University). Design projects taken from hand calculations to CAD, autodesk inventor, engineering drawings, 3D-printed and laser-cut mechanisms, Arduino test rigs, and measured results with raw data. Im currently working on my CAD fundamentals and a 3-speed gearbox with reverse.

## 3-speed gearbox with reverse

![Full gearbox assembly in Autodesk Inventor](images/gearbox-full.png)

A hand-cranked gearbox that shifts through three forward speeds and reverse with an H-pattern lever, like a small manual transmission. The full assembly is modelled in Autodesk Inventor, and the lever and crank move in the model. I intend to build it by hand in January 2027.

| Gear | Input turns per output turn |
|---|---|
| 1st | 4 |
| 2nd | 2 |
| 3rd | 1 (direct drive) |
| Reverse | 4, opposite direction |

**How it works:** the crank (red) turns the lower shaft (blue), whose gears stay meshed with the output gears (yellow). Moving the lever slides a collar (orange) that locks one output gear to the output shaft. For 3rd, the collar locks the input straight to the output. Reverse adds an extra gear (green) that flips the direction.

![Gears, collars and shift forks](images/gearbox-gears.png)

The design started as this 1st-gear stage, with two 24-to-48-tooth pairs giving 2 × 2 = 4:1.

![1st-gear stage in Autodesk Inventor](images/gearbox-1st-gear.jpg)

**Checked in CAD:** Inventor found no overlapping parts in neutral or in any of the four gears. Strength and print fits still have to be tested on real parts.

**Credits:** I modelled the shafts, bearing carrier, main plate shapes, the 48-tooth output gear and the teeth on the other 1st-gear gears. I used Claude (AI) for the layout, the shifting parts, the remaining gears and the final assembly.
