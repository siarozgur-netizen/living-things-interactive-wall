# Living Things — Interaction and Power Plan

## Product direction

Living Things is an ambient wall display that changes its visual state in response to room activity. The intended experience is subtle and continuous: the display should feel present when someone is nearby and quiet when the room is idle.

This remains a concept exploration. The exact display and motion sensor are not yet finalized.

## Interaction loop

~~~mermaid
stateDiagram-v2
    [*] --> Sleep
    Sleep --> Wake: motion detected
    Wake --> Ambient: display initialized
    Ambient --> React: new motion
    React --> Ambient: animation settles
    Ambient --> Sleep: inactivity timeout
~~~

The timeouts, motion sensitivity, and behavior on repeated events should be tuned on the physical prototype.

## Proposed system blocks

| Block | Direction | Open detail |
| --- | --- | --- |
| Controller | ESP32-S3 | Board variant and memory |
| Display | Small TFT | Exact model, resolution, interface |
| Presence input | Motion sensor | Sensor type, range, trigger timing |
| Visual engine | Procedural animation | Palette, update rate, interaction mapping |
| Power | USB first; battery to evaluate | Runtime target, charging, sleep current |
| Enclosure | Wall-mounted object | Mount, cable path, display protection |

## Visual experiments

Start with a small set of test scenes rather than a large animation system:

1. A slow fluid-like color field.
2. A ripple or displacement response to detected motion.
3. A gradual return to the ambient scene.
4. A low-motion idle scene that can transition to display sleep.

Measure the frame rate and memory use for each effect on the selected display.

## Power measurement plan

Record current in three states:

| State | Measurement |
| --- | --- |
| Active animation | TBD |
| Motion sensor monitoring | TBD |
| Display/controller sleep | TBD |

For battery evaluation, define an expected active time per day and a target runtime before selecting capacity. No battery-life estimate is included until these values are measured.

## Prototype milestones

- [ ] Select the display and document its pinout.
- [ ] Render a stable color field on the ESP32-S3.
- [ ] Add one procedural animation and measure its frame rate.
- [ ] Connect the motion sensor and capture its trigger behavior.
- [ ] Add wake, idle timeout, and display sleep.
- [ ] Measure active and idle power.
- [ ] Build a wall-mount enclosure and record a room demonstration.

## Current status

The project is at the concept and hardware-direction stage. No working animation, sensor integration, or power measurements are claimed yet.
