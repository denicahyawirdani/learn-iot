# learn-iot

An Android app for learning electronics by simulating ESP32 projects: write the program, wire the circuit, run it, and debug both.

## Language

**Sketch**:
The Arduino C++ (`.ino`) program a user writes for the simulated ESP32. Must stay portable to the Arduino IDE.
_Avoid_: Script, firmware, code file

**Asset**:
A placeable object in the simulator (ESP32 board, LED, resistor, perfboard, etc.), defined in the content repo.
_Avoid_: Component, part, object, model

**Perfboard**:
A board with a grid of isolated, unconnected holes; electrical connections exist only where the user links them. An Asset that is optional for a project.
_Avoid_: Breadboard, PCB, protoboard

**Hole**:
A single pad on a Perfboard; whatever lead or link touches it shares its electrical node.
_Avoid_: Pin, pad, socket

**Net**:
A set of pins and holes that are electrically the same node.
_Avoid_: Node, connection group

## Wiring

**Wire**:
A user-drawn link between two pins or holes that puts them on the same Net. Carries a Wire Color and a Wire Role that are informational only.
_Avoid_: Cable, jumper

**Wire Color**:
The color a user picks for a Wire. Has no effect on the simulation.
_Avoid_: Cable color

**Wire Role**:
The meaning a user gives a Wire (for example +5V, GND, signal, live, neutral, earth), chosen from presets or defined per project. While picking a color, the app shows the conventional role for it as a hint, never as a warning or error.
_Avoid_: Wire label, wire function

**Wire Legend**:
The color-to-role table printed on exported diagrams.
_Avoid_: Color key

**Solder Trace**:
A user-drawn link between adjacent Holes on a Perfboard that puts them on the same Net. Electrically equivalent to a Wire; joint quality is not simulated.
_Avoid_: Solder joint, bridge, track

## Virtual Wireless

**Virtual Network**:
The simulated WiFi environment inside the app (an access point the Sketch can join). Nothing leaves the app.
_Avoid_: Real network, internet

**Mock Endpoint**:
A user-defined URL-to-response mapping that stands in for a remote server when the Sketch makes an HTTP request.
_Avoid_: Fake API, stub

**Virtual Browser**:
An in-app panel that opens the simulated ESP32's web server.
_Avoid_: Test client

**Virtual Phone**:
An in-app panel that scans, connects to, and reads or writes the simulated ESP32's Bluetooth LE services.
_Avoid_: BLE client, nRF panel

## Power

**Mains Source**:
An Asset shaped like a wall plug or socket that exposes live and neutral terminals; the user wires them like any other Asset. AC is represented by this form and its wiring, not by a waveform.
_Avoid_: AC supply, power source

**Schematic Symbol**:
The vector drawing of an Asset used only when exporting the electrical diagram, separate from the Asset's pixel-art appearance on the workbench.
_Avoid_: Icon, sprite

## Parts and pins

**Pin**:
A named connection point of an Asset (for example D2, GND, AC1). On a Perfboard it sits in a Hole when the Asset is mounted.
_Avoid_: Terminal, lead, leg

**Wired Module**:
An Asset whose pins do not fit the 2.54 mm Hole grid (for example the HLK-PM01), so it is connected by Wires instead of being mounted on a Perfboard.
_Avoid_: Free-floating part, off-board part
