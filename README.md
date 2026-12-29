Hi, I'm Harsh, a B.Tech ECE student (Cyber-Physical Systems) at SRM. I build embedded systems, and I measure what they do when timing slips or something fails.

**[mini_rtos](https://github.com/Harsh-741-hash/mini_rtos)**: a small real-time kernel for the ARM Cortex-M3, with tasks, mutexes, queues and a timeline of what ran when. It runs in the QEMU emulator, not on a real board.

**[qnx-telemetry-pipeline](https://github.com/Harsh-741-hash/qnx-telemetry-pipeline)**: a 100 Hz sensor loop on QNX and a Raspberry Pi 5. Moving one temperature read out of the loop cut its worst delay from 4.6 ms to under 8 µs.

**[can-bus-intrusion-detector](https://github.com/Harsh-741-hash/can-bus-intrusion-detector)**: a simulated car network, five attacks on it, and a gateway that tries to spot them. It also explains the attack it cannot see.

**[blackbox-flight-recorder](https://github.com/Harsh-741-hash/blackbox-flight-recorder)**: a data recorder for Linux that I crash on purpose, to check what survives.

### Open source contributions

- **[rpi-mqtt-monitor](https://github.com/hjelev/rpi-mqtt-monitor)**: fixed the [uptime after a clock change](https://github.com/hjelev/rpi-mqtt-monitor/pull/287) and [SATA drive temperatures](https://github.com/hjelev/rpi-mqtt-monitor/pull/288)
- **[Patzer](https://github.com/SikamikanikoBG/patzer)**: made the [play engine swappable](https://github.com/SikamikanikoBG/patzer/pull/211) so it can be tested
- **[genmon](https://github.com/jgyates/genmon)**: reported [two exercise bugs](https://github.com/jgyates/genmon/issues/1656), credited in the changelog

I mostly use C and Python, on Linux and QNX.
