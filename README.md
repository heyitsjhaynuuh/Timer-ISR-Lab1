Laboratory Activity 1: Timers, Interrupts, and Task Scheduling
Course: BCA143 Firmware Programming
Student: Jhanaloden Dipantar
Date: March 29, 2026

Project Description
This project implements timer-based interrupts and a cyclic executive scheduler
on the STM32F407ZGT6 microcontroller (RT-Thread RT-Spark board).

Hardware
• RT-Thread RT-Spark Development Board (STM32F407ZGT6)
• LEDs: PF11 (Red), PF12 (Blue)
• User Button: PA0
• Debug Pin: PE0

Features
• TIM2: 1 Hz periodic interrupt (high priority)
• TIM3: 2 Hz periodic interrupt (medium priority)
• External interrupt on button press
• Foreground/background system architecture
• Timing measurement and analysis

Timing Measurements
TRelease (TIM2)	1.0	s
TLatency (Task A)	5	ms
TISR (TIM2)	10	µs
TTask (Task A)	50	ms
TResponse (Task A)	55	ms

Sequence Diagram
(Uploaded separately)

Build Instructions
1. Open project in STM32CubeIDE
2. Build: Project → Build All
3. Connect RT-Spark via USB
4. Upload: Run → Debug or Run

Analysis
1. What is TRelease for the timer ISR? (When is it ready to run?)
TRelease = 1.0 second (for TIM2)

2. What is TISR for your callback function? (Use debugger to measure)
TISR ≈ 10 µs

3. How does this differ from the polling-based LED blink in Lab 0?
The interrupt-based approach differs from polling in several key ways:

Polling-Based (Lab 0)
CPU continuously checks a condition (e.g., delay loop)
Uses blocking functions like HAL_Delay()
CPU is idle/wasted during waiting
Slower response to events
Cannot handle multiple tasks efficiently

Interrupt-Based (This Lab)
CPU executes tasks only when triggered
Timer automatically generates interrupts
ISR runs immediately when event occurs
Enables true concurrency (foreground/background system)
More efficient and responsive

1. What is the maximum latency for Task A in your system?
The maximum latency for Task A is approximately 5 ms.

2. If Task B is running when TIM2 interrupt occurs, how does it affect TLatency(Task A)?
The latency of Task A will increase because Task B must complete before Task A can execute.

3. Calculate worst-case TResponse for Task A if all other tasks are running

TResponse = TLatency + TTask

TLatency = 20 ms
TTask = 50 ms
TResponse = 20 + 50 = 70 ms

The worst-case response time is approximately 70 ms.

4. How would response time change with a preemptive scheduler?
The response time would decrease because Task A could preempt lower-priority tasks immediately.
----

1. Compare response time of button press (event-triggered) vs. timer flags (polled)
The button press (event-triggered) has significantly faster response time compared to timer flags (polled).

2. What is the advantage of interrupt-based event handling?
Interrupt-based event handling allows immediate and efficient response to events without continuously checking conditions.

3. How does the priority system affect which ISR runs first?
The priority system determines which interrupt is serviced first when multiple interrupts occur simultaneously.


