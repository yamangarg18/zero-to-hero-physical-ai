# Zero to Hero: Physical AI

Edge AI meets 3D printing.

**Two specialisations. One working prototype.**

Build a working physical AI prototype in 20 days, starting as a beginner. You and a partner from a different field teach a board to recognise a signal, use your measurements to shape a part, print it, and test what you made.

There are 24 projects to choose from, in robotics, humanoid mechanisms, medical sensor models and disability access. All of them follow the same 20-day plan, so once you know one, you can find your way around the rest.

> **Status:** in development. The curriculum and project briefs are ready to read. The lessons, starter code and CAD files are still being built.

| | |
|---|---|
| **Length** | 20 days, 2 hours a day, 40 contact hours |
| **Daily rhythm** | 15 min instruction, 90 min building, 15 min review |
| **Team** | Two trainees from different specialisations |
| **Level** | Beginners welcome |
| **Core equipment** | Arduino VENTUNO Q, HP Victus laptop, filament 3D printer |

## Start here

**If you're a trainee**

1. Pick a project from [the list below](#choose-a-project) with a partner from a different specialisation.
2. Read its brief for the kit, the project work and the Day 20 demo target.
3. Follow the [20-day plan](CURRICULUM.md#the-20-day-plan).

**If you're running the course**

1. Work through [Before day one](#before-day-one).
2. Read [Safety and limits](#safety-and-limits) with every pair before they build.

**If you're helping to build this repo**

See [How to contribute](#how-to-contribute).

## The 20 days at a glance

| Days | Unit | What the pair does |
|---|---|---|
| 1 to 4 | Bring the board to life | Define the task, run the first code and log a sensor sample |
| 5 to 8 | Teach it to recognise patterns | Record and label data, then build a simple rule and a model |
| 9 to 12 | Turn readings into dimensions | Compare the two methods, then measure and model the part |
| 13 to 16 | Print and assemble | Print a test piece, correct the fit, print the part and assemble |
| 17 to 20 | Test the product idea | Test, record failures, cost it in INR, demonstrate and pitch |

## What you will learn

- Run Python and microcontroller sketches on the VENTUNO Q, and log sensor data on the board.
- Label data, keep a separate test set, and compare a simple rule with a nearest-neighbour model.
- Turn measurements into a CAD model, then slice, print and correct the part.
- Assemble a prototype, test it with missing input, and record where it fails.
- Cost the parts and print time in INR, and pitch one use.

## Choose a project

Each project has its own build, kit and Day 20 demo target. Select one to read its brief.

### Robotics

Start with a mechanism that moves, sorts or inspects.

| Project | Suggested pairing | Printed part |
|---|---|---|
| [R01 Colour sorting robot](CURRICULUM.md#r01-colour-sorting-robot) | Production + Computer Science | Two-way chute |
| [R02 Line-following cart](CURRICULUM.md#r02-line-following-cart) | Automotive + Electronics | Adjustable sensor bar |
| [R03 Mini inventory carousel](CURRICULUM.md#r03-mini-inventory-carousel) | Mechanical + Operations Management | Three-pocket tray |
| [R04 Soft object gripper](CURRICULUM.md#r04-soft-object-gripper) | Mechatronics + Instrumentation | Rounded jaw insert |
| [R05 Scanning distance mapper](CURRICULUM.md#r05-scanning-distance-mapper) | Civil + Computer Science | Pivoting sensor cradle |
| [R06 Vibration inspection pod](CURRICULUM.md#r06-vibration-inspection-pod) | Mechanical + Data Science | Clip-on sensor pod |

### Humanoid mechanisms

Explore one human-like capability at a time.

| Project | Suggested pairing | Printed part |
|---|---|---|
| [H01 Expressive robot eyes](CURRICULUM.md#h01-expressive-robot-eyes) | Design Engineering + AI | Linked eye carrier |
| [H02 Gesture-mirroring hand](CURRICULUM.md#h02-gesture-mirroring-hand) | Mechanical + Computer Science | Hinged finger pair |
| [H03 Robot listening head](CURRICULUM.md#h03-robot-listening-head) | Electronics + Acoustics | Rotating head shell |
| [H04 Balance sensing foot](CURRICULUM.md#h04-balance-sensing-foot) | Biomedical + Civil | Four-point model sole |
| [H05 Teaching elbow](CURRICULUM.md#h05-teaching-elbow) | Electrical + Mechanical | Elbow link and pointer |
| [H06 Talking robot face](CURRICULUM.md#h06-talking-robot-face) | IT + Marketing Management | Snap-in face bezel |

### Medical sensor models

Explore sensing for rehabilitation through bench models.

| Project | Suggested pairing | Printed part |
|---|---|---|
| [M01 Grip practice dial](CURRICULUM.md#m01-grip-practice-dial) | Biomedical + Instrumentation | Curved sensor seat |
| [M02 Joint motion tracker](CURRICULUM.md#m02-joint-motion-tracker) | Physiotherapy Technology + Electronics | Keyed IMU holder |
| [M03 Tremor signal explorer](CURRICULUM.md#m03-tremor-signal-explorer) | Biotechnology + AI | Sensor sleeve for a test handle |
| [M04 Seat pressure demonstrator](CURRICULUM.md#m04-seat-pressure-demonstrator) | Materials + Biomedical | Sensor positioning grid |
| [M05 Optical pulse simulator](CURRICULUM.md#m05-optical-pulse-simulator) | Electronics + Biotechnology | Light-blocking shroud |
| [M06 Breathing motion model](CURRICULUM.md#m06-breathing-motion-model) | Instrumentation + Mechanical | Adjustable target bracket |

### Disability access

Design for more ways to communicate and control objects.

| Project | Suggested pairing | Printed part |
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
4. **Order the extra kit** listed for the project, with compatible interfaces, power, leads, fasteners and filament.
5. **Schedule shared equipment.** Allow one active pair per board and laptop, and stagger cohorts if there is a single kit. Queue longer supervised prints between sessions, and prepare spare parts for retries.

Board reference: [Arduino VENTUNO Q documentation](https://docs.arduino.cc/hardware/ventuno-q)

## Safety and limits

- These are bench prototypes only. Use fixtures or simulated inputs.
- They are not for patient use, diagnosis, personal safety reliance or load-bearing trials.
- Use the printer-specific slicer profile and the supervised print queue.
- Demo targets are learning goals, not product claims. Before any pilot, review failure cases, user feedback, affordability and accessible alternatives.
- Medical and assistive concepts need appropriate professional review and validation before real use.

## What's in this repo

| Path | What it holds |
|---|---|
| [CURRICULUM.md](CURRICULUM.md) | The shared 20-day plan and all 24 course briefs |
| [core/](core/) | Lessons and starter code that every project uses |
| [projects/](projects/) | One folder per project, for its code, data, CAD and results |

## How to contribute

1. Pick one project folder in [projects/](projects/), or one unit in [core/](core/).
2. Put anything that every project needs in `core/`. Put anything specific to one project in its own folder.
3. Test code on a real board, and prints on a real printer, before you tick the item in the project's checklist.
4. Record what failed as well as what worked. The misses are part of the lesson.
5. Keep out anything trainees shouldn't see, such as answer keys, private costs or personal data. It stays in the repo's history even after you delete it.
