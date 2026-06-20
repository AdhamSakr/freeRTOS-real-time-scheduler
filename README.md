# Real-Time Multitasking Environmental Monitor (FreeRTOS)

A bare-metal STM32 firmware application that transforms an environmental telemetry system into a deterministic, real-time multitasking architecture using FreeRTOS. This project demonstrates advanced RTOS principles, thread-safe inter-process communication (IPC), asynchronous hardware interrupts, and task synchronization.

Unlike traditional sequential firmware loops that suffer from blocking delays and execution freezes, this application segments system responsibilities into isolated threads managed by the FreeRTOS scheduler.

## Telemetry Pipeline (Queues)
* **`SensorTask` (Normal Priority):** Dynamically wakes up every 1000ms to poll the BMP180 sensor over I2C. It captures temperature, pressure, and calculated altitude snapshots, packaging them into a local data structure.
* **`SensorQueue`:** To eliminate task interference and race conditions, the data frame is offloaded to a FreeRTOS Message Queue. 
* **`DisplayTask` (Low Priority):** Remains in a highly efficient power-saving blocked state (`osWaitForever`) until a telemetry package drops into the queue. It instantly unblocks, unpacking the frame to render telemetry lines onto the SH1106 OLED over SPI.

## Asynchronous Emergency Pipeline (Semaphores)
* **`BUTTON_INT` Hardware Interrupt (PB10):** Configured as an external hardware interrupt (`GPIO_EXTI10`) with rising-edge detection. Pressing the physical button forces immediate CPU preemption, completely bypassing active low-priority tasks.
* **Interrupt Service Routine (ISR):** To ensure high-speed interrupt execution, the ISR does not process slow display changes. Instead, it performs a lightweight release of a **Binary Semaphore**.
* **`AlarmTask` (High Priority):** Sits completely asleep until the binary semaphore token is released. When it acquires the token, it immediately preempts all other execution states to toggle the Emergency LED state on **PB4**.

## Project Demo
[Watch the Hardware Demo](media/demo.mp4)

## Project Structure
* `Core/Src/main.c`: Implements individual FreeRTOS task handling loops, asynchronous ISR callbacks, and queue/semaphore runtime configurations.
* `Core/Src/bmp180.c`: Custom-calibrated sensor driver parsing baseline pressures natively in raw Pascals to maintain linear altimeter precision.
* `Schematic_FreeRTOS_Real-Time_Scheduler.png`: EasyEDA schematic design depicting the hardware layout, button pull-down topologies, and signal traces.