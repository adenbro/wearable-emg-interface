# Wearable EMG Interface

Wireless 2-channel biopotential DAQ (custom KiCad AFE PCB + ESP32-S3) with an automated Analog Discovery 2 verification bench, ISO 14971-style risk file, and real-time virtual hand interface.

## What this is
A wearable device that reads the electrical signals from my forearm muscles (EMG), cleans them up and processes them in real time on an ESP32-S3, and streams them wirelessly to my laptop, where they drive a virtual hand. I'm designing my own 2-channel analog front-end PCB in a 3D-printed enclosure and benchmarking it against a commercial sensor (MyoWare 2.0). Both boards will be tested on the same automated test bench to measure noise floor, 50 Hz mains rejection, bandwidth and latency.

## Why I'm building it
I want to work in medical devices and neurotech. The difficult engineering problems there are measuring microvolt signals reliably, writing firmware with predictable timing, and proving a device works with real, repeatable test data. This project lets me practise all three, documented the way a regulated device would be with an ISO 14971-style risk file and verification tests traced back to requirements, so I can learn the same structure regulated device teams use.

## Where it came from
I first planned a 6-servo, tendon-driven, EMG-controlled robot hand and ordered the initial sensing parts for it. Before building anything, I stepped back and researched where my hours would be spent: most of the work on a multi-finger hand would be 3D-printed joint tolerances and tendon routing, rather than low-noise electronics, firmware, and verification, and therefore decided the sensing side was the better place to start. It is where the engineering is hardest and most relevant to the jobs I'm aiming for. The output stream is designed so it could later drive a real gripper or arm without changing the sensing hardware. I also already had an Analog Discovery 2 on hand which made it practical to build a Python-driven hardware test rig.

## Plan
- **Stage 1 (Dec 2026 – Jan 2027):** MyoWare 2.0 + battery-powered ESP32-S3, real-time filtering, wireless streaming, an automated AD2 test bench, and a first virtual hand demo.
- **Stage 2 (Feb – May 2027):** My own 2-channel front-end PCB (rev 1 and rev 2) in a 3D-printed wearable enclosure, tested head-to-head against the MyoWare.
- **Stage 3 (later):** More channels, gesture recognition, and EEG experiments.

## Status
Stage 1 hardware is on the bench (MyoWare 2.0 + Link Shield, ESP32-S3-DevKitC-1, surface electrodes, soldering setup, and an Analog Discovery 2). Nothing is wired, built, or tested yet—first step is capturing a clean baseline EMG signal and building the AD2 test jig.

## Safety
Whenever electrodes are on a person, everything connected runs on battery only. The wearable is never charged while it's worn. This is a personal engineering project, not a medical device.
