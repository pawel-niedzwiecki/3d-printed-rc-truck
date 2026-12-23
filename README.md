# 3D Printed RC Truck: 1/10 4x4 Off-Road Pickup (STL, 3MF, STEP)

**A 4WD off-road RC truck you can print at home.** Long-travel double wishbone suspension, shaft drive, a brushless 3660 motor, a pickup body, and lights that really work: headlights, brake lights, indicators, reversing lights and a roof light bar.

![3D printed 1/10 scale 4x4 RC truck, front view](images/3d-printed-rc-truck-front-view.jpg)

> [!WARNING]
> **Prototype v0.1.** Designed and checked in CAD, but **not printed or driven yet**. It is heavy and geared for high speed, so it could seriously hurt someone. Print a test fit first, measure your own parts, and have someone with RC building experience check it before you drive. Read [Safety](#safety). First builders are very welcome: [open an issue](../../issues) and share your results.

**[Download the STL files](stl) · [Download the 3MF print plates](3mf) · [Assembly guide](docs/assembly.md) · [Report your build](../../issues)**

![Turntable of the 3D printed RC truck](video/3d-printed-rc-truck-turntable.gif)

## Why build this one

- **Real suspension.** Double wishbones and oil shocks on all four corners, with about 55 mm of wheel travel.
- **Shaft-driven 4x4.** Metal differentials, steel gears and ball bearings. The plastic holds, the metal turns.
- **Working lights.** Sockets for standard 5 mm LEDs, printed lenses and housings, and one plug so the body still lifts off.
- **Sized with numbers.** The main suspension parts were stress tested in software using PLA figures. The results are [below](#strength), including the weak spots.
- **Bolted where it counts.** Hinges, upper links and steering joints use through bolts with locknuts, not threads in plastic.
- **Made for a 256 mm bed.** Every part fits a Bambu Lab P1S or similar, and the print plates are ready.
- **Easy to repair.** Arms, hubs and bumpers are separate parts, so you reprint only what broke.
- **Fully editable.** STEP files and the CAD source are included.

## Specifications

| | |
|---|---|
| Scale and drive | 1/10, shaft-driven 4WD |
| Wheelbase | 290 mm |
| Width x height | 312 x about 250 mm |
| Ground clearance | about 36 mm |
| Wheel travel | about 55 mm (33 up, 22 down) |
| Tires | 2.8 inch, about 115 x 60 mm, 12 mm hex |
| Motor | 3660 brushless, about 3150 KV, 5 mm shaft |
| Battery | 3S LiPo, 5000 mAh, hard case, up to 140 x 47 x 38 mm |
| Gearing | 23T pinion, 50T spur (0.8 module), 13/38 differentials |
| Calculated top speed | about 100 km/h (62 mph), see [the limits](#can-it-do-100-kmh) |
| Weight | about 3.6 kg (CAD estimate) |
| Filament | about 1.1 kg PLA, 270 g ASA, 125 g TPU, 65 g PETG, plus supports |

## Gallery

| Rear | Side |
|---|---|
| ![Rear view of the RC pickup with roll bar](images/3d-printed-rc-truck-rear-view.jpg) | ![Side view of the off-road RC truck](images/3d-printed-rc-truck-side-view.jpg) |
| **Chassis** | **Drivetrain, gear cover and electronics** |
| ![4WD RC car chassis with double wishbone suspension](images/3d-printed-rc-truck-chassis-without-body.jpg) | ![Brushless motor, center shaft and LiPo battery layout](images/3d-printed-rc-truck-drivetrain-close-up.jpg) |
| **Front suspension** | **Skid plates** |
| ![Front shock tower and oil shocks](images/3d-printed-rc-truck-front-suspension-close-up.jpg) | ![Underside of the RC truck with skid plates](images/3d-printed-rc-truck-bottom-skid-plates.jpg) |
| **Exploded view** | **Inside** |
| ![Exploded view of the 3D printed RC truck](images/3d-printed-rc-truck-exploded-view.jpg) | ![Cutaway of the shaft-driven 4x4 drivetrain](images/3d-printed-rc-truck-cutaway-inside.jpg) |

## Can it do 100 km/h?

**On paper, about 101 km/h under load on 3S. Nobody has driven it yet.** That needs roughly 640 W, or about 65 A. Treat it as a straight-line figure, on flat, smooth ground only.

- **Tires:** at that speed they turn at about 4600 rpm, and ordinary soft tires balloon. Use belted tires with a stated speed rating above your target.
- **Corners:** it is tall and tips at about 1.4 g. On level ground that is about 42 km/h in a 10 m radius turn and 60 km/h in a 20 m one. A rut or stone can roll it sooner.
- **Crashes:** a 3.6 kg truck at 100 km/h carries about 1400 J. It is not expected to survive hitting something solid.

## Strength

Software estimates with solid-material figures for the stated filament. The target was a safety factor of 2 for a landing from about 1 m, assumed as 200 N on one wheel.

| Part | Material | Safety factor |
|---|---|---|
| Suspension arm | PLA | 2.1 |
| C-hub | PLA | 2.25 |
| Steering knuckle | PLA | 2.0, only just |
| Shock tower | PLA | 2.06 |
| Motor mount | ASA at 60 °C | 4.6 |
| Upper link ears on the gearbox | ASA at 60 °C | 2.2 |

**A weak print can break below the assumed landing load**: the upper link ears at about 0.7 of it, and the arms at about 0.85. PETG or nylon for the arms, hubs and knuckles should be tougher than PLA, but it was not tested here. Not tested at all: chassis floor, gears, bumpers, body, screws, fatigue and crashes.

## Quick start

1. **Buy the parts** and measure them against [the checklist](#measure-before-you-print).
2. **Print one [steering knuckle](stl/steering-knuckle-a-x2.stl)** and the [motor mount](stl/motor-mount-asa-x1.stl), to test bearings and inserts.
3. **Print the [3MF plates](3mf)** or the single [STL files](stl).
4. **Build it** with the [assembly guide](docs/assembly.md).
5. **Test with the wheels off the ground**, then start at 30% throttle.

## Print settings

The number after `x` in each file name is how many to print. The 3MF plates are laid out for a 256 x 256 mm bed. STL files carry no settings, so use this table.

| Parts | Material | Walls | Infill |
|---|---|---|---|
| Arms, C-hubs, knuckles, shock towers, steering bar and lever, toe bar | PLA | 8 | 100% |
| Chassis, sills | PLA | 5 | 40% |
| Body halves | PLA | 3 | 15% |
| Fender flares | PLA | 3 | 20% |
| Body posts | PLA | 6 | 60% |
| Roll bar | PLA | 5 | 40% |
| Light bar and lamp housings | PLA | 3 to 4 | 100% |
| Gearbox caps | **ASA** | 6 | 100% |
| Gearbox bases, spine, motor mount, motor support | **ASA** | 5 | 50% |
| Gear cover | **ASA** | 4 | 40% |
| Bumpers | TPU | 5 | 25% |
| Skid plates | PETG | 4 | 100% |
| Lenses | clear PETG | 2 | 100% |

**Don't print the ASA parts in PLA.** PLA softens at about 55 to 60 °C, and the motor and gearboxes can get that hot. Print the arms, hubs, knuckles and towers flat, as they lie in the files, so the load runs along the layers.

## Bill of materials

Many sizes come from shop listings. Check them before you order.

<details>
<summary><b>Drivetrain, suspension and wheels</b></summary>

| Qty | Part |
|---|---|
| 1 | 3660 brushless motor, about 3150 KV, 5 mm shaft, 3S |
| 1 | 23T steel pinion, 0.8 module (32P), 5 mm bore |
| 1 | 50T steel spur gear, 0.8 module (32P), with hub for a 5 mm shaft |
| 1 | 5 mm steel center shaft, 176 mm, with two 5 mm couplers |
| 2 | HSP 02024 differential, 38T |
| 2 | HSP 02030 bevel pinion, 13T, 5 mm shaft |
| 4 | HSP 08029 half shaft, 89.5 mm |
| 4 | HSP 02033 stub axle, 5 mm, with 12 mm hex and M4 nut |
| 10 | Bearing 5 x 10 x 4 mm, 2RS |
| 8 | Bearing 10 x 15 x 4 mm, 2RS |
| 4 | Oil shock, 110 mm eye to eye, about 1.5 N/mm spring |
| 4 | 2.8 inch wheel with **belted** tire, about 115 x 60 mm, 12 mm hex |
| 4 | M3 turnbuckle with rod ends, about 64 mm (steering and toe) |
| 4 | M3 turnbuckle with through-bolt balls, about 59 mm (upper links) |
| 4 | Hardened steel rod 3 x 71 mm (inner hinge pins) |

</details>

<details>
<summary><b>Electronics and lights</b></summary>

| Qty | Part |
|---|---|
| 1 | Brushless ESC, 80 to 120 A, 3S, waterproof, with fan, up to 48 x 38 x 34 mm |
| 1 | 3S LiPo, 5000 mAh, at least 50C, hard case |
| 1 | Metal-gear servo, 25T, at least 15 kg cm, about 41 x 20 x 26 mm |
| 1 | 25T spring servo saver, 20 mm arm, up to 22 mm diameter |
| 1 | Radio and PWM receiver, at least 5 channels (ELRS works well) |
| 1 | RC light controller, at least 6 outputs, up to 45 x 30 x 11 mm |
| 1 | 5 V 3 A UBEC, for the lights only |
| 1 | 1 A fuse with holder |
| 1 | KCD11 mini rocker switch, 13.5 x 9 mm cutout |
| 6 / 4 / 4 | 5 mm LEDs: white / amber / red |
| 1 | 5 V COB LED strip, 120 mm, for the light bar |
| 6 / 6 / 2 | Resistors: 120 / 220 / 680 ohm |
| 1 | 6-pin connector pair |
| 2 | Servo Y-lead |
| 1 | LiPo low-voltage alarm |
| 1 | LiPo balance charger and fire-resistant charging bag |

</details>

<details>
<summary><b>Hardware</b></summary>

| Qty | Part |
|---|---|
| 45 | M3 heat-set insert, 4 to 5 mm long, for a 4.0 mm hole (36 used) |
| 39 | M3 countersunk screws (ISO 10642): 4 pcs of 12 mm, 6 of 16, 5 of 20, 12 of 25, 2 of 35, 8 of 40, 2 of 50 |
| 57 | M3 button head screws (ISO 7380): 25 pcs of 12 mm, 10 of 16, 4 of 18, 4 of 20, 10 of 25, 4 of 30 |
| 4 | M3 x 40 partly threaded cap screw, 12.9 (outer hinges) |
| about 50 | M3 nylon locknut |
| 20 | M3 nut |
| 8 | Bushing 3 x 4 x 6 mm |
| 4 | Spacer 3 x 6 x 6 mm |
| 8 | M2.5 x 8 screw with nut |
| 4 | Body clip |
| 2 | Hook-and-loop strap, 20 x 250 mm |

The [assembly guide](docs/assembly.md) gives the exact screw for each step.

</details>

## Measure before you print

- **Differentials** and their bearing seats, the bevel pinion shaft, half shafts and stub axles
- **Shocks:** 110 mm between eye centers, body 12 to 13 mm
- **Wheels:** offset, and room inside the rim for the hub and hinge screws. It is tight
- **Battery, ESC, servo and servo saver**
- **Spur gear hub**, 6 mm wide, and its gap to the gear cover (only about 0.7 mm)
- **Rocker switch cutout** and the upper link balls (6 mm wide, M3 hole)

Anything more than 0.3 mm off? Change it in the STEP files or [source](source) before you print.

## Safety

- **Keep people and animals away.** Drive only on an empty, closed area. Never near a road.
- **Set and test the failsafe.** Switch the radio off with the wheels in the air. The motor must stop.
- **Never run it without the gear cover.** It separates the spinning gears from the battery and your fingers.
- **Unplug the battery after every run.** The lights are fed before the ESC, so its switch doesn't cut them.
- **Never charge a LiPo in the truck, unattended, or if it is swollen, dented or below 3.0 V per cell.**
- **Check the locknuts before each run**, and look for cracks in the arms, hubs and knuckles.
- **Don't leave it in a hot car or in the sun.** PLA softens.
- **Not a toy for unsupervised children.**

## Roadmap

- [ ] First test print and measured fits
- [ ] First drive and GPS speed runs, step by step
- [ ] Photos and video of a real build
- [ ] Tested settings for tougher filaments

Want to help? Pick an item and open an [issue](../../issues) or a [pull request](../../pulls).

## Repository contents

| Folder | What's inside |
|---|---|
| [`stl/`](stl) | one print-ready file per part, quantity in the name |
| [`3mf/`](3mf) | nine print plates: six PLA, one ASA, one TPU, one PETG |
| [`step/`](step) | editable CAD for every printed part, and the full assembly as a zip |
| [`source/`](source) | parametric source of the model (in Polish) |
| [`docs/`](docs) | assembly guide |
| [`images/`](images), [`video/`](video) | renders |

You may also like my [3D printed 2.5 inch FPV drone frame](https://github.com/pawel-niedzwiecki/3d-printed-fpv-drone-frame).

## License

Free for everyone under [Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)](LICENSE).

- **You can** download, print, use, change and share the files for free.
- **Credit** the author, link to this repository, and say what you changed.
- **Share alike:** if you share a modified version, publish it under the same license, so others can use and improve it too.

---

Designed by [Paweł Niedźwiecki](https://github.com/pawel-niedzwiecki). Original body design, not based on a real vehicle. Product names belong to their owners. This project is not affiliated with any of them.
