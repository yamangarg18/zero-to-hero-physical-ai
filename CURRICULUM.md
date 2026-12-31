# Curriculum outline

All 24 courses follow the same 20-day plan. Five days change with the project: Days 5, 10, 11, 12 and 15, shown in bold below. Each [course brief](#course-briefs) says what happens on those days.

For the course list, setup and safety limits, see the [README](README.md).

## Time

| Part of the day | Per day | Over 20 days |
|---|---|---|
| Instruction | 15 min | 5 hours |
| Building | 90 min | 30 hours |
| Review | 15 min | 5 hours |
| **Total** | **2 hours** | **40 hours** |

Partners swap the builder and reviewer roles daily.

## The 20-day plan

### Unit 1: Bring the board to life (Days 1 to 4)

| Day | Work |
|---|---|
| 1 | Sketch the task and define one failure case. |
| 2 | Boot VENTUNO Q and run a Python example. |
| 3 | Run a microcontroller LED sketch. Check I/O levels. |
| 4 | Connect the input and log a sample on the board. |

**The pair should have:** a logged sample from the course's own sensor or input.

### Unit 2: Teach it to recognise patterns (Days 5 to 8)

| Day | Work |
|---|---|
| 5 | **Record the course data.** |
| 6 | Label examples and reserve a separate test set. |
| 7 | Build a threshold rule. Record its mistakes. |
| 8 | Fit a nearest-neighbour model on the board. |

**The pair should have:** labelled examples, a separate test set and two methods to compare.

### Unit 3: Turn readings into dimensions (Days 9 to 12)

| Day | Work |
|---|---|
| 9 | Compare both methods on unseen samples. |
| 10 | **Use the better method to drive the course's response.** |
| 11 | **Take the measurement that sizes the part.** |
| 12 | **Model the part in CAD on the Victus.** |

**The pair should have:** a comparison on unseen samples, a working response and a CAD model.

### Unit 4: Print and assemble (Days 13 to 16)

| Day | Work |
|---|---|
| 13 | Export STL, slice a fit coupon and check the preview. |
| 14 | Transfer via supported media and print the coupon. |
| 15 | **Correct the fit and print the part.** |
| 16 | Assemble and verify clearance with power off. |

**The pair should have:** a printed, fitted part in an assembled prototype.

### Unit 5: Test the product idea (Days 17 to 20)

| Day | Work |
|---|---|
| 17 | Run the integrated build. Test missing input. |
| 18 | Run the Day 20 demo target as a rehearsal and record misses. |
| 19 | Revise one feature. Cost parts and print time in INR. |
| 20 | Demonstrate, share test results and pitch one use. |

**The pair should have:** demo results, a list of misses, a cost sheet and a pitch.

## From data to print

1. Export the measured dimensions from the board as CSV.
2. Enter them in the CAD model on the Victus.
3. Slice the STL for the actual printer.
4. Transfer the reviewed job by supported USB, card or network. The printer controls motion.

## Final submission

- [ ] Code
- [ ] Labelled trials
- [ ] CAD
- [ ] Print file
- [ ] Cost sheet in INR
- [ ] Demo report, with results against the demo target and recorded misses

## Course briefs

Every kit list is in addition to the board, laptop and 3D printer. Allow for compatible interfaces, power, leads, fasteners and filament.

## Robotics

### R01 Colour sorting robot

Could a small workshop separate mixed parts without a conveyor? Build a gravity-fed sorter that learns two colours and diverts uncertain pieces for inspection.

- **Suggested pairing:** Production + Computer Science
- **Extra kit:** RGB sensor, micro servo, driver and external supply.
- **Demo target:** Route 18 of 20 shuffled discs correctly and hold three unfamiliar samples.

| Day | Project work |
|---|---|
| 5 | Record colour readings from red and blue discs. |
| 10 | Use the better method to route the disc or hold it for review. |
| 11 | Measure: disc diameter and gate clearance. |
| 12 and 15 | Model, then print, the two-way chute. |

### R02 Line-following cart

Turn a strip of tape into a delivery route. Learn why moving a sensor a few millimetres can make a cart lose a corner.

- **Suggested pairing:** Automotive + Electronics
- **Extra kit:** Two geared motors, wheels, motor driver, battery, IR array and stop switch.
- **Demo target:** Finish four of five tabletop mat routes and stop at every missing line.

| Day | Project work |
|---|---|
| 5 | Record reflectance on tape, bends and bare floor. |
| 10 | Use the better method to steer left, steer right or stop on lost tape. |
| 11 | Measure: best sensor height from a spacer trial. |
| 12 and 15 | Model, then print, the adjustable sensor bar. |

### R03 Mini inventory carousel

Bring the right component to the assembler. Build a rotating parts tray that reads a label and checks the selected compartment.

- **Suggested pairing:** Mechanical + Operations Management
- **Extra kit:** USB camera, positional servo with driver and supply, printed labels.
- **Demo target:** Present the requested pocket in 9 of 10 trials and reject a covered label.

| Day | Project work |
|---|---|
| 5 | Record images of three bin symbols. |
| 10 | Use the better method to index to the selected pocket after confirmation. |
| 11 | Measure: camera field width and pocket spacing. |
| 12 and 15 | Model, then print, the three-pocket tray. |

### R04 Soft object gripper

A sponge and a paper cup need different handling. Build a tabletop gripper that senses contact before it crushes a sample.

- **Suggested pairing:** Mechatronics + Instrumentation
- **Extra kit:** Force pad, divider, micro servo, driver and supply.
- **Demo target:** Hold 8 of 10 foam samples for five seconds without visible dents.

| Day | Project work |
|---|---|
| 5 | Record force traces for empty, foam and cup trials. |
| 10 | Use the better method to pause closure on contact with a travel limit. |
| 11 | Measure: sample width and measured pad compression. |
| 12 and 15 | Model, then print, the rounded jaw insert. |

### R05 Scanning distance mapper

Make a tabletop landscape appear on screen. Sweep a range sensor across a model room and see which corners disappear from view.

- **Suggested pairing:** Civil + Computer Science
- **Extra kit:** Time-of-flight sensor, positional servo, driver and supply.
- **Demo target:** Locate 8 of 10 blocks within one marked sector and flag a disconnected sensor.

| Day | Project work |
|---|---|
| 5 | Record distance sweeps of open and blocked sectors. |
| 10 | Use the better method to plot occupied sectors and flag missing returns. |
| 11 | Measure: clear sweep angle measured beside the frame. |
| 12 and 15 | Model, then print, the pivoting sensor cradle. |

### R06 Vibration inspection pod

Listen to a model machine through its casing. Give a maintenance team a local display that distinguishes two operating speeds.

- **Suggested pairing:** Mechanical + Data Science
- **Extra kit:** Digital accelerometer, enclosed two-speed fan and mounting tape.
- **Demo target:** Label 17 of 20 fresh windows correctly after remounting the pod.

| Day | Project work |
|---|---|
| 5 | Record vibration windows at off, low and high settings. |
| 10 | Use the better method to display the speed class and uncertain readings. |
| 11 | Measure: flat mounting area and repeatable sensor orientation. |
| 12 and 15 | Model, then print, the clip-on sensor pod. |

## Humanoid mechanisms

### H01 Expressive robot eyes

Can a robot show where it is looking without speaking? Make a pair of eyes follow a coloured card and return to centre when it disappears.

- **Suggested pairing:** Design Engineering + AI
- **Extra kit:** USB camera, two micro servos, driver and supply.
- **Demo target:** Match 9 of 10 target positions and centre on all three blank scenes.

| Day | Project work |
|---|---|
| 5 | Record card images across three viewing zones. |
| 10 | Use the better method to aim both eyes or return to neutral. |
| 11 | Measure: camera coverage and trial linkage travel. |
| 12 and 15 | Model, then print, the linked eye carrier. |

### H02 Gesture-mirroring hand

Translate a simple gesture into movement. A two-finger robotic hand copies a model hand while learners explore tendon travel and grip limits.

- **Suggested pairing:** Mechanical + Computer Science
- **Extra kit:** USB camera, cord, elastic, two servos, driver and supply.
- **Demo target:** Reproduce 12 of 15 poses without a tendon snag.

| Day | Project work |
|---|---|
| 5 | Record images of open, closed and pointing cut-outs. |
| 10 | Use the better method to replay a bounded finger pose. |
| 11 | Measure: cord travel between the tested end positions. |
| 12 and 15 | Model, then print, the hinged finger pair. |

### H03 Robot listening head

Give a desk robot a sense of direction. Compare two microphone levels and watch a small head turn towards a sound source.

- **Suggested pairing:** Electronics + Acoustics
- **Extra kit:** Stereo USB microphone, test speaker, servo with driver and supply.
- **Demo target:** Choose the correct side for 8 of 10 tones and stay still in silence.

| Day | Project work |
|---|---|
| 5 | Record left and right channel levels from test tones. |
| 10 | Use the better method to turn towards the louder side or stay still. |
| 11 | Measure: microphone clearance and useful pan range. |
| 12 and 15 | Model, then print, the rotating head shell. |

### H04 Balance sensing foot

Show why a humanoid shifts weight before a step. Move a small weight across a model sole and reveal the changing load on screen.

- **Suggested pairing:** Biomedical + Civil
- **Extra kit:** Four force pads, resistors, USB ADC and small weights.
- **Demo target:** Identify the loaded quadrant in 16 of 20 placements. Use model loads only.

| Day | Project work |
|---|---|
| 5 | Record corner loads under marked test weights. |
| 10 | Use the better method to highlight heel, toe or side loading. |
| 11 | Measure: pad spacing that separates the load zones. |
| 12 and 15 | Model, then print, the four-point model sole. |

### H05 Teaching elbow

Record a movement once and teach a model arm to repeat it. Compare the requested angle with the motion the linkage actually delivers.

- **Suggested pairing:** Electrical + Mechanical
- **Extra kit:** Rotary encoder, feedback servo, driver, supply and protractor.
- **Demo target:** Reach four of five marks within 5 degrees in two consecutive runs.

| Day | Project work |
|---|---|
| 5 | Record angle sequences from slow and fast knob turns. |
| 10 | Use the better method to replay the selected motion within fixed stops. |
| 11 | Measure: link length and measured safe angular span. |
| 12 and 15 | Model, then print, the elbow link and pointer. |

### H06 Talking robot face

Make a robot speak with light. Convert the rhythm of recorded speech into animated mouth shapes for a classroom storytelling companion.

- **Suggested pairing:** IT + Marketing Management
- **Extra kit:** USB microphone, speaker and USB LED matrix.
- **Demo target:** Match 16 of 20 labelled sound segments and blank the mouth in silence.

| Day | Project work |
|---|---|
| 5 | Record audio levels for silence, soft and loud syllables. |
| 10 | Use the better method to select a mouth pattern without saving speech. |
| 11 | Measure: visible display area at the chosen viewing angle. |
| 12 and 15 | Model, then print, the snap-in face bezel. |

## Medical sensor models

> Bench models only. No patient use, diagnosis or personal safety reliance. Concepts need appropriate professional review and validation before real use.

### M01 Grip practice dial

Make tiny changes in squeeze visible. Design a desk dial that shows three levels of pressure applied by a spring clamp.

- **Suggested pairing:** Biomedical + Instrumentation
- **Extra kit:** Force pad, resistor, spring clamp and spacers.
- **Demo target:** Classify 13 of 15 clamp settings after removing and replacing the pad.

| Day | Project work |
|---|---|
| 5 | Record pad values at three clamp settings. |
| 10 | Use the better method to show a low, medium or high band. |
| 11 | Measure: seat curvature that reduces reading scatter. |
| 12 and 15 | Model, then print, the curved sensor seat. |

### M02 Joint motion tracker

Turn a model hinge into a movement diary. Show how sensor placement changes the angle reported during a practice movement.

- **Suggested pairing:** Physiotherapy Technology + Electronics
- **Extra kit:** Digital IMU, model hinge and protractor.
- **Demo target:** Count 9 of 10 full arcs and exclude five partial movements.

| Day | Project work |
|---|---|
| 5 | Record tilt readings at marked hinge angles. |
| 10 | Use the better method to count completed arcs and indicate partial arcs. |
| 11 | Measure: mounting offset measured at the zero mark. |
| 12 and 15 | Model, then print, the keyed IMU holder. |

### M03 Tremor signal explorer

Separate a slow sweep from a rapid oscillation on a model handle. Learn what an accelerometer can reveal and where its evidence ends.

- **Suggested pairing:** Biotechnology + AI
- **Extra kit:** Digital accelerometer, spring ruler and metronome.
- **Demo target:** Separate 17 of 20 scripted windows and report errors for mixed movement.

| Day | Project work |
|---|---|
| 5 | Record motion windows from still, slow and fast jig movements. |
| 10 | Use the better method to display a motion class and frequency plot. |
| 11 | Measure: sleeve fit that limits sensor wobble. |
| 12 and 15 | Model, then print, the sensor sleeve for a test handle. |

### M04 Seat pressure demonstrator

Where does the load go when a cushion shifts? Build a miniature seating model that makes uneven pressure visible to a design team.

- **Suggested pairing:** Materials + Biomedical
- **Extra kit:** Four pressure pads, USB ADC, resistors, foam and test weights.
- **Demo target:** Find the heaviest zone in 9 of 10 trials with two foam thicknesses.

| Day | Project work |
|---|---|
| 5 | Record load patterns beneath a foam block. |
| 10 | Use the better method to display a four-zone relative pressure map. |
| 11 | Measure: grid pitch selected from measured load spread. |
| 12 and 15 | Model, then print, the sensor positioning grid. |

### M05 Optical pulse simulator

Explore pulse sensing with a blinking light source. Discover how a small printed shield can improve a weak optical signal in daylight.

- **Suggested pairing:** Electronics + Biotechnology
- **Extra kit:** Pulsed LED, resistors, light sensor and opaque tube.
- **Demo target:** Recover both simulated rates within 0.1 Hz in four of five runs each.

| Day | Project work |
|---|---|
| 5 | Record light traces at 1 and 2 Hz plus ambient light. |
| 10 | Use the better method to report the simulated rate or mark the signal unusable. |
| 11 | Measure: shield length from ambient leakage trials. |
| 12 and 15 | Model, then print, the light-blocking shroud. |

### M06 Breathing motion model

Follow a bellows as it expands and contracts. Build a contactless cycle counter and discover how partial movements confuse a sensor.

- **Suggested pairing:** Instrumentation + Mechanical
- **Extra kit:** Distance sensor, hand bellows, target card and ruler.
- **Demo target:** Count 19 of 20 full cycles and reject four of five partial strokes.

| Day | Project work |
|---|---|
| 5 | Record distance traces for full and partial bellows strokes. |
| 10 | Use the better method to count complete cycles and flag obstructed readings. |
| 11 | Measure: working distance over the full measured stroke. |
| 12 and 15 | Model, then print, the adjustable target bracket. |

## Disability access

> Bench models only. No patient use, diagnosis or personal safety reliance. Concepts need appropriate professional review and validation before real use.

### A01 Single-switch communicator

One reliable movement can open a menu of choices. Build a scanning message board that speaks a selected phrase through a local speaker.

- **Suggested pairing:** Computer Science + Product Management
- **Extra kit:** Large switch, USB switch interface and speaker.
- **Demo target:** Select 9 of 10 scripted phrases and cancel three accidental selections.

| Day | Project work |
|---|---|
| 5 | Record short, long and bouncing switch events. |
| 10 | Use the better method to select, confirm or cancel a recorded phrase. |
| 11 | Measure: paddle travel that avoids repeated triggers. |
| 12 and 15 | Model, then print, the wide switch paddle. |

### A02 Visual door chime

Make a doorbell visible across a room. Teach a light panel to recognise a recorded chime among everyday background sounds.

- **Suggested pairing:** Electrical + IT
- **Extra kit:** USB microphone, speaker and low-voltage USB light panel.
- **Demo target:** Detect 9 of 10 chimes with at most one false light in 10 distractors.

| Day | Project work |
|---|---|
| 5 | Record audio features from chimes, music and speech. |
| 10 | Use the better method to show a steady light for the selected chime. |
| 11 | Measure: hood angle giving a clear view from two seats. |
| 12 and 15 | Model, then print, the diffusing light hood. |

### A03 Tactile label reader

Help distinguish similar storage boxes by touch and sound. Pair raised symbols with a camera that reads a matching card aloud.

- **Suggested pairing:** Industrial Design + Computer Science
- **Extra kit:** USB camera, speaker and high-contrast cards.
- **Demo target:** Read 14 of 15 cards correctly and request a rescan for covered cards.

| Day | Project work |
|---|---|
| 5 | Record images of three symbols under two lights. |
| 10 | Use the better method to speak a box name or request a rescan. |
| 11 | Measure: symbol width needed for reliable recognition. |
| 12 and 15 | Model, then print, the raised symbol tiles. |

### A04 Accessible joystick

Turn a short movement into a controlled cursor path. Explore how a custom knob and software filtering change the effort of selecting a target.

- **Suggested pairing:** Mechanical + IT
- **Extra kit:** USB joystick, interchangeable stems and screen.
- **Demo target:** Reach 8 of 10 targets and show no cursor drift during 30 seconds at rest.

| Day | Project work |
|---|---|
| 5 | Record resting drift and deliberate directional movements. |
| 10 | Use the better method to move a cursor in a practice window or hold still. |
| 11 | Measure: cap radius that preserves full stick travel. |
| 12 and 15 | Model, then print, the enlarged joystick cap. |

### A05 Tabletop reach coach

Make a sequence of desk tasks easier to follow. A camera checks when a coloured token reaches the next marked station.

- **Suggested pairing:** Civil + AI
- **Extra kit:** USB camera, coloured tokens and desk mat.
- **Demo target:** Recognise 9 of 10 sequences and flag all three skipped stations.

| Day | Project work |
|---|---|
| 5 | Record token positions in three marked zones. |
| 10 | Use the better method to highlight the next station and count ordered moves. |
| 11 | Measure: ring diameter from observed placement variation. |
| 12 and 15 | Model, then print, the three target rings. |

### A06 Object return reminder

Give keys and everyday items a consistent home. Build a tray that notices when a tagged object is missing and offers a gentle reminder.

- **Suggested pairing:** Electronics + Operations Management
- **Extra kit:** Digital load cell kit with USB interface, tagged objects and buzzer module.
- **Demo target:** Identify 13 of 15 known arrangements and mark an unfamiliar load for review.

| Day | Project work |
|---|---|
| 5 | Record weight readings for empty, single and paired items. |
| 10 | Use the better method to display the likely missing item or ask for a check. |
| 11 | Measure: tray depth and stable weighing position. |
| 12 and 15 | Model, then print, the divided return tray. |
