## Scalability
The DM2040 was made with ease of installation of the linear rails in mind, hence the rails and the extrusion are both the same length. The motors attach rigidly to the wider 40mm areas of contact of the extrusion, allowing one 20mm side to mount the MGN12 rail and the other to mount to whatever else you need. This results in less hassle when calculating what length rail you need, its the exact same as the extrusion it sits on!

## Space Efficiency
The DM2040 uses the least amount of space possible to cut down on its footprint hence increasing its rigidity. This is demonstrated by the highly constrained belt path below. The constrained path also increases the teeth engagement between the timing pully and the belt, further reducing slippage caused by high speeds.

![](https://github.com/CrispyButtermilkChickenSalad/DM2040/blob/582a0eb96f6ab20bcc049c5c84d8379a6965d389/Gallery/belt%20path.png)
![](https://github.com/CrispyButtermilkChickenSalad/DM2040/blob/a7e898b0497d2c88d8c295e52900766f7a1d1df8/Gallery/cross%20section%20analysis.png)

This is paired with inline tensioners on both motor mounts, which adjust the tension via the M3 SHCS at the front end of each side of the face plates.

![](https://github.com/CrispyButtermilkChickenSalad/DM2040/blob/a7e898b0497d2c88d8c295e52900766f7a1d1df8/Gallery/tensioner.png)

## Pulley Alignment
Pulley alignment is critical when adding additional motors to pre-existing motion systems based on timing belts. Failure to properly align the pulleys with each other will cause additional wear to components, leading to early failure of the system. Stepper motors exacerbate this issue as stepper motors move to the closest step when powered, hence the need for an access point to adjust the pulleys as seen below.

![](https://github.com/CrispyButtermilkChickenSalad/DM2040/blob/8c22e99859837c921b8dc80bbe97e31bd33ea6f5/Gallery/pulley%20alignment.png)

To properly align the pulley, go to the [Assembly Guide](https://github.com/CrispyButtermilkChickenSalad/DM2040/wiki/Assembly-Guide)

## Compatibility
Whilst compatibility leaves a lot of room to be desired when it comes to fully custom uses of the DM2040 as its main purpose is a Y-axis upgrade, it has compatibility with some notable pre-made components (sourced on AliExpress). 

![](https://ae01.alicdn.com/kf/S2f6f6906f59d40ed96f339db213e6c9eL.jpg)
![](https://ae01.alicdn.com/kf/H3002d8b2a067423faaa085fa44b79b7aZ.jpg)

Thus, in terms of off-the-shelf options for mounting, it supports bed sizes of 150mm<sup>2</sup>, 180mm<sup>2</sup> and 235mm<sup>2</sup>. Links to these bed can be found in the [DM2040 BOM](https://github.com/CrispyButtermilkChickenSalad/DM2040/wiki/BOM). Alternatively, a template is included in the STEP file in the CAD folder to create your custom mounting solution.