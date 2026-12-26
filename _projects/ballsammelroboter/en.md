---
layout: post
permalink: /en/projects/ball-collecting-robot/
lang: en
alt: /projects/ballsammelroboter/
assets: /projects/ballsammelroboter/
title: "Autonomous ball collecting robot for table tennis halls"
description: >-
  After every training session there are balls all over the hall, and at the end we pick them up by hand.
  So I am building a small robot that does this on its own. In simulation it now usually clears 95 out of 100 balls
  in less than two minutes. On this page I talk about how it is built, what did not work at first
  and what I changed.
skills:
  - Autodesk Fusion 360
  - 3D printing
  - Python
  - C++
  - Machine learning
  - Simulation
main-image: /titelbild.png
---

## How it started

I have played competitive table tennis for many years and I coach as well. After a session the balls are along the barriers, under the tables and in the corners, often well over a hundred of them. Collecting them takes a few minutes every time, and nobody likes doing it. At some point I started thinking about what a machine that takes over this job would have to look like.

Before designing anything, I wrote down what the robot has to handle in a real hall. It has to fit under the tables, so it can be 180 mm tall at most. I want to be able to take the container out without lifting the whole robot. And because people are always walking around while the tables are being put away, it has to stop safely even if the camera or the software fails.

On paper, the first version I showed here could do all of that. Then I built a much more accurate simulation, and in there it did not get a single ball into the container. Almost everything about the robot has changed since.

## The design

I kept the idea of the roller. A roller with soft fins picks up the balls and pushes them through a flap into the container. What is new is a second, wider roller in front of it. Before, the balls were lying loose in front of the intake, and in turns 30 to 65% of them rolled away again. The front roller now pulls them in the moment it touches them.

{% include image-gallery.html images="ansicht_vorne.png, ansicht_seite.png" height="300" %}
{% include image-gallery.html images="ansicht_oben.png, ansicht_iso_hinten.png" height="300" %}
{% include caption.html text="The current version from the front, the side, above and behind. The soft parts are blue: the fins of the front roller, the lips on both sides and the small rollers of the rear wheels." %}

Two flexible TPU lips stick out on the left and right. They replaced the folding wedges of the first version and also sweep in balls that lie right against the wall. Driving straight, the robot picks up everything within 27 cm of its centre line.

{% include image-gallery.html images="aufnahme.jpg, aufnahme_unten.jpg" height="300" %}
{% include caption.html text="Left, the new intake with the guard bar in front. Right, both rollers from below, still with the shorter lips and without the bar." %}

The grey bar in front of the roller is there because of a bottle. In the simulation the robot sometimes drove up onto a drinking bottle lying on the floor and got stuck with its front wheels in the air. With the front distance sensor switched off, this happened in 11 out of 24 attempts. With the bar it no longer happens.

The drive has become simpler too. All four wheels used to be connected by timing belts, and they scrubbed sideways across the floor whenever the robot turned. That took a lot of current, and after about 20 minutes the motors would have become too hot. Now only the front wheels are driven. At the back there are omni wheels with small rollers that simply follow along in a turn, so I could leave out the belts between the wheels.

## How the robot finds the balls

The camera sits only 12 cm above the floor, so balls far away are tiny in the image. At 6 m a ball is about 7 pixels wide. My first network often took two balls lying next to each other at that distance for one. The new one looks at the image in finer detail and copes much better.

It is still trained on images I generate myself. The generator now builds entire halls with reflective floors, benches, tables and legs in the picture. I also added everything that makes a real camera worse, such as low light, motion blur and noise. In poor light, the network now finds 92% of the balls up to 3.5 m away. Before, it was 61%.

{% include image-gallery.html images="erkennung.jpg" height="420" %}
{% include caption.html text="Four generated halls seen by the robot. Green circles mark what the new network thinks is a ball. At the bottom right some balls are still bouncing, and it found those too. Far at the back of that image it also marks a few spots where there is no ball." %}

{% include image-gallery.html images="chart_erkennung_en.png" height="440" %}

It now recognises balls that are still rolling as well. It estimates how fast they are and where they will stop, and drives straight there.

The network has never seen a real hall, and that is still the biggest open question. I have prepared for it, though. During a normal run the robot can save its images and learn from them. A ball it missed from four metres away will be recognised at the latest when it gets close. Then its position is known, and it can be marked in the earlier images afterwards.

## Simulating the whole hall

The old simulation only looked at the hall from above and assumed that the intake already worked. The new one calculates the physics as well: every fin, every ball and the friction of the wheels. It runs the same software that will later run on the real robot.

In the very first attempt, 0 out of 45 balls made it into the container. On the way from the roller into the container, the tightest spot was only 35.6 mm wide, and a table tennis ball is 40 mm across. I had missed that in CAD. After I rebuilt the intake, 97.5% of the balls ended up in the container over 200 test runs.

{% include video.html src="rennen.mp4" poster="rennen_poster.jpg" caption="A run with 100 balls at four times the speed (labels in German). Bottom right is the map the robot draws itself with the LiDAR, bottom left the number of balls in the container, orange for the new version and grey for the previous one." %}

After that I worked on speed. The robot used to drive to one ball after another and line up again for each of them. Now it plans one continuous tour through all the balls and drives it in one go, at up to 0.95 m/s. What helped most was a simple thought: every second matters more while there are still many balls on the floor. So it first goes where there are a lot of balls and fetches the single ones at the end.

{% include image-gallery.html images="chart_rennen_en.png" height="460" %}

I measured this in seven halls that I had never used during development, each with 100 balls spread out in four different ways. The median time to collect 95 balls is 1:48 minutes. With the previous version it was 2:31, and the very first one would have needed more than 5 minutes.

{% include image-gallery.html images="wege_en.png" height="560" %}
{% include caption.html text="Two runs in the same hall, the previous version on top and the current one below. The black dot is the start." %}

Balls along the wall are still the hardest. When most of them are there, it takes 2:46 minutes. It collected all 100 balls in 11 out of 28 runs, otherwise one to three were left.

The higher speed brought a new problem. In the runs with people walking through the hall, it first hit legs at up to 0.85 m/s. Now it slows down the closer it gets to someone, and in the contacts that remained it was moving at 0.21 m/s at most. The motors also brake actively now when a sensor fails or someone presses stop. Before, the robot just rolled on. That cut the stopping distance from 69 to 9 cm.

## Weight, stability and battery

With the new intake the robot is 643 mm long, 571 mm wide and still 177 mm tall. By calculation it weighs about 4.6 kg empty and 4.9 kg with 100 balls. It would only tip over beyond roughly 50°. Up to 136 balls fitted into the container in the simulation, but it goes to be emptied at 105 so that nothing jams. The battery holds 60 Wh. A complete clean-up run took 4 to 6 Wh in the simulation, so one charge should be enough for about ten runs.

I have now also calculated the strength of the printed parts. If you drop the robot onto one front wheel from 5 cm, almost the entire body stays below 9 MPa, which PETG handles well. For the side plates of the front roller the calculation was more useful. The first design would have bent by almost 7 mm under load. With a reinforcement it is 0.7 mm.

{% include image-gallery.html images="festigkeit.png" height="380" %}
{% include caption.html text="The body when it lands on the left front wheel, with the deformation exaggerated eight times. Dark means little stress, yellow is 9 MPa." %}

## Electronics and control

There are two computers in the robot. A Raspberry Pi 5 handles the camera, the map and route planning, and a Raspberry Pi Pico 2 handles everything that has to happen in real time: motors, encoders, bumper and shutdown. The emergency stop cuts the motors directly in hardware.

{% include image-gallery.html images="elektrik.png" height="460" %}
{% include caption.html text="Block diagram of power and signals (labels in German). The small motor of the new front roller is still missing from it." %}

I designed my own circuit board for this, 100 × 55 mm, which holds the motor drivers, the current measurement and the Pico. I have not ordered it yet. All the cables are now routed in CAD as well. That is how I noticed that the connectors on my first board could not have been plugged in once it was installed. Now they point upwards.

{% include image-gallery.html images="kabel_oben.jpg, kabel_schraeg.jpg" height="300" %}
{% include caption.html text="The electronics with all cables, from above and diagonally from the front." %}

The wheel speed is controlled 500 times per second. The PI controller is designed by pole cancellation, and a feedforward term from the motor model does most of the work. Pi and Pico talk over a serial link with a checksum. If nothing arrives from the Pi for 250 ms, the robot stops.

{% include image-gallery.html images="drehzahlregelung.png" height="380" %}
{% include caption.html text="Top: a wheel accelerates to 0.3 m/s. Bottom: the motor current (labels in German)." %}

## What comes next

All the numbers on this page come from calculations and simulations. The software has not run on real hardware yet. I am making the parts for the prototype at the Student Project House at ETH.

As soon as it drives, I will first measure how well my assumptions about friction, rubber and motors hold up. Then I will take pictures in several halls and keep training the network with them. And after that it can finally show what it can do after a real training session.
