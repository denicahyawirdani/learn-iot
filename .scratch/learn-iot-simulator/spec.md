Status: ready-for-agent

# learn-iot: ESP32 electronics simulator (Android)

## Problem Statement

People who want to learn electronics and ESP32 programming have to buy hardware before they can try an idea. Mistakes in code or wiring (a missing resistor, a short circuit, a wrongly wired mains module) cost parts, time, or safety, and beginners get little feedback on why something does not work. Existing simulators are web-based, tie users to online accounts, or use sketches that cannot be moved to the Arduino IDE unchanged. The user needs a phone-based place to write a program, build the wiring (with or without a Perfboard), run it, and understand both syntax and physics problems, then take the work to real hardware without rewriting it.

## Solution

An Android app, in pixel art throughout, where the user places Assets (ESP32 DevKit, Perfboard, LED, resistor, buttons, sensors, displays, servo, relay, HLK-PM01, PSU, Mains Source, and more), connects them with Wires and Solder Traces, writes a Sketch in Arduino C++, and presses Run. The Sketch is compiled once by a small stateless server into WebAssembly and executed on the device against a simulated ESP32 and a DC circuit solver. The user sees pins, LEDs, displays and motors react in real time, reads the Serial Monitor, gets syntax errors with line numbers and physics warnings, and measures with a virtual multimeter and logic analyzer. WiFi and Bluetooth LE are simulated entirely inside the app. Projects are stored locally and can be exported as an Arduino IDE folder, as an electrical schematic, and as a wiring diagram, each with a Wire Legend. Asset content lives in a separate public repo and is updated over the air.

## User Stories

### Building a circuit
1. As a learner, I want to place an Asset on the workbench by choosing it from a library, so that I can start a circuit without any hardware.
2. As a learner, I want to build circuits without a Perfboard by drawing Wires directly between pins, so that I can prototype quickly.
3. As a learner, I want to add a Perfboard of any rectangular size (up to 60 by 60 Holes), so that I can match the board I plan to buy.
4. As a learner, I want Perfboard Holes to be electrically isolated until I link them, so that the simulation behaves like a real perfboard.
5. As a learner, I want to place component leads into Holes and have each lead join that Hole's Net, so that mounting works like the real board.
6. As a learner, I want to draw a Solder Trace between adjacent Holes, so that I can connect nearby points the way I would with solder.
7. As a learner, I want to draw a Wire between any two Holes or pins, so that I can make longer connections.
8. As a learner, I want to move, rotate, and delete placed Assets, Wires and Solder Traces, so that I can fix my layout.
9. As a learner, I want to undo and redo edits, so that I can experiment without fear.
10. As a learner, I want Assets to snap to the 2.54 mm Hole grid, so that placement stays tidy and correct.
11. As a learner, I want to zoom and pan the workbench with touch gestures while pixel art stays sharp, so that I can work on a small screen.
12. As a learner, I want to see which pins belong to the same Net when I select one, so that I understand the connections.
13. As a learner, I want to place several Perfboards in one project, so that I can build modular circuits.

### Wire colors and roles
14. As a learner, I want to choose a Wire Color, so that my wiring is readable.
15. As a learner, I want to give a Wire a Wire Role such as +5V, GND, signal, live, neutral or earth, so that others understand the wiring.
16. As a learner, I want to define my own meaning for a color within a project, so that my personal conventions are documented.
17. As a learner, I want a hint showing the conventional role for a color while I pick it, so that I learn electrical wiring standards.
18. As a learner, I want the hint to be informational only and never block or warn me, so that I stay in control.
19. As a learner, I want low-voltage DC conventions and mains conventions (PUIL/SNI, with IEC 60446 as an alternative) to be presented separately, so that I do not mix them.
20. As a learner, I want the app to tell me when a convention is only common practice and not a formal standard, so that I am not misled.

### Writing and running code
21. As a learner, I want a code editor with Arduino C++ syntax highlighting, so that writing a Sketch is comfortable.
22. As a learner, I want multiple Sketch files per project, so that I can organize larger programs.
23. As a learner, I want to press Run and see the Sketch execute on the simulated ESP32, so that I can test my idea.
24. As a learner, I want compile errors and warnings with line numbers, highlighted in the editor, so that I can fix syntax problems.
25. As a learner, I want the Sketch to use real Arduino functions (pinMode, digitalWrite, analogRead, delay, Serial, and so on) so that what I learn transfers to real hardware.
26. As a learner, I want to include popular Arduino libraries (Adafruit SSD1306, Adafruit GFX, DHT sensor library, ESP32Servo, LiquidCrystal I2C) by their real names and versions, so that my code is portable.
27. As a learner, I want a clear message when I include a library the app does not support, so that I know why it fails.
28. As a learner, I want to pause, resume, and fast-forward the simulation, so that long delay() calls do not waste my time.
29. As a learner, I want the simulation to run in real time by default, so that blink rates and timings feel correct.
30. As a learner, I want to stop and reset the simulation to the initial state, so that I can rerun cleanly.
31. As a learner, I want a Serial Monitor that shows output and accepts input, so that I can debug and interact.
32. As a learner, I want to run a previously compiled Sketch without an internet connection, so that I can practice offline.
33. As a learner, I want to be told clearly when I need internet to compile, so that I understand why a build did not start.

### Simulated ESP32 behavior
34. As a learner, I want GPIO input and output, so that I can switch LEDs and read buttons.
35. As a learner, I want PWM (LEDC), so that I can dim LEDs and drive servos.
36. As a learner, I want ADC and DAC, so that I can read potentiometers and make analog outputs.
37. As a learner, I want touch pins, timers and interrupts, so that I can practice common ESP32 features.
38. As a learner, I want UART, I2C and SPI, so that I can use displays and sensors.
39. As a learner, I want deep sleep behavior, so that I can learn low-power design.
40. As a learner, I want warnings when I use a pin in a way the real ESP32 does not allow (for example writing to an input-only pin), so that I avoid hardware mistakes.

### Physics and debugging
41. As a learner, I want voltages and currents on every Net computed from my circuit, so that the simulation reflects real electrical behavior.
42. As a learner, I want a warning for a short circuit, so that I learn what not to do.
43. As a learner, I want a warning for an LED without a current-limiting resistor, so that I learn to protect parts.
44. As a learner, I want a warning for excessive current through a pin or part, so that I learn limits.
45. As a learner, I want a warning for a floating input, so that I learn about pull-up and pull-down resistors.
46. As a learner, I want a warning for pin conflicts and for mixing 3.3 V and 5 V levels, so that I avoid damaging a board.
47. As a learner, I want physics warnings to name the affected Net or Asset and select it on the workbench, so that I can find the problem quickly.
48. As a learner, I want a virtual multimeter I can touch to any two points, so that I can measure voltage and current.
49. As a learner, I want a virtual logic analyzer for chosen pins, so that I can see digital signals over time.
50. As a learner, I want an Asset that is overloaded or wired wrongly to visibly fail (for example a burnt LED), so that mistakes have understandable consequences.

### Assets and interaction
51. As a learner, I want ESP32 DevKit V1 (30 pin) and the Perfboard available, so that I can build projects.
52. As a learner, I want LEDs, resistors, buttons, switches, potentiometers, buzzers, and wires, so that I can learn the basics.
53. As a learner, I want DHT22, HC-SR04, LDR and PIR sensors, so that I can learn sensing.
54. As a learner, I want sliders or buttons in the app to change what a sensor reads (temperature, humidity, distance, light, motion), so that I can test my code without real data.
55. As a learner, I want an OLED SSD1306 and an LCD 16x2 I2C display that render what my Sketch draws, so that I can practice display programming.
56. As a learner, I want a servo whose angle follows my PWM signal, so that I can learn motion control.
57. As a learner, I want a DC motor with an L298N driver, so that I can learn motor control.
58. As a learner, I want a relay that opens and closes a separate circuit, so that I can switch loads from the ESP32.
59. As a learner, I want an HLK-PM01 module that outputs 5 V DC only when its mains input is wired correctly, so that I learn safe mains-to-DC conversion.
60. As a learner, I want PSU Assets (DC adapter, buck converter) with current limits, so that I can power my circuit realistically.
61. As a learner, I want a Mains Source shaped like a plug or socket with live and neutral terminals, so that I wire mains the way I would in reality.
62. As a learner, I want an AC lamp as a relay load, so that I can see a relay switch a mains device.
63. As a learner, I want a safety message when I wire mains incorrectly (for example live shorted to neutral), so that I learn the danger.
64. As a learner, I want all Assets and the entire app interface drawn in a consistent pixel-art style, so that the app feels coherent.

### WiFi and Bluetooth (simulated)
65. As a learner, I want WiFi.begin to connect to an access point I configure in the project, so that I can practice network code.
66. As a learner, I want a wrong SSID or password to fail the way a real network would, so that I can test error handling.
67. As a learner, I want to open my ESP32's web server in a Virtual Browser, so that I can test WebServer code.
68. As a learner, I want to define Mock Endpoints (URL to response), so that HTTPClient calls have something to talk to.
69. As a learner, I want an HTTP call to an undefined URL to fail like an unreachable server, so that I learn error handling.
70. As a learner, I want a Virtual Phone that scans, connects to, and reads or writes my ESP32's Bluetooth LE services, so that I can test BLE code.
71. As a learner, I want it clear that no traffic leaves the app, so that I know nothing real is being accessed.

### Projects, export, and sharing
72. As a learner, I want projects saved automatically in local storage, so that I never lose work and need no account.
73. As a learner, I want to export and import a project file, so that I can back it up and share it.
74. As a learner, I want to export to the Arduino IDE as a folder with the .ino file and a libraries list with names and versions, targeting the ESP32 Dev Module, so that I can flash real hardware without rework.
75. As a learner, I want to export an electrical schematic as PNG, SVG or PDF, so that I can document my circuit.
76. As a learner, I want the schematic to be generated automatically from my wiring using net-name labels, so that I do not need to route lines.
77. As a learner, I want to export a wiring diagram of my physical layout, so that I can rebuild it on real hardware.
78. As a learner, I want both exports to include a Wire Legend of colors, roles and the standard used, so that the diagram is clear to technicians.
79. As a learner, I want wires in the diagram drawn in their chosen color with role labels, so that the diagram explains itself.
80. As a learner, I want to share exports through the Android share sheet, so that I can send them to others.

### Assets updates and content
81. As a learner, I want the app to work offline right after installation, so that I can start anywhere.
82. As a learner, I want the app to fetch newer Asset packs when online, so that new parts appear without reinstalling.
83. As a learner, I want the app to accept only Asset packs it understands, so that an update never breaks my projects.
84. As a content author, I want to add an Asset to the content repo using a manifest, a pixel-art image (16 pixels per Hole pitch), and a Schematic Symbol, so that the app can show it.
85. As a content author, I want a release workflow in the content repo that publishes a versioned Asset pack, so that app users get it.
86. As a content author, I want to build new Assets from existing primitives and behavior modules, so that I can contribute without an app release.
87. As a content author, I want validation of the manifest (pins, schema version) when I publish, so that broken packs are never released.

## Implementation Decisions

- **Platform and stack:** Android only for now. Kotlin with Jetpack Compose for the app. The whole interface and all Assets are pixel art.
- **Repos:** Repo 1 (`learn-iot`) holds the Android app, the simulator core and the compile backend. Repo 2 (`learn-iot-assets`, public) holds Assets and is released through GitHub Actions.
- **Simulation fidelity:** API-level simulation, not firmware emulation. The Sketch is compiled to WebAssembly against a simulated Arduino/ESP32 core and executed on device by a native WASM runtime (wasm3 via JNI). Timing, interrupts and FreeRTOS are approximations.
- **Simulator core:** written in Kotlin, headless (no UI or Android dependencies). It contains the circuit model (Nets from pins, Holes, Wires, Solder Traces), a DC nodal-analysis solver behind a replaceable interface (ngspice via WASM is a later option), device behavior modules, the simulated ESP32 peripherals and the physics-warning layer.
- **Compile backend:** a stateless Ktor service with no database. It accepts a Sketch and libraries list, compiles with clang to WASM against the simulated core, and returns the WASM binary or errors with line numbers. Libraries are a curated, version-pinned set matching Arduino Library Manager names. Arbitrary library upload is not supported.
- **Language:** Arduino C++ (`.ino`) only. Sketches and library names must remain portable to the Arduino IDE.
- **Physics:** DC only. AC is not a waveform: the Mains Source is a plug/socket-shaped Asset with live and neutral terminals; the HLK-PM01 and other mains-dependent Assets react to correct wiring. Joint quality is not simulated.
- **Perfboard:** an Asset with an isolated Hole grid, user-defined columns and rows, maximum 60 by 60, rectangular only. Edge pads are treated as ordinary pads.
- **Wires:** each Wire has a Wire Color and Wire Role. Both are informational and never alter the electrical result. Convention hints appear only while the user picks a color or uses the wire tool (no warnings or errors). The AC color table is verified against primary sources (PUIL/SNI, IEC 60446) before it is shipped, and DC conventions are labeled as common practice.
- **Asset format:** each Asset has a manifest (pins in pixel coordinates, parameters, referenced primitives and behavior modules), a PNG pixel-art image at 16 pixels per 2.54 mm Hole pitch drawn with nearest-neighbor scaling, and a vector Schematic Symbol. New behaviors require an app release. Content authors compose from existing primitives.
- **Asset size and pixel scale:** Assets are drawn at real size, 16 px per 2.54 mm pitch (about 6.3 px per mm), inside a bounding box of whole 16 px cells so mounting and 90-degree rotation stay on the Hole grid. Nominal real-world sizes vary between vendors for cheap modules (for example L298N 43 to 47 mm, SG90 22 to 23 mm, OLED 26 to 33 mm); the manifest records the nominal size and the app shows it to the user.
- **Wired Modules:** the HLK-PM01 datasheet gives pin spacing of 5 mm, 15.4 mm and 29.4 mm, which does not fit a 2.54 mm Perfboard. Such Assets are connected by Wires, not mounted. Pin names follow the datasheet (AC1, AC2, -VO, +VO); the AC pins are not polarised.
- **Pin labels:** shown as colour-coded labels in a screen-space overlay with a real pixel font, so text stays crisp at any zoom. Colours mean power, ground, I/O, special (boot strap, reset, UART0) and input-only. Tapping a Pin of the selected part explains its function (for example D2 is GPIO2, onboard LED, boot strap).
- **Asset delivery:** the Asset pack is versioned and carries a `schemaVersion`. A baseline pack ships inside the APK. When online, the app checks Repo 2's releases, downloads a compatible newer pack, and stores it locally.
- **MVP Asset list (all included at once):** ESP32 DevKit V1 30-pin, Perfboard, LED, resistor, button, switch, potentiometer, buzzer, wire, DHT22, HC-SR04, LDR, PIR, OLED SSD1306 (I2C), LCD 16x2 I2C, servo, DC motor with L298N, relay, HLK-PM01, PSU (adapter and buck converter), AC lamp, Mains Source.
- **ESP32 features:** GPIO, PWM/LEDC, ADC, DAC, touch, timers, interrupts, UART, I2C, SPI and deep sleep, plus simulated WiFi and BLE.
- **WiFi and BLE:** entirely simulated inside the app. Virtual Network (configurable access point), Virtual Browser for the web server, Mock Endpoints stored in the project file, and a Virtual Phone for BLE. No traffic leaves the app.
- **Time:** simulation runs in real time with pause, resume and fast-forward.
- **Storage:** projects live in local storage with file export and import. No accounts and no server-side storage.
- **Debug tools:** compile errors and warnings with line numbers, Serial Monitor, physics warning panel (short circuit, LED without resistor, excess current, floating input, pin conflicts, 3.3 V versus 5 V), virtual multimeter and logic analyzer. No step debugger or breakpoints.
- **Exports:** Arduino IDE folder (`.ino` plus libraries list, ESP32 Dev Module), schematic (PNG, SVG, PDF) generated automatically with net-name labels instead of routed lines, and a separate physical wiring diagram. Both carry a Wire Legend in the usual form (color to role, with the standard named).
- **Build order:** one thin end-to-end slice first (ESP32, LED and resistor on a Perfboard, Blink Sketch, Run, LED blinks), then the remaining Assets and features one by one. The full list above stays in scope.
- **Glossary terms** (see the project glossary): Sketch, Asset, Perfboard, Hole, Net, Wire, Wire Color, Wire Role, Wire Legend, Solder Trace, Virtual Network, Mock Endpoint, Virtual Browser, Virtual Phone, Mains Source, Schematic Symbol.

## Testing Decisions

- **What makes a good test:** exercise only externally visible behavior. A test sets up a project and observes outcomes (pin states, Net voltages and currents, Asset states, Serial output, warnings). It does not inspect solver internals, data structures or private modules.
- **Primary seam:** the headless simulator core API. Input is a Project (compiled WASM, Assets, Wires, Solder Traces, Mock Endpoints) plus user inputs (button presses, sensor slider values, simulated time). Output is observable state: pin levels, Net voltages and currents, Asset states (LED lit, servo angle, display contents), Serial output and physics warnings. Tests use precompiled WASM fixtures (Blink and similar) so they do not depend on the server.
- **Secondary seam:** the compile backend's HTTP contract. A Sketch and libraries list go in; a WASM binary or errors with line numbers come out.
- **Content repo:** a test that validates every Asset manifest against the current `schemaVersion` (pins, image dimensions on the 16 pixel grid, Schematic Symbol present).
- **Not seams:** the Compose UI, pixel-art rendering and Asset download. These stay thin and are checked manually or with ordinary UI tests.
- **Prior art:** none. The repo has no code yet.

## Out of Scope

- Platforms other than Android (web, iOS, desktop).
- Emulation of real ESP32 firmware or CPU.
- Analog and transient (SPICE-level) simulation and AC waveforms. A replaceable solver leaves room for them later.
- Real network access, real WiFi or real Bluetooth devices.
- Accounts, cloud storage and project syncing.
- Languages other than Arduino C++ (for example MicroPython).
- Arbitrary third-party library upload.
- Step debugger and breakpoints.
- Simulation of solder joint quality.
- Behavior defined by scripts or WASM inside the content repo.
- Boards other than the ESP32 DevKit V1 30-pin.

## Further Notes

- The decision "API-level simulation with compilation to WASM on a server (not firmware emulation)" meets the bar for an ADR (hard to reverse, surprising, a real trade-off). It is proposed as ADR 0001 and awaits the user's go-ahead.
- The AC color table (PUIL/SNI and IEC 60446) must be verified from primary sources before it is used, because it is safety-relevant.
- The Perfboard size limit (60 by 60) is a performance guard and may be revisited after measuring solver and canvas cost.
- Hosting is the only recurring cost (the compile backend). Every toolchain in the design is free and open source.
