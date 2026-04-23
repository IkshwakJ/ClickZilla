# ClickZilla
### The "Why Is This Necessary?" Section
**Short answer:** It isn’t. 
**Long answer:** We decided to take an STM32H7—a dual-core beast designed for industrial robotics and high-end automotive controllers—and force it to register that you pressed the letter 'A'. We didn't just build a keyboard; we built a distributed, asynchronous, real-time data acquisition system that happens to fit under your fingertips.

### The Arsenal (The Kill List)
We don't use a Bill of Materials; we have an arsenal. Every component has a job, and every job is done with gratuitous precision:

* **The STM32H7 (The Brain):** A dual-core Cortex-M7/M4 powerhouse. It doesn't just scan keys; it orchestrates a symphony of data at 8kHz, handling USB HID synthesis and DSP filtering without breaking a sweat.
* **The nRF52840 (The Secret Agent):** Quietly handling the wireless world via Bluetooth 5.4 and proprietary 2.4GHz links. It only wakes up when the Brain tells it to.
* **The 10 Multiplexers (The Nervous System):** These aren't just switches; they are the high-speed pipeline feeding raw analog voltage from the Hall-effect sensors to the collector, ensuring no micro-movement goes unregistered.
* **The STM32G0 (The Collector):** The frontline soldier. It sits on the Sensing board, fighting off EMI from the 15W LED rails and packaging data into CRC-8 protected frames before it ever reaches the Brain.

### Why You Should Care
If you want a normal keyboard, go buy one at a store. If you want to see what happens when an Integration Engineer gets full creative control and access to a PCB manufacturer, you’re in the right place. This project is a masterclass in:

* **Distributed Real-Time Systems** (Because one MCU is never enough).
* **Signal Integrity** (We treat 3.3V like it’s rocket fuel).
* **Fail-Safe Design** (If the CRC check fails, the keyboard doesn't just stutter—it panics).
