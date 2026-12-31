# Zero to Hero: Physical AI

Edge AI meets 3D printing.

**Two specialisations. One working prototype.**

This is a set of 24 entry-level, hands-on courses for engineering and management trainees. In each one, a pair teaches a board to recognise a signal, uses the measurements to shape a part, prints that part and tests the finished prototype. After 20 days the pair has a product story backed by test results and a cost estimate.

| | |
|---|---|
| **Length** | 20 days, 2 hours a day, 40 contact hours |
| **Daily rhythm** | 15 min instruction, 90 min building, 15 min review |
| **Team** | Two trainees from different specialisations |
| **Level** | Beginners welcome |
| **Core equipment** | Arduino VENTUNO Q, HP Victus laptop, filament 3D printer |

The day-by-day plan and all 24 course briefs are in the [curriculum outline](CURRICULUM.md).

## What trainees learn

- Run Python and microcontroller sketches on the VENTUNO Q, and log sensor data on the board.
- Label data, keep a separate test set, and compare a simple rule with a nearest-neighbour model.
- Turn measurements into a CAD model, then slice, print and correct the part.
- Assemble a prototype, test it with missing input, and record where it fails.
- Cost the parts and print time in INR, and pitch one use.

## What's in this repo

| Path | What it holds |
|---|---|
| [CURRICULUM.md](CURRICULUM.md) | The shared 20-day plan and all 24 course briefs |
| [core/](core/) | Lessons and starter code that every project uses |
| [projects/](projects/) | One folder per project, for its code, data, CAD and results |

The core lessons and project files are still being built.

## Choose a course

Each course has its own build, kit and Day 20 demo target.

### Robotics

Start with a mechanism that moves, sorts or inspects.

| Course | Suggested pairing | Printed part |
|---|---|---|
| [R01 Colour sorting robot](CURRICULUM.md#r01-colour-sorting-robot) | Production + Computer Science | Two-way chute |
| [R02 Line-following cart](CURRICULUM.md#r02-line-following-cart) | Automotive + Electronics | Adjustable sensor bar |
| [R03 Mini inventory carousel](CURRICULUM.md#r03-mini-inventory-carousel) | Mechanical + Operations Management | Three-pocket tray |
| [R04 Soft object gripper](CURRICULUM.md#r04-soft-object-gripper) | Mechatronics + Instrumentation | Rounded jaw insert |
| [R05 Scanning distance mapper](CURRICULUM.md#r05-scanning-distance-mapper) | Civil + Computer Science | Pivoting sensor cradle |
| [R06 Vibration inspection pod](CURRICULUM.md#r06-vibration-inspection-pod) | Mechanical + Data Science | Clip-on sensor pod |

### Humanoid mechanisms

Explore one human-like capability at a time.

| Course | Suggested pairing | Printed part |
|---|---|---|
| [H01 Expressive robot eyes](CURRICULUM.md#h01-expressive-robot-eyes) | Design Engineering + AI | Linked eye carrier |
| [H02 Gesture-mirroring hand](CURRICULUM.md#h02-gesture-mirroring-hand) | Mechanical + Computer Science | Hinged finger pair |
| [H03 Robot listening head](CURRICULUM.md#h03-robot-listening-head) | Electronics + Acoustics | Rotating head shell |
| [H04 Balance sensing foot](CURRICULUM.md#h04-balance-sensing-foot) | Biomedical + Civil | Four-point model sole |
| [H05 Teaching elbow](CURRICULUM.md#h05-teaching-elbow) | Electrical + Mechanical | Elbow link and pointer |
| [H06 Talking robot face](CURRICULUM.md#h06-talking-robot-face) | IT + Marketing Management | Snap-in face bezel |

### Medical sensor models

Explore sensing for rehabilitation through bench models.

| Course | Suggested pairing | Printed part |
|---|---|---|
| [M01 Grip practice dial](CURRICULUM.md#m01-grip-practice-dial) | Biomedical + Instrumentation | Curved sensor seat |
| [M02 Joint motion tracker](CURRICULUM.md#m02-joint-motion-tracker) | Physiotherapy Technology + Electronics | Keyed IMU holder |
| [M03 Tremor signal explorer](CURRICULUM.md#m03-tremor-signal-explorer) | Biotechnology + AI | Sensor sleeve for a test handle |
| [M04 Seat pressure demonstrator](CURRICULUM.md#m04-seat-pressure-demonstrator) | Materials + Biomedical | Sensor positioning grid |
| [M05 Optical pulse simulator](CURRICULUM.md#m05-optical-pulse-simulator) | Electronics + Biotechnology | Light-blocking shroud |
| [M06 Breathing motion model](CURRICULUM.md#m06-breathing-motion-model) | Instrumentation + Mechanical | Adjustable target bracket |

### Disability access

Design for more ways to communicate and control objects.

| Course | Suggested pairing | Printed part |
|---|---|---|
| [A01 Single-switch communicator](CURRICULUM.md#a01-single-switch-communicator) | Computer Science + Product Management | Wide switch paddle |
| [A02 Visual door chime](CURRICULUM.md#a02-visual-door-chime) | Electrical + IT | Diffusing light hood |
| [A03 Tactile label reader](CURRICULUM.md#a03-tactile-label-reader) | Industrial Design + Computer Science | Raised symbol tiles |
| [A04 Accessible joystick](CURRICULUM.md#a04-accessible-joystick) | Mechanical + IT | Enlarged joystick cap |
| [A05 Tabletop reach coach](CURRICULUM.md#a05-tabletop-reach-coach) | Civil + AI | Three target rings |
| [A06 Object return reminder](CURRICULUM.md#a06-object-return-reminder) | Electronics + Operations Management | Divided return tray |

## What each pair takes home

Code, labelled trials, CAD, the print file, a cost sheet and a demo report.

## Before day one

1. **Choose a partner** from a different specialisation. One leads the build while the other checks assumptions, records evidence and estimates costs. Switch daily. Both partners code, print and test.
2. **Preinstall the software:** Python, a starter classifier, CAD and the approved slicer.
3. **Check the hardware before enrolment:** board image, supported power supply, storage, cooling, USB peripherals, sensor voltage levels and separate actuator power.
4. **Order the extra kit** listed for the course, with compatible interfaces, power, leads, fasteners and filament.
5. **Schedule shared equipment.** Allow one active pair per board and laptop, and stagger cohorts if there is a single kit. Queue longer supervised prints between sessions, and prepare spare parts for retries.

Board reference: [Arduino VENTUNO Q documentation](https://docs.arduino.cc/hardware/ventuno-q)

## Safety and limits

- These are bench prototypes only. Use fixtures or simulated inputs.
- They are not for patient use, diagnosis, personal safety reliance or load-bearing trials.
- Use the printer-specific slicer profile and the supervised print queue.
- Demo targets are learning goals, not product claims. Before any pilot, review failure cases, user feedback, affordability and accessible alternatives.
- Medical and assistive concepts need appropriate professional review and validation before real use.
