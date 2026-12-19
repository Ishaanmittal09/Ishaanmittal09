# Hi, I'm Ishaan Mittal

I'm a B.Tech Electrical Engineering graduate from NSUT Delhi, interested in **Digital Electronics**, **RTL / VLSI Design**, and **Embedded Systems**. Most of my repositories are hands-on hardware and low-level C projects I build to understand how processors, peripherals, and RTOS kernels actually work under the hood.

---

### Projects

| Repository | Stack | Overview |
| :--- | :--- | :--- |
| [systolic-array-tpu](https://github.com/Ishaanmittal09/systolic-array-tpu) | Verilog | Dual-clock 4x4 INT8 systolic array mini-TPU SoC with Ping-Pong scratchpad, 33-bit Bias/ReLU/INT8 post-processing, AMBA AXI4-Lite (`WSTRB`/`SLVERR`), burst DMA, Gray-code Async CDC FIFOs, 91/91 verified tests, and OpenROAD Nangate45 RTL-to-GDSII signoff (366.22 MHz, 0 DRC). |
| [5-Stage-RISC-Pipelined-Processor](https://github.com/Ishaanmittal09/5-Stage-RISC-Pipelined-Processor) | Verilog | Modular 32-bit 5-stage Harvard RISC processor (MIPS-inspired ISA) with EX/MEM/WB forwarding, load-use hazard stalling, branch flushing, hardware CPI counters, and 53/53 CI-verified tests. |
| [apb-uart-ip](https://github.com/Ishaanmittal09/apb-uart-ip) | Verilog | Synthesizable AMBA APB3 UART IP core with 16-entry FWFT TX/RX FIFOs, 16x oversampling baud generator, 2-FF RX synchronizer, W1C error interrupts, and 31/31 CI-verified tests. |
| [pico-rtos](https://github.com/Ishaanmittal09/pico-rtos) | C11 | Zero-`malloc` host-side RTOS kernel model with an O(1) priority bitmap scheduler, Priority Inheritance mutexes, critical-section-guarded semaphores, static queues, software timers, Mars Pathfinder demo, and 68/68 ASan/UBSan-verified tests. |
| [ev-vcu-can-firmware](https://github.com/Ishaanmittal09/ev-vcu-can-firmware) | C11 | Zero-`malloc`, HAL-decoupled EV two-wheeler VCU control & CAN 2.0B protocol stack with IMU tilt/yaw auto-cancel indicators, sidestand/fall interlocks, per-message CAN watchdogs, immediate emergency Neutral TX, and 70/70 ASan/UBSan-verified tests. |
