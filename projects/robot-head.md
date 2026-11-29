---
layout: page
title: The Little Robot Project
permalink: /projects/robot-head/
description: "A custom-built robot exploring vision, movement and learning: a Raspberry Pi 4 and Pico pan-tilt camera head, on 3D-printed parts designed with Claude, learning about its own movement."
---

*A custom-built robot exploring vision, movement and learning.*

<div class="latest-update" markdown="1">
**Latest update — 29 November 2026**

Measuring rather than guessing. The camera's real geometry turned out to
differ from what I'd assumed, which explains some of the discrepancies I'd
been seeing. In a settling test, 23 of 24 moves had settled by 650 ms, but
one small move was still drifting at 850 ms, so I haven't picked a
settling time yet.
[More below](#measuring-how-long-the-head-takes-to-settle).
</div>

<img src="/assets/robot-head/rig.jpg"
     alt="The pan-tilt camera head on its printed base, wired to a Raspberry Pi Pico on a breadboard and a Raspberry Pi 4 in its case"
     class="talk-photo">

I've been working on a little robotic head, built around a Raspberry Pi 4,
a Pi Pico, a camera and a couple of servos.

The idea is to build something that can learn about its own movement and
how that movement affects what it sees.

I'm not particularly interested in just bolting an existing AI model onto a
robot and asking it to do things. What I'd really like to explore is
whether I can get a small robot to learn some of the basics for itself,
using its own sensors and experience.

It's very much a work in progress, and there's still a fair bit to figure
out. But it's been an interesting project so far, not least because I've
discovered that getting a robot to move is one thing, and getting it to
understand what that movement actually did is quite another.

## The build

The current setup consists of:

- Raspberry Pi 4 Model B (2GB)
- Raspberry Pi Pico
- Arducam Camera Module 3
- Two SG90 servos
- A 3D-printed pan and tilt assembly

The Pi handles the camera and the higher-level processing, while the Pico
takes care of the servo control.

I wanted to keep the servo control separate from the main Pi, partly
because it makes the timing more predictable and partly because it gives me
a little more flexibility as the project develops.

The servos have their own power supply, with a common ground between the
Pico and the servo supply.

The head itself is 3D printed. I used Claude to help with the CAD work,
then exported the parts into Cura and printed them.

<div class="photo-row">
  <img src="/assets/robot-head/printing.jpg" alt="Printing the first parts on the printer bed">
  <img src="/assets/robot-head/prints-on-bed.jpg" alt="Printed parts with their supports, still on the bed">
  <img src="/assets/robot-head/parts.jpg" alt="The printed yoke and camera mount, with the pan servo fitted into the base">
</div>

There were a few lessons along the way.

One of the more annoying discoveries was that the output shaft on the SG90
isn't centred in the way I'd assumed. It's offset by around 5.5mm.

I'd modelled the servo as though the shaft was symmetrical, which meant the
pivot points in my design weren't quite where they needed to be. The parts
looked fine in the CAD assembly and passed my clash checks, but when I
actually put everything together, the mechanism jammed.

A good reminder that a model can look perfectly sensible on screen and
still be wrong in the real world!

The corrected parts are free to print:
[base plinth](/assets/robot-head/base-plinth.stl) ·
[yoke](/assets/robot-head/yoke.stl) ·
[tilt camera mount](/assets/robot-head/tilt-camera-mount.stl) (STL)

## Getting the camera moving

Once the head was assembled, I started working on the camera and servo
control.

The first version was fairly straightforward. The Pi looked for movement in
the camera image, calculated where it was happening and sent a command to
the Pico to move the head.

The Pico now runs a non-blocking servo ramp, so it can move towards a target
without stopping everything else while it does so.

I started with a simple saccadic approach: look, move, stop, and look
again.

<video class="clip" controls muted playsinline preload="metadata"
       poster="/assets/robot-head/tracking-first-poster.jpg">
  <source src="/assets/robot-head/tracking-first.mp4" type="video/mp4">
</video>

*The first version: look, move, stop, look again.*

That worked, but I wanted to see whether I could get something a little
more continuous.

The next version looked at the movement between frames and used that
information to keep track of what was happening while the head was moving.

This is where things started to get interesting.

## The problem with watching yourself move

When a camera moves, everything in the scene appears to move in the
opposite direction.

If the robot sees a hand moving across the image, it needs to work out
whether the hand actually moved, whether the camera moved, or whether both
happened at the same time.

Otherwise, it ends up chasing its own movement.

I started looking at this using a concept called reafference cancellation.
In simple terms, the robot uses information about its own movement to
estimate how much of the change in its vision was caused by that movement.

The first version used a fixed conversion between servo movement and image
movement.

That was useful, but it wasn't quite enough. The servos don't necessarily
move exactly as commanded, and the camera doesn't always behave quite as
neatly as the maths suggests.

I changed the tracking loop so that it used the measured image shift rather
than simply trusting the predicted shift. It also corrected from where the
head actually was, rather than where it had been told to go.

That made a noticeable difference.

<video class="clip" controls muted playsinline preload="metadata"
       poster="/assets/robot-head/tracking-continuous-poster.jpg">
  <source src="/assets/robot-head/tracking-continuous.mp4" type="video/mp4">
</video>

*After the changes: tracking continuously, without stopping to look.*

The loop is now running at around ten updates per second, using a
low-resolution camera stream. The camera can provide a much faster stream
than that, but the whole process involves capturing frames, processing
them, communicating with the Pico and deciding what to do next.

There's still room to improve the speed, but it's already a useful little
system.

## Trying to understand the movement

The next problem was working out how much the camera should move in
response to a command.

I'd originally been using a value of around 5.97 pixels per degree on the
low-resolution image. That was based on an earlier calibration.

As I started measuring things more carefully, it became clear that the
value wasn't quite right.

Part of the discrepancy appears to come from the camera's actual optical
geometry. The effective focal length looks to be closer to around 400
pixels on the low-resolution stream, rather than the value I'd originally
assumed.

That changes the relationship between angular movement and image
displacement.

I've also been looking at the servo response itself. Small commands don't
always produce a neat, proportional movement. Sometimes the head barely
moves, sometimes it moves more than expected, and sometimes it takes longer
than I'd like to settle.

That's not necessarily a fault in the controller. It may be a combination
of the servo, the mechanical arrangement, the camera position and the way
I'm measuring the movement.

So I've been trying to separate those things rather than just changing
values until it looks right.

## Measuring how long the head takes to settle

One of the more recent experiments was to measure how much the camera image
continued to move after a command had been issued.

The idea was to establish how long I should wait before taking another
measurement.

I didn't want to simply pick a settling time because it seemed reasonable.
I wanted to measure it.

I set up a fixed scene, took a reference image, moved the head and then
measured the displacement over time against that original reference.

This is important because repeatedly comparing one frame with the previous
frame can allow measurement errors to accumulate. Using the same reference
avoids that particular problem.

The results were quite interesting.

Most of the movements had settled very quickly, but there was one small
movement that continued to drift for much longer than the others.

At 650 milliseconds, 23 of the 24 movements were within around 0.11 pixels
of their final position. But the remaining movement was still outside my
pre-defined settling threshold, even at 850 milliseconds.

So I haven't yet selected a settling time for the calibration and learning
measurements.

It would be tempting to ignore that one movement and declare the test
successful, but that wouldn't really tell me what I need to know. If the
robot is going to learn from its own movement, I need to understand the
awkward cases as well as the easy ones.

## Where things stand

At the moment, the robot can:

- Detect movement in the camera image
- Move its head to follow that movement
- Measure the image displacement caused by its own movement
- Use that measured displacement to improve the tracking behaviour

The camera setup is now much more stable than it was during the earlier
experiments, and I've been able to get repeatable measurements from a fixed
scene.

I've also found that the camera's actual geometry differs from my original
assumptions, which explains some of the discrepancies I was seeing.

But I haven't yet demonstrated that the robot is learning a better model of
its own movement.

That's the next step.

## What's next?

The next stage is to get the calibration and settling measurements into a
state I'm happy with, then compare a few different control approaches.

The important test is whether the robot can predict how much its camera
will move, observe what actually happened, and use the difference to
improve its next prediction.

I want to compare that against a simple controller that doesn't learn,
using the same movements and conditions.

If the learned approach can reduce its prediction error on data it hasn't
already seen, then I'll have something much more interesting than a camera
that follows movement.

I'll have the beginnings of a robot that is learning about its own body
through experience.

And that's really what this project is about.

<details class="tech-notes">
  <summary>Technical notes, for anyone who wants the detail</summary>
  <p>From the move to continuous tracking, November 2026:</p>
  <ul>
    <li><strong>Firmware.</strong> The Pico originally set the servo, waited out the move, then replied, leaving the Pi idle through every move. It now runs a 100 Hz ramp loop and polls the serial port without blocking: a command sets a target and returns at once, and the reply carries a moving flag.</li>
    <li><strong>Cancelling its own movement.</strong> Cancelling with the <em>predicted</em> image shift failed when it was needed most, because servos lag their commands most when moving fastest. It now cancels with the shift <em>measured</em> between frames by phase correlation, and keeps the prediction only as a learning signal. That removed a 0.2-second settle pause that had been about two-thirds of every cycle.</li>
    <li><strong>Correcting from the actual position.</strong> Corrections had been added to the commanded target, which could run up to 15° ahead of the servo, guaranteeing overshoot. Pointing error per cycle, in degrees, before and after:</li>
  </ul>
<pre>Before:  -7.9  -5.9  -5.0  -4.6  -7.3  -4.3  -6.1  -9.9 … +12.3  +9.9  +8.9
After:  -17.3 -14.9 -13.5  -7.0  -2.1  +4.4  +2.3</pre>
  <p>Before, the error held roughly steady, flipped sign at the turnaround and held again: orbiting rather than converging. After, it decays, overshoots slightly, then settles.</p>
  <p>At that point the loop ran at about 10 updates a second, up from under 4, with about 100 ms between seeing and acting and proportional-only control. The idea of cancelling your own movement comes from biology: von Holst and Mittelstaedt's reafference principle, 1950.</p>
</details>
