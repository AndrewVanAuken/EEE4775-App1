# EEE4775-App1

**Name**: Andrew VanAuken  

## Theme

The theme I selected for this project is Space.

The blinking LED simulates the SAT-1 Health Beacon, a periodic status signal indicating that the spacecraft is operating normally. The HTTP server acts as a Mission Control Telemetry dashboard, displaying the current beacon status, mission elapsed time, downlink readiness, and telemetry frame information.

---

## System Summary

Application 1 simulates a satellite health-monitoring subsystem using a dual-core ESP32-S3. Core 1 runs a periodic beacon task that toggles an LED once per second using `vTaskDelayUntil()`, which represents the SAT-1 health beacon. Core 0 hosts an HTTP server that provides a Mission Control telemetry dashboard through a JSON-polling status page. The dashboard displays the current beacon state and telemetry frame count while reading the shared variable `led_on`. This project demonstrates multitasking, core assignment, and task communication.

---

## System Verification
### Beacon Task

- **Core Assignment:** Core 1
- **Function:** Toggle SAT-1 beacon LED
- **Timing Method:** `vTaskDelayUntil()`
- **Period:** 1 second

### HTTP Server

- **Core Assignment:** Core 0
- **Function:** Serve telemetry webpage and `/state` JSON endpoint
- **Browser Polling Rate:** 4 Hz

---

### Verification Results

The LED blinked consistently at one-second intervals while the HTTP server started successfully. The serial monitor confirmed successful Wi-Fi connection, IP address assignment, HTTP server startup, and periodic telemetry frame updates.

**Example output:**
<img width="970" height="851" alt="image" src="https://github.com/user-attachments/assets/9f9c32e6-17c9-40a6-b389-e3ad5df2dd9e" />

---

## Concurrency Diagram
<img width="1277" height="862" alt="image" src="https://github.com/user-attachments/assets/94a0c70d-4e8e-46d9-9bd2-6fc863ba8846" />

---

## Engineering Analysis Prompts

1. **Why two tasks?** What's the failure mode of a single super-loop that polls the web server AND blinks the LED?
- Application 1 uses two tasks because the beacon and web server have different timing requirements. The beacon task must toggle the LED at a 1 Hz rate, while the web server responds to browser requests when they occur. Keeping these separate allows the beacon to maintain timing while the web dashboard is responsive. The failure mode of a single super-loop occurs when the web server is busy. Processing web requests can take longer than expected and delay the LED toggle, causing timing errors or missed updates. The one second delay used for blinking could make the web server slow to respond. Separating the functions into individual tasks prevents one activity from blocking the other and improves responsiveness.

2. **Why pin to specific cores?** What problem does pinning solve that round-robin scheduling doesn't?
- The scaffold pins `blink_task` to Core 1 and runs the web server on Core 0 to separate work from networking activity. The blink task performs a time-sensitive operation that should occur at intervals, while the web server handles asynchronous network requests that may arrive unpredictably. If both tasks were to run on the same core, network activity could delay execution of the beacon task and introduce timing errors. Round-robin scheduling shares processor time between tasks, but it does not guarantee that a time-sensitive task will always run exactly if other tasks are consuming CPU time. By assigning the beacon task and web server to different cores, it reduces CPU resources and helps maintain timing behavior.

3. **Why does a single `bool` (our `led_on`) not need a mutex here, but a `struct { bool; uint32_t; }` would?** Reference what you know about atomic reads on Xtensa.
- The shared variable `led_on` is a single boolean value that is read by one core and written by another. On the Xtensa architecture, naturally aligned reads and writes of a single word sized value are atomic. This means the reader either sees the old value or the new value, but not a partial result. The volatile keyword ensures the compiler always performs the memory access rather than caching the value in a register.

---

## AI Usage

ChatGPT was used to help interpret the assignment requirements, customize the provided ESP32 scaffold for the Space theme, generate portions of the README, and assist with the engineering analysis responses. Claude was used to help create and format the concurrency diagram. All generated content was reviewed, edited, and verified before submission.

---

## Wokwi Project 
https://wokwi.com/projects/465101591417474049

## Run Instructions

1. Open the Wokwi project link.
2. Click Run.
3. Verify the SAT-1 beacon LED blinks once per second.
4. Verify the serial monitor displays `[SPACE] SAT-1 beacon = ON/OFF`.
5. Verify the ESP32 receives an IP address and starts the HTTP server.
