---
layout: post
permalink: /en/projects/gnomo/
lang: en
alt: /projects/gnomo/
assets: /projects/gnomo/
title: "Gnomo: an autonomous ball collecting robot for table tennis halls"
description: >-
  After every training session, hundreds of balls are scattered across the hall: along the barriers, under the tables,
  piled up in the corners. Gnomo collects them on its own. The project combines my table tennis background with
  mechanical engineering: a complete Fusion model with 263 bodies, joints and interference checks, a custom neural
  network for ball detection, real time firmware for a microcontroller and a simulation of the entire mission that
  collects 94 to 96 % of the balls. Everything has been designed and verified on the computer before a single part was bought.
skills:
  - Autodesk Fusion
  - Mechanisms and motion studies
  - Design for 3D printing
  - Mass budget and drive sizing
  - Machine learning (object detection)
  - Python
  - Embedded C++
  - Control engineering
  - Electronics design
  - Simulation
main-image: /gnomo_banner.png
---

| 150 balls | 95 mm | 4.7 kg | 94 to 96 % | 0 |
|:--|:--|:--|:--|:--|
| fit into the removable container | tall intake for balls that are still bouncing | total mass with a full container | of balls collected (simulation, about 13 min each) | unintended collisions across five joint positions |

> **Project status, November 2026:** design, sizing, ball detection, firmware and mission simulation are complete and tested on the computer. No parts have been bought yet; the prototype will be built at ETH Zurich's Student Project House (3D printing, workshop, electronics). Some figures carry German labels from the original project documentation.

---

## 1. Problem and requirements

I have played competitive table tennis for years and coach more than 50 players. Collecting the balls after training takes time every single session, and nobody enjoys it. The requirements for Gnomo therefore come straight from everyday life in the hall:

| Requirement | Value | Why |
|:--|:--|:--|
| Capacity | at least 150 balls | requirement from everyday training |
| Overall height | 170 to 180 mm | so the robot fits under practically every table |
| Obstacles | barrier feet up to 15 mm high | usually 10 mm at most, protruding 5 to 10 cm into the court |
| Ball behaviour | balls keep bouncing for 10 to 15 s | after play and when touched, hence a tall intake |
| Handling | container removable on its own | empty it without lifting the robot; a transparent lid shows the fill level |
| Power | charging via USB C | no dedicated power supply needed |
| Safety | people in the hall | LiDAR, bumper and emergency stop work independently of camera and software |

When collection rate and size conflict, collection rate wins.

---

## 2. Mechanical design

The Fusion model is a buildable core with a product like shell: chassis tub, intake housing with roller and guide shells, side beams with battery compartment, container, lid and wheels with GT2 teeth. All **582 sketches are fully constrained**.

{% include image-gallery.html images="ansicht_vorne.png, ansicht_seite.png" height="300" %}
{% include image-gallery.html images="ansicht_oben.png, ansicht_iso_hinten.png" height="300" %}
{% include caption.html text="Front view with intake and TPU flaps of the roller · side view with all wheel drive via GT2 belt · top view with the hinged wedges forming a funnel · rear view with the one way flap at the container inlet. Dimensions 476 × 380 × 177 mm, 548 × 402 mm including the wedges." %}

### Design decisions

| Decision | Rationale | Rejected alternative |
|:--|:--|:--|
| Mechanical pickup with roller and TPU flaps | quiet, efficient, no filter and no vacuum that collapses when balls are piled up | suction; "smart" barriers |
| Intake 150 mm wide, 95 mm tall | balls are still bouncing after play; a low intake would push them away instead of catching them | low intake |
| Guide walls forming a funnel in front of the intake | balls are steered inwards instead of pushed away when approaching, especially in piles and corners | straight front |
| Spring loaded hinged wedges at the front corners | reach balls right at the barrier and in corners, fold away on wall contact | shortened front; active corner brush |
| Container with carrying handle, removable from the top | empty it without lifting or tilting the robot | tipping out the whole robot |
| All wheel drive via one GT2 belt per side | traction on both axles for barrier feet up to 15 mm; the price is skid steering when turning (section 5) | rear caster wheels |

### Joints, motion study and interference check

Every moving part in the model is a joint with limits: hinged wedges (revolute, 0 to 30° with torsion spring), lid (0 to 105°), carrying handle (0 to 90°), container (slider, upwards), roller and four wheels.

{% include video.html src="bewegung.mp4" poster="bewegung_start.png" caption="Motion study driven by the joints of the Fusion model: the wedges fold away, the lid opens, the handle swings up and the container lifts out by 100 mm." %}

With the joints, any position can be driven to and checked for interference. The check covered **all 263 bodies** in the rest position and in four positions up to the joint limits. It found a real design error: because of the mirroring, the joint of the right wedge rotated the wrong way, and the wedge intersected the intake housing by up to 232 mm³. After the fix, only intended overlaps remain, such as threads tapped directly into printed parts (M3 in a 2.5 mm, M2 in a 1.6 mm pilot hole).

---

## 3. Ball detection with a custom neural network

A camera 12 cm above the floor, a small neural network on the Raspberry Pi AI HAT+ (Hailo 8L) and a tracker that turns individual detections into reliable driving targets.

- **Two views instead of one downscaled image.** All balls between 1.3 and 8 m lie in a narrow band just below the horizon. Downscaled to 640 pixels, a ball 3 m away would be only 3.6 pixels wide. The network therefore receives a near view at half resolution and a far strip at full resolution, whose position follows the IMU.
- **BallNet** is a heatmap detector based on the CenterNet approach: for every cell it predicts the probability of a ball centre, the offset and the size.
- **Synthetic training data.** A custom image generator varies the floor (linoleum, sports flooring, wood), lighting, barriers and distractor objects. Real hall images will follow with the prototype.
- **Distance from two sources.** The image row and the known ball diameter (40 mm) each give an estimate; weighted by their variances, the longitudinal error is about 0.017 · r², roughly 15 cm at 3 m.

{% include image-gallery.html images="synth.jpg" height="420" %}
{% include caption.html text="Labelled synthetic training images: near views on the left, far strips on the right; linoleum, sports flooring and wood from top to bottom." %}

{% include image-gallery.html images="chart_recall_en.png" height="440" %}

On the synthetic test set, BallNet reaches an average precision of 0.91, compared with 0.08 for a simple colour threshold. Results on synthetic images say little about real halls, though. The next step is labelled footage from several halls, with the test set split by hall so that it measures how well the robot works in a hall it has never seen.

---

## 4. Mission simulation as a system test

Before any hardware exists, a simulation tests the whole chain: an 18 × 10 m hall with two courts, tables and 150 balls, a camera model with occlusion and simulated false positives, the real tracker, A* path planning and a behaviour state machine for searching, driving, aligning and collecting.

{% include video.html src="mission.mp4" poster="mission_poster.png" caption="Mission simulation from above in time lapse: targets in green, unreachable balls in red, driven path in grey." %}

{% include image-gallery.html images="chart_mission_en.png" height="460" %}

| Result | Value |
|:--|:--|
| collected | 141 to 144 of 150 balls (94 to 96 %) |
| half of the balls | after 5.6 to 6.3 min |
| distance per mission | about 200 m |
| collisions and getting stuck | none |

The 6 to 9 balls left behind lie almost exclusively right at barriers or in corners. The simulation uncovered two behaviour bugs that would have been costly on the real robot: endless aligning on balls in corners, and collisions caused by the asymmetric footprint. Both are fixed (abort after 4 s without progress, blocking targets next to unreachable balls).

---

## 5. Sizing: mass, stability, drive, battery

Mass and centre of gravity are computed from the volumes of all parts in the CAD model, using realistic densities and infill ratios for the printed parts. Tipping stability, drive load cases and battery runtime build on this.

{% include image-gallery.html images="schwerpunkt.png" height="320" %}
{% include caption.html text="Centre of gravity empty (blue) and with 150 balls (orange); dashed lines show the tipping lines to the wheel contact points." %}

| Quantity | Value |
|:--|:--|
| Mass | 4.3 kg empty, 4.7 kg with 150 balls |
| Tipping angle | over 55° forwards, backwards and sideways |
| Battery | 4S from four 21700 cells, 60 Wh |
| Runtime | about 2.4 h at 20 W average power |

> **The largest load case is turning on the spot, not climbing a barrier foot.** Because the two wheels on each side are coupled by a belt, they slide sideways across the floor when turning. At µ = 0.6, the friction moment µ · m · g · L / 2 requires a third of the motors' stall torque (1.47 Nm); a 15 mm barrier foot needs only about a quarter.

---

## 6. Electronics and firmware

The work is split between two computers: a **Raspberry Pi 5** for perception and planning, and a **Raspberry Pi Pico 2** (RP2350) for everything that needs hard real time or safety. The emergency stop cuts the motor bus in hardware.

{% include image-gallery.html images="elektrik.png" height="460" %}
{% include caption.html text="Power and signals: battery with BMS, fuse and current sensing, three motor drivers, Pi 5 with camera, LiDAR, IMU and ToF sensors, Pico 2 with encoders, bumper and light barrier." %}

- **Speed control at 500 Hz.** The PI controller is designed by pole cancellation: with the plant K / (τs + 1) from datasheet values and Tᵢ = τ, the closed loop becomes a first order system with a 30 ms time constant. A feedforward term (r + τṙ) / K from the inverse model takes load off the PI part, and back calculation prevents integrator windup.
- **Communication.** Pi and Pico talk over UART with COBS framing and CRC16; the Python side provably produces byte identical frames to the firmware. If no packet arrives from the Pi for 250 ms, the robot stops in a controlled way, backed by a 50 ms watchdog.
- **Software in the loop.** The firmware core runs together with a physical model as a standalone program that speaks the same byte protocol as the real Pico. A waypoint controller drives a 1 m square with it; at the end, odometry is only 3.9 cm and 3.9° off the true pose, even though the robot turns on the spot and slips at every corner.
- **Tests.** 31 tests in C++ and 21 in Python, all passing; the RP2350 firmware (53.5 kB) compiles without warnings.

{% include image-gallery.html images="drehzahlregelung.png, drehen_strom.png" height="280" %}
{% include caption.html text="Left: step response of the wheel speed to 0.3 m/s with a ramp. Right: motor current when turning versus friction coefficient, with the driver's continuous current and the firmware's overcurrent limit." %}

---

## 7. Cost

The bill of materials has 59 items, cross checked against the CAD model, with researched prices (digitec, Galaxus, Pololu, Adafruit, DFRobot) and the filament mass of the printed parts taken from the model.

{% include image-gallery.html images="chart_kosten_en.png" height="420" %}

One prototype costs about **CHF 1,165** in parts (CHF 1,340 with a 15 % reserve) and needs about 192 h of printing for 2.9 kg of PETG and TPU. In informal conversations with players and coaches, willingness to pay was CHF 600. To reach that price, material cost in series production would have to be around CHF 150; the biggest levers are the Pi 5 with AI HAT+ (CHF 200), the LiDAR (CHF 100) and the gear motors (CHF 123).

---

## 8. How I work

The requirements come from my own training routine, and I made the concept decisions: mechanical pickup instead of suction, the tall intake, guide walls and spring loaded wedges for corners, the separately removable container, machine learning based ball detection and prioritising collection rate over size.

For the detailed engineering, I work with **Claude as an AI agent** that models directly in Fusion, runs calculations, and writes and tests code. I set the direction, check the results, question them and work through the theory behind every step, so that I can understand and reproduce the work myself. Using AI tools to do real engineering work faster and more thoroughly is, for me, part of the project itself.

---

## 9. Next steps

1. Model the one way flap and spring legs as moving parts
2. Order parts, print at the Student Project House, assemble the prototype
3. Calibrate the camera, record and label images in real halls
4. Retrain BallNet on real data and measure inference time on the Hailo
5. Identify plant parameters, track width factor and friction coefficient on the robot
6. Field test after a real training session
7. Later: table profiles in an app, so Gnomo knows where tables and passages are in each hall
