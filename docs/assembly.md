# Assembly Guide: 3D Printed 1/10 4x4 RC Truck

Prototype v0.1, not built or driven yet. If a step doesn't work for you, please [open an issue](../../../issues).

![Exploded view of the 3D printed RC truck](../images/3d-printed-rc-truck-exploded-view.jpg)

**You need:** hex keys 1.5, 2 and 2.5 mm, wrenches 5.5 and 7 mm, a soldering iron with an insert tip, drill bits 2.7, 3, 3.2 and 4 mm, calipers, pliers and a multimeter, plus the [bill of materials](../README.md#bill-of-materials). CS means countersunk screw, BH means button head screw. Medium threadlocker goes on metal only, never on plastic.

## 1. Before you start

1. **Measure the bought parts** first and compare them with [the checklist](../README.md#measure-before-you-print).
2. **Print a test:** one knuckle and the motor mount. Bearings should press in with light force, and inserts should hold firmly.
3. PLA prints with the door and lid open. ASA needs a closed, warm chamber and a ventilated room.

## 2. Melt in the M3 inserts

About 220 °C for PLA and 250 °C for ASA. Push slowly until flush.

| Part | Inserts |
|---|---|
| Spine | 5 from above, 2 from the rear |
| Sills | 6 each, from above |
| Motor mount | 2 in the foot |
| Motor support | 2 from above |
| Gearbox caps | front 6, rear 4 (skip the two on the nose) |
| Gear cover | 2 from the rear |
| Chassis | 1 in the post beside the servo |

## 3. Center shaft and motor

1. Press one 5 x 10 x 4 bearing into the spine and one into the motor mount. Take both couplers off the shaft and slide it in. It must spin freely.
2. Fix the motor mount to the spine with two CS M3 x 16.
3. Fit the motor loosely with two BH M3 x 12 and washers. Put the 23T pinion on the motor and the 50T spur on the shaft, with threadlocker on the set screws.
4. Set the gear mesh with a strip of paper between the teeth, tighten the motor, then remove the paper. You should barely feel any play.

## 4. Join the chassis

1. Lay both chassis halves upside down on a flat table and slide them together. Add the spine and both sills on the inside.
2. From below: five CS M3 x 20 into the spine, twelve CS M3 x 25 into the sills, two CS M3 x 12 into the motor mount and two into the motor support.
3. Put foam under the motor and tie it to its support. Fit both couplers.

## 5. Gear cover

Slide the cover over the gears from above and fix it with two BH M3 x 25 from the motor side. Turn the shaft by hand: nothing may touch. The gap to the spur is only about 0.7 mm. **Never run the truck without this cover.** It stands between the gears and the battery.

## 6. Gearboxes (front and rear)

1. Slide two M3 nuts into the slots of the base and two into the cap.
2. Put 10 x 15 x 4 bearings on the differential and two 5 x 10 x 4 on the bevel pinion. Take a drive cup off if it is in the way.
3. Lay both into the base and turn them by hand. They must run smoothly. Grease the gears.
4. Lay a thin bead of neutral silicone in the groove and close the cap.

## 7. Arms and shock towers

1. Fit each arm between the ears with a 3 x 71 mm pin. It should drop under its own weight. If not, open the hole to 3.2 mm.
2. Fix each shock tower with four BH M3 x 16. The tower also traps the pins.

## 8. Hubs and knuckles

1. In each knuckle, press a 10 x 15 x 4 bearing from inside and a 5 x 10 x 4 from outside. Push the axle through and fit the 12 mm hex.
2. Slide an M3 nut into the slot at the top and at the bottom of the knuckle.
3. Set the knuckle in the C-hub, with its lever toward the middle of the truck. Top and bottom: a 3 x 4 x 6 bushing and a BH M3 x 12 with threadlocker.
4. Place the half shaft between the differential and the axle, then put the hub on the arm.
5. **Outer hinge:** a partly threaded M3 x 40 cap screw and a locknut. Tighten, then back off about a quarter turn, so the hub moves without play.
6. **Upper link:** set it to about 59.2 mm between ball centers. Bolt it through both ears with BH M3 x 25 at the gearbox and M3 x 18 at the hub, with locknuts.
7. Move the wheel up and down. The half shaft must not fall out or bottom out.

## 9. Shocks

Fill them with silicone oil as their maker says. Top: BH M3 x 30 through the tower, a 6 mm spacer and a locknut. Bottom: BH M3 x 25 through the arm with a locknut. The eyes must turn freely.

## 10. Mount the axles

1. Slide each bevel pinion into its coupler and set the gearbox on the chassis, with the skid plate below.
2. **Front:** four CS M3 x 40, and two CS M3 x 35 toward the middle.
3. **Rear:** four CS M3 x 40, and two CS M3 x 50 toward the middle. The long ones come out through the toe bar. Secure them with locknuts.
4. Turn the shaft by hand. **All four wheels must turn the same way.** If front and rear fight each other, turn one differential around.

## 11. Steering

1. Connect the servo to the receiver and center it before you fit the arm. Mount it with four BH M3 x 12.
2. Fit the spring servo saver, with its arm pointing straight forward and its hole 20 mm from the center.
3. Fit the printed lever on its post with a BH M3 x 12, free to turn. Join both to the steering bar with BH M3 x 16 and locknuts.
4. Set the four lower links to about 64 mm. Bolt their balls right through and secure them with locknuts. Front wheels straight, rear wheels about 2° toe-in.

## 12. Bumpers, posts and electronics

1. Each bumper: two CS M3 x 16 from below into locknuts. Each body post: two BH M3 x 20 with locknuts through the tower.
2. Stick the ESC and receiver down with foam tape. Leave the ESC fan open. Keep every wire away from the shaft and gears.
3. If the motor turns the wrong way, swap any two of its three wires.

## 13. Lights

The lights have their own 5 V supply and don't use the ESC's BEC. **This wiring hasn't been tested on a real truck, so check each connection with a multimeter.**

1. **Supply:** battery plus, then a **1 A fuse within 3 cm of the tap**, then the light switch, then the UBEC input. Battery minus goes straight to the UBEC.
2. Solder the switch wires first, then press the switch into its bridge beside the motor.
3. **6-pin plug:** 1 = 5 V, 2 = ground, 3 = throttle signal, 4 = steering signal, 5 = light channel, 6 = free. Take only signal and ground from the servo leads. **Don't join the receiver's plus with the UBEC's plus.**
4. **LEDs:** many controllers share plus and switch minus, but check yours. Resistors: 120 ohm for white, 220 ohm for amber and brake, 680 ohm for the tail lights. Leave them out if your controller has its own.
5. **Outputs:** 1 headlights and tail, 2 brake, 3 reverse, 4 left indicators, 5 right indicators, 6 roof bar without a resistor. The roof bar output must handle at least 0.3 A.
6. Expected total: about 0.5 A.

## 14. Body

1. Paint both halves first. Glue in the lenses with tiny drops of CA. At the rear, red goes on top and clear below.
2. Push in the LEDs, solder them, glue on the back covers and glue the lamps in from inside.
3. Join the halves with eight BH M3 x 12 and locknuts. Drill the fender flare holes to 2.7 mm and use M2.5 x 8 screws. Glue in the roll bar.
4. Glue the light bar to the roof, with its wires through the 4 mm hole.

## 15. Checks before the first drive

1. Put the battery in with its **leads and balance plug toward the front**, away from the gears, and tie them down. Plug in the low-voltage alarm and set it to 3.5 V per cell.
2. **Keep the wheels off the ground.** Switch on the radio first, then the truck. Switch off in the opposite order.
3. Calibrate the ESC and set its cutoff to 3.3 to 3.5 V per cell.
4. **Test the failsafe:** set it to neutral throttle and switch the radio off. The motor must stop.
5. Set the steering limits and check every light.
6. Fit the wheels with M4 locknuts. For high speed use only speed-rated belted tires, glued firmly to the rims. Never use a cracked one.
7. Plug in the lights, set the body on its posts and add the four clips. If a tire rubs, raise the body by one hole.

## 16. First drive

1. Limit the throttle to **30%**. Drive on an empty, closed area, away from people, animals and roads.
2. After 2 minutes check the screws, gear mesh and motor. If the motor is too hot to touch, stop.
3. Raise the limit by 10% at a time. Look for cracks in the arms, hubs and knuckles after each step.
4. Measure speed with GPS. Try top speed only in a straight line on flat, smooth ground.

## After every run

- Switch off the ESC and the lights, then **unplug and remove the battery**. The ESC switch doesn't cut the lights.
- Let the pack cool. Never charge it in the truck or unattended, or if it is swollen, dented or below 3.0 V per cell.
- Check the locknuts on the hinges, upper links and steering links.
- Don't leave the truck in a hot car or in the sun.
