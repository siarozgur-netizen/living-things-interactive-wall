<div align="center">

# Living Things

### An interactive wall display that feels present in a room

![ESP32-S3](https://img.shields.io/badge/Platform-ESP32--S3-0ea5e9?style=for-the-badge&logo=espressif&logoColor=white)
![Display](https://img.shields.io/badge/Interface-TFT%20Display-7c3aed?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concept%20Exploration-f59e0b?style=for-the-badge)

**Ambient motion · fluid visuals · motion-aware wake and sleep**

</div>

---

![Living Things interaction loop](docs/images/living-things-interaction.svg)

> Concept diagram; exact hardware and power budget are not finalized.

## The idea

Living Things is an interactive wall-art concept for a small display that gives a room a subtle sense of movement. The visual system is intended to feel fluid and organic, while a motion sensor can wake the display when someone is nearby and let it rest when the room is empty.

The current direction is an ESP32-S3 driving a TFT display. The visual style and low-power behavior are still being explored.

## Interaction loop

~~~mermaid
flowchart LR
    A["Room activity"] --> B["Motion sensor"]
    B --> C["ESP32-S3"]
    C --> D["Procedural visual state"]
    D --> E["TFT display"]
    B -. "idle timeout" .-> F["Low-power state"]
~~~

## Design goals

- Create fluid, continuous visuals that read well on a small screen.
- Make motion change the display's state without requiring a phone or app.
- Keep the object quiet and unobtrusive when no one is nearby.
- Explore an always-available art object with modest power use.
- Leave room for future camera-based or interactive visual experiments.

## Hardware direction

| Subsystem | Direction |
| --- | --- |
| Controller | ESP32-S3 |
| Display | Small TFT panel |
| Presence input | Motion sensor |
| Power | Compare USB and battery-powered operation |
| Visuals | Procedural animation experiments |

Exact display model, sensor, enclosure, and power budget are not finalized.

## Current status

**Concept exploration.** The interaction and hardware direction are outlined. A working display prototype, animation system, and measured power profile are future milestones.

## Roadmap

- [ ] Choose the display and motion sensor.
- [ ] Build a first animated visual loop.
- [ ] Add motion-triggered wake and an inactivity timeout.
- [ ] Measure current draw in active and idle states.
- [ ] Design a wall-mount enclosure and cable route.
- [ ] Record a short demonstration in a real room.

## Engineering notes

- [Interaction and power plan](docs/interaction-and-power-plan.md): state model, hardware decisions, visual experiments, and power measurement plan.

## About

A personal embedded-art project exploring the boundary between a microcontroller display and a calm, responsive object for the home.
