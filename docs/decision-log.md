# Decision log

## D-001 — Start with the sensing system, not the robot hand (10 Dec 2026)

**Background: why I first chose a robot arm**
In late November 2026 I set out to build a flagship portfolio project for a medtech/neurotech career. My first plan (repo emg-robot-arm) was an EMG-controlled 3D-printed robot arm, documented like a medical device with requirements, a risk file and traceable verification tests. It suited my background: a mechatronics degree, strong CAD and 3D printing, and a previous LabVIEW/myRIO gripper project. A moving robot is also easy to show in a video.

On 2 Dec I narrowed it to a desk-mounted forearm and hand: six STS3215 servos (five fingers and a wrist) driving a tendon hand, controlled by two MyoWare 2.0 channels with proportional open/close and a hardware e-stop.

**What I had done by 10 Dec:** Bought the sensing and bench parts (MyoWare 2.0, Link Shield, electrodes, ESP32-S3-DevKitC-1, breadboard, soldering kit). I already owned an Analog Discovery 2. I had run an EMG filtering script on a public dataset and bench-checked the AD2. I had not bought servos or servo power parts, and nothing was wired or built.

**Why I reconsidered:**
Before spending more, I looked at where my hours would actually go and what my target employers work on.
- In a tendon hand, most of the effort is mechanical: joint clearances, tendon routing and slip, return springs and servo packaging. That is real work, but it is not what medtech and neurotech teams are hiring for.
- Companies like Epiminder, Seer Medical and Cochlear work on measuring very small signals reliably, firmware with predictable timing, and proving a device works with test data. Graduate roles often start in test and V&V.
- My plan already had a custom EMG front-end board as a later version. That board is the part closest to those jobs, so it made sense to bring it forward.

**Options considered:**
1. Continue with the 6-servo EMG hand.
2. Build a wireless biopotential acquisition system with my own front-end PCB, benchmarked against the MyoWare on an automated AD2 test bench (this repo).
3. Build a force-sensing precision insertion stage (a small linear axis with a load cell).

**Decision:** Option 2.

**Why:**
- It targets the skills I want to be hired for: low-noise analog design, embedded firmware, automated hardware testing and risk documentation.
- Every part I've bought is reused. The MyoWare becomes the commercial benchmark for my own board.
- It avoids the servo power order (about A$132) and the remaining servos.
- It's what I'm most motivated to work on and finish, which matters more than anything for a project I build alongside job hunting.

**What I'm giving up:**
- A physical moving demo. A virtual hand on screen replaces it.
- Motor control and mechanism design in this project. A 3D-printed wearable enclosure is the main mechanical work instead.

**Consequences:**
- No motors in this project. The output is a wireless stream that drives a virtual hand. It's designed so a physical gripper or arm could use the same stream later.
- The insertion stage is parked, not cancelled. I'll revisit it after Stage 2.
- New hazard to assess: a battery worn on the arm, and the rule that it is never charged while worn.

**What would make me revisit the EMG robot arm:** a role or employer that clearly values mechanism design and motor control over sensing, or the Stage 2 board stalling badly. Or deciding to integrate my EMG-interface into a real world hand/arm.