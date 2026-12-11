# embedded-projects

Finished embedded projects, written from scratch in C on STM32 microcontrollers. Each folder is a complete project with its own README: what it does, the hardware, how to build it, and what I learned.

| Project | Board | Topics | Status |
|---|---|---|---|
| *(first project coming soon)* | | | |

<!-- Example row:
| [f4-modbus-rtu](f4-modbus-rtu/) | STM32F4 Discovery | UART, Modbus RTU, CRC | ✅ Done |
-->

## Layout

```
embedded-projects/
├── <project-name>/
│   ├── README.md      what, hardware, wiring, build, results, what I learned
│   ├── src/           my code
│   ├── docs/          diagrams, photos, captures (logic analyser, Wireshark)
│   └── tools/         PC-side scripts (Python), if any
└── ...
```

## Tools
C · STM32CubeIDE · arm-none-eabi-gcc · CMake · Python
