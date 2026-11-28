+++
date = '2026-07-03T12:57:07+05:30'
draft = false
title = 'Spherical Four-Bar Wing Mechanism - MARS Lab'
weight = 2
+++

*December 2025 - May 2026*

**Goal:** To design and build the spherical four-bar wing linkage mechanism for the tri-modal underwater robot (UR) to explore ice cavities.

{{< img src="images/underwater-robot-overview.png" alt="Sketch" width="75%">}}

In December 2025, I joined the MARS (Mechanisms And Robotic Systems) Lab as an undergraduate researcher to work on a low-cost underwater glider capable of extended missions beneath ocean ice. Existing autonomous underwater vehicles (AUVs) are usually too large, power-intensive, and costly for deployment in such large and spatially constrained environments. This UR has drifting, gliding, and thrusting capabilities.

My focus area, the wing mechanism, is adapted from a spherical four-bar mechanism. Fig. (a) shows the generic mechanism, while Fig. (b) presents our wing design.

{{< img src="images/spherical-four-bar-diagram.png" alt="Sketch" width="75%">}}

The axes of rotation all intersect at a common point, O. This allows the wing to be in each of the required positions (folded back during drifting and deployed forward and tilted downward during gliding and thrusting) with only one actuator. This satisfies the multimodal qualities of the robot in an efficient manner by drawing less power from the battery.

**Parameters:** I was given a rough CAD model of the wings and a brief explanation of the mechanism by my PhD student supervisor, Sheeraz. Along with that, I was told to check and verify the CAD and then print and test it.

{{< img src="images/wing-dry-test.png" alt="Sketch" width="75%">}}

#### Dry Testing

For this first test, I 3D printed the parts in PLA and connected them to a digital servo tester.

Some issues I faced were-
1. The axes of rotation did not meet at a common point, so the movement was not smooth.
2. The wings were not hydrodynamic.
3. The linkages broke easily.
4. The whole wing was too large to be 3D printed in one go.

My solutions were-
1. I changed the CAD to make sure the linkage interfaces were flush with each other. I also verified that they all met at a single point
2. I modified the design to include shoulder screws and bearings for smoother rotation.
3. I used Onshape to make the wing the shape of a NACA airfoil.
4. I reprinted the linkages in Onyx, a carbon fiber-filled nylon.
5. I created a method for the wing to be printed in two parts, with an M2 screw in the middle.

{{< img src="images/shoulder-screws.png" alt="Sketch" width="45%">}}

I conducted a few more dry tests without printing the full wing until I felt that the mechanism worked.

{{< img src="images/partial-wing.png" alt="Sketch" width="75%">}}
{{< video src="videos/wing-hand-test.mp4" alt="Sketch video" width="45%" >}}


#### Specifics

The actuator of the system was a 55kg servo motor with M3 x 0.5 fasteners and nuts. The shoulder screws had a 4 mm shoulder diameter with a 10 mm shoulder length. The two halves of the wings were connected with M2 screws and nuts.

#### Pool Testing

Then we had our first pool test!!

{{< img src="images/pool-test.png" alt="Sketch" width="75%">}}

We learnt a few things from the pool test-
1. The plastic placed directly on the output shaft gets worn out and eventually stops working
2. The waterproof servo motor let water in at the depths we tested
3. When the wings tilted too far downward, the motor didn’t have enough torque to pull it back into position.

{{< img src="images/underwater-robot-in-pool.jpg" alt="Sketch" width="75%">}}

#### Iterating

1. I looked into different servo horns to attach to the linkages. I settled on a circular aluminum servo horn because the teeth will not wear out easily. I adapted the design to include this and made sure that the rotary joints still met at a single point.
2. We did not have the time to build a servo enclosure, so we used epoxy to waterproof the servo till a certain depth
3. This challenge took a while to solve
    - Initially I added stoppers on either side of the output link to prevent the wing from moving past the point of return. This worked, but then we needed the wing to stay in that position while in the water.
    - I tested small magnets on the stopper and the output link, but the magnets were not strong enough to hold the wing in its horizontal position.
    - Finally, one of my teammates came up with the idea of using an elastic to hold it down. This worked!

#### More Pool Testing!

Once we added these changes to the wing mechanism, we took the whole UR into the pool for multiple tests. This time, we found no issues, and the wings worked as we expected.
{{< video src="videos/wing-pool-test.mov" alt="Sketch video" width="90%" >}}

#### Research Paper

This project spanned the months of January to March 2026. After we completed validation, I co-wrote the research paper that we submitted to ASME.

Our paper was listed in the [IDETC-CIE 2026 program](https://idetc.secure-platform.com/a/solicitations/280/sessiongallery/24184/application/192073)!

{{< img src="images/research-team.jpg" alt="Sketch" width="75%">}}
