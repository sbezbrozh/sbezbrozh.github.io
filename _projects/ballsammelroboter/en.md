---
layout: post
permalink: /en/projects/ball-collecting-robot/
lang: en
alt: /projects/ballsammelroboter/
assets: /projects/ballsammelroboter/
title: "Autonomous ball collecting robot for table tennis halls"
description: >-
  After every training session there are balls all over the hall, and at the end we pick them up by hand.
  So I am working on a small robot that does this on its own. This page shows how far I have got:
  the design in Fusion 360, ball detection with machine learning, the electronics, and a simulation
  in which the robot drives through an entire hall. It has not been built yet; that is the next step.
skills:
  - Autodesk Fusion 360
  - 3D printing
  - Python
  - C++
  - Machine learning
main-image: /titelbild.png
---

## How it started

I have played competitive table tennis for many years and I coach as well. After a session the balls are along the barriers, under the tables and in the corners, often well over a hundred of them. Collecting them takes a few minutes every time, and nobody likes doing it. At some point I started thinking about what a machine that takes over this job would have to look like.

Before designing anything, I wrote down what the robot has to handle in a real hall. It should hold at least 150 balls, and I want to be able to take the container out without lifting the whole robot. At 170 to 180 mm tall it fits under almost every table. The feet of the barriers are usually up to 10 mm high, sometimes 15 mm, and they stick 5 to 10 cm into the court. The robot has to drive over them.

There is one more thing you only notice when you spend a lot of time in a hall. After play the balls keep bouncing for 10 to 15 seconds, and when you nudge them they bounce again. People are also around while the tables are being put away, so the bumper, the LiDAR and an emergency stop have to work even if the camera or the software fails. When collection rate and size conflict, I give priority to the collection rate.

## The design

At first I wanted to suck the balls in. I dropped that because a vacuum is loud, needs a filter and barely builds up any suction when the balls lie in a pile. I also scrapped the idea of barriers that roll the balls back on their own. Now a roller with soft TPU flaps picks the balls up and pushes them through a one way flap into the container.

The intake is 150 mm wide and 95 mm tall, because a low intake would simply push bouncing balls away. In front of it, angled guide walls work like a funnel, and the front corners have spring loaded hinged wedges. They reach right up to the barrier and fold away as soon as the robot touches the wall. That way it also gets to the balls in the corners, which is often where most of them end up after training.

All four wheels are driven, two per side linked by a GT2 timing belt. That gives enough traction for the barrier feet. The downside is that the wheels slide sideways across the floor when the robot turns (more on that further down).

The Fusion 360 model has a core that can actually be built and a shell that already looks like a finished product. Every sketch is fully constrained. The robot measures 476 × 380 × 177 mm, or 548 × 402 mm with the wedges.

{% include image-gallery.html images="ansicht_vorne.png, ansicht_seite.png" height="300" %}
{% include image-gallery.html images="ansicht_oben.png, ansicht_iso_hinten.png" height="300" %}
{% include caption.html text="Front with intake and roller, side with the belt drive, top with the wedges in their rest position, and rear with the one way flap at the container." %}

All moving parts are modelled as joints with limits: wedges, lid, carrying handle, container, roller and wheels. This makes it possible to move to any position and check it for collisions.

{% include video.html src="bewegung.mp4" poster="bewegung_start.png" caption="Motion study driven by the joints of the model. The wedges fold away, the lid opens, the handle swings up and the container lifts out by 100 mm. Labels in German." %}

Running this check over all 263 bodies did turn up a mistake. When the part was mirrored, the joint of the right wedge had flipped, and the wedge cut up to 232 mm³ into the intake housing. After the fix, the only overlaps left are intended ones, for example threads that are tapped straight into the printed parts.

## How the robot finds the balls

The camera sits only 12 cm above the floor. From that height, every ball between 1.3 and 8 m away lies in a narrow band just below the horizon. If the whole image were scaled down to 640 pixels, a ball 3 m away would be only 3.6 pixels wide. So the network gets two crops, a near view at half resolution and a strip for the distance at full resolution. Where that strip sits in the image depends on the IMU.

The network is called BallNet and is based on the CenterNet approach. For every cell of the image it estimates how likely it is that a ball centre lies there, how far it is offset from the cell centre and how big the ball appears. Later it will run on the Raspberry Pi AI HAT+. I do not have real hall images yet, so the training images come from a generator I wrote. It varies the floor, the lighting and the barriers, and it scatters in objects that look a bit like balls.

{% include image-gallery.html images="synth.jpg" height="420" %}
{% include caption.html text="Generated training images with labels. Near views on the left, distance strips on the right; linoleum, sports flooring and wood from top to bottom." %}

The distance to a ball can be estimated in two ways, from the image row and from the known ball diameter of 40 mm. Weighting both by their uncertainty gives an error of about 15 cm at 3 m.

{% include image-gallery.html images="chart_recall_en.png" height="440" %}

On the generated test images BallNet finds more than 90 % of the balls up to 3 m away. A simple colour threshold, which I tested for comparison, gets about a quarter. How well it works in a real hall I will only know once I have recorded and labelled images there.

## A simulation of the whole hall

Since there is no hardware yet, the whole pipeline ran in a simulation first. The simulated hall is 18 × 10 m with two courts, tables and 150 balls. The camera model lets balls disappear behind obstacles and now and then produces false detections. The robot plans its paths with A* and switches between searching, driving to a ball, aligning and collecting.

{% include video.html src="mission.mp4" poster="mission_poster.png" caption="The simulation from above in time lapse. Green circles are targets, red crosses are balls it cannot reach, and the grey line is the path it drove." %}

{% include image-gallery.html images="chart_mission_en.png" height="460" %}

In three runs with randomly placed balls it collected 141 to 144 of the 150 balls in just under 13 minutes, without hitting anything or getting stuck. The balls it leaves behind are almost all right against a barrier or deep in a corner.

The simulation also exposed two behaviour bugs that would have been annoying on the real robot. Sometimes it kept aligning to a ball in a corner forever, and its asymmetric footprint made it catch on obstacles. Now it gives up after 4 seconds without progress, and targets right next to unreachable balls are blocked.

## Weight, stability and battery

Mass and centre of gravity are calculated from the volumes of the CAD parts, with realistic densities and infill for the printed parts. Empty, the robot weighs about 4.3 kg, and 4.7 kg with 150 balls. It would only tip over beyond 55°, in any direction. The battery is made of four 21700 cells (4S, 60 Wh) and lasts about 2.4 hours at an average of 20 W.

{% include image-gallery.html images="schwerpunkt.png" height="320" %}
{% include caption.html text="Centre of gravity empty (blue) and with 150 balls (orange), with the tipping lines to the wheels dashed." %}

The drive needs the most torque when the robot turns on the spot, because the coupled wheels slide sideways. With a friction coefficient of 0.6 that takes a third of the motors' stall torque. A 15 mm barrier foot needs about a quarter.

## Electronics and control

There are two computers in the robot. A Raspberry Pi 5 handles the camera, detection and path planning, and a Raspberry Pi Pico 2 handles everything that has to happen in real time, which means the motors, encoders, bumper and the shutdown. The emergency stop cuts power to the motors directly in hardware.

{% include image-gallery.html images="elektrik.png" height="460" %}
{% include caption.html text="Block diagram of power and signals (labels in German)." %}

Wheel speed is controlled at 500 Hz. The PI controller is designed by pole cancellation. With the plant model K/(τs + 1) from datasheet values and Tᵢ = τ, the closed loop behaves like a first order system with a 30 ms time constant. A feedforward term from the inverse model does most of the work, and back calculation keeps the integrator from winding up.

The Pi and the Pico talk over UART using COBS framing and a CRC16 checksum. If nothing arrives from the Pi for 250 ms, the robot stops in a controlled way. So that the firmware can be tested without hardware, its core runs together with a physical model as a separate program that speaks the same protocol as the real Pico. The simulated robot drives a 1 m square so accurately that its odometry ends up only 3.9 cm and 3.9° off the true position, even though it slips at every corner.

{% include image-gallery.html images="drehzahlregelung.png, drehen_strom.png" height="280" %}
{% include caption.html text="Left: step response of the wheel speed. Right: motor current when turning, depending on the friction coefficient (labels in German)." %}

## What comes next

Next I will order the parts and print the components at ETH's Student Project House. Once the prototype drives, I will record images in several halls and retrain BallNet on them. On the real robot I also want to measure how well my assumptions about friction and the motors hold up, and then try it after an actual training session. Later I would like to add an app where you store, for each hall, where the tables and passages are.
