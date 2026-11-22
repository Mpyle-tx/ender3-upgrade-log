# Stage 1: Strengthen the Motion System

Start with the frame and motion parts, because every later upgrade depends on accurate movement.

## 1. Install linear rails and belt tensioners on the X and Y axes

The stock Ender 3 moves on plastic wheels that roll along the aluminum frame. Linear rails replace those wheels with steel rails and bearing blocks, which are more rigid and do not wear down over time.

- Bolt one rail to the side of the X extrusion and two rails along both sides of the Y extrusion.
- Keep the two Y rails parallel, and push each axis by hand to check that it moves smoothly.
- Add the X and Y belt tensioners while the axes are apart. A tensioner allows a belt to be tightened by turning a screw instead of loosening and shifting the motor or idler mount, so the belts stay tight and the motion stays accurate.

## 2. Install the extended Z rails

Taller Z extrusions and longer lead screws raise the build height while keeping the original frame. Do this before adding the second Z motor so the Z axis is already at its final height.

- Once Klipper is running in Stage 3, update the maximum height (`position_max` under `[stepper_z]`) in `printer.cfg` to match.

## 3. Add the second Z motor, lead screw, and sync belt

With only one motor, a taller gantry tends to sag on the side away from the motor. Mount a motor and lead screw on the back side of each vertical extrusion, so both ends of the X gantry lift evenly. Then connect both lead screws with a sync belt so they always turn together, and one side cannot drift out of level.

- Level the gantry **before** putting the belt on, because the belt locks both screws at whatever height they sit. A crooked gantry makes accurate bed leveling impossible.
- **Check:** measure from the top of the frame down to the gantry on both sides. The two measurements should match.
