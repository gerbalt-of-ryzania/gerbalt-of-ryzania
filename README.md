# Nikita Afanasev

I study electrical engineering at The City College of New York and build embedded systems. My background is in computer science, and I still write C++ for servers and tools.

[LinkedIn](https://www.linkedin.com/in/nikita-afanasev-363826378/) · [Repositories](https://github.com/gerbalt-of-ryzania?tab=repositories)

## Embedded systems

**Shelf-stocking robot · Zahn × CiPASS**  
I wrote Arduino Mega firmware for two DC drive motors and three stepper motors that move the lift, arm, and gripper. A Python keyboard controller sends commands over an HC-05 Bluetooth link. If the firmware goes 500 ms without a valid command, it stops all five motors.

**STM32 Bluetooth telemetry**  
I configured GPIO and UART on a Nucleo-F446RE in STM32CubeIDE and wrote C firmware to send serial data over Bluetooth. I checked the wiring, matched baud rates, and used AT commands to troubleshoot the HC-05 module.

## Modeling and simulation

**Satellite communications**  
A teammate and I used MATLAB to ask how much data a satellite could send during one pass at 550 km. We counted only data from error-free packets. With Doppler correction, switching among BPSK, QPSK, and 16-QAM improved the link in two different ways.

| Simulation result | Fixed QPSK | Adaptive modulation |
| --- | ---: | ---: |
| Data delivered at 100 mW | 93.91 Mbit | 128.21 Mbit |
| Time without a link at 10 mW | 400 s | 280 s |

**DC–DC boost converter**  
I modeled a 48 V input and a 100 V output target in Simulink and Simscape. I varied the controller gains to study how the output voltage responded to changes in load.

## C++ projects

- [Multiplayer game server](https://github.com/gerbalt-of-ryzania/http_game_server) — Asynchronous C++20 REST API with Boost.Asio, Boost.Beast, PostgreSQL leaderboards, and Catch2 tests.
- [Spreadsheet engine](https://github.com/gerbalt-of-ryzania/cpp-spreadsheet) — Formula parsing, dependency tracking, and cell recalculation.
- [Transport catalogue](https://github.com/gerbalt-of-ryzania/transport-catalogue) — JSON queries, route statistics, and SVG maps.
