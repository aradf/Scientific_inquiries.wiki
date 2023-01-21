***
---
                               Implementation and Comparison of

                                Embedded Applications Utilizing

                           Super Loop and Real Time Operating System

                                         Submitted to

                                        NEEP TBD, TBD

                                              By

                                        Faramarz Arad

                                Department of Nuclear Engineering

                                University of Wisconsin, Madison

                                  December 11th, 2022Abstract

---
***

# Abstract
Schedulers are realized in embedded devices, and they are utilized across everyday life from Microwave
ovens to Airplanes. This effort is intended to compare the Real Time Operating System (RTOS) vs Super
Loop algorithm utilized to implement a pre-empted fixed priority scheduler as they apply to
implementation of electronic test instruments like an Oscilloscope and a Pulse Generator. The ability to
effectively use Micro Controllers executing the algorithms is paramount to the success of the scheduler.
In this work, an embedded system (ANSI C compiler and ARM Cortex-M Micro Controller) was
constructed to investigate the functionality of the algorithms. To simulate an oscilloscope a potential
meter and an Analog Digital Converter were combined to produce electrical signal. The signal was
inputted into the ARM Cortex-M Micro Controller and then plotted using a STM32CubeIDE. To simulate
a pulse the Systick timer was configured and triggered on the ARM Cortex-M processor. The signal was
plotted using a STM32CubeIDE. Examination of the signals plotted showed the amplitude and the
frequency of the square wave and analog output generated from RTOS and Supper loop algorithms. The
square wave and analog signals produced by the super loop had a visible gap when payload of 2 to 8
million increment instructions where applied. However, the RTOS proved to be a powerful algorithm
since it managed the same range of the payload without any square wave or analog distortion. Overall,
experimentation with the Cortex-M, freeRTOS, SEGGER and Hardware Abstraction Layer (HAL) libraries
provided an increased understanding of the embedded tools necessary for implementation of scheduler
algorithms.
# 1. Introduction
Comparison of a Real Time Operating System vs Super Loop entails many distinctions. Each distinction
could be the topic of a separate study. The RTOS provides features like multithreading, inter-process
communication and memory management. The RTOS kernel includes a scheduler to ensure and fulfill
the timing constraints of the time critical tasks. Furthermore, this is the key reason for choosing an
RTOS over a bare-metal approach to embedded development. Splitting an embedded solution into
multiple tasks allows for a modular approach which is very helpful for complex projects specially with
large number of communication interface and peripherals. In contrast to an RTOS solution, embedded
code can also be developed utilizing a super loop architecture. This is the more traditional and easier to
understand method for embedded development. The next sections will explore the differences
between the two approaches and characterize the pros and cons to help decide between the two
architectures.
# 2. Super Loop Architecture
## 2.1 The Super Loop architecture is predicated upon one central infinite loop. It coordinates all the
actions in the embedded code, and it often handles the following sequence of action/tasks:
* Initialize/configure peripherals
* State machine/infante loop/process information
* Output results

Delay until the next loop execution.The super loop architecture in this experiment is benefited from an event-driven interrupt service
routine (ISR). The ISR provides a simple way of multi-tasking since they interrupt the execution of the
main loop. However, ISRs are very brief and do not have any implementation to wait, as this would
block the execution of the main loop.
2.2 A detailed explanation of this architecture is implemented for this experiment and runs on a Cortex-
M4 Micro Controller Unit (MCU). The functionality is deciphered using the tasks below:

* Initialize the Universal Asynchronies Receive and Transmit (UART) peripheral.
* Initialize the General-Purpose Input Output (GPIO) for timer Integrated Circuit (NE555 IC).
* Initialize the Analog Digital Converter (ADC) for potentiometer.
* Initialize the STM32F411 Micro Controller Unit (MCU) Timer Interrupt (TIM).
* Initialize (UART)
* Initialize (GPIO)
* Initialize (ADC)
* Initialize (TIM)
* UART Code
* Infinite loop
* Process Incoming
* Data
* GPIO ISR
* ADC ISR

TIM ISRThe square wave generator is implemented according to ARM Developer (2022), This is a periodic timer
produced by configuring Systick as an External Interrupt controller (EXTI) on the Cortex M4 Timer
peripheral [1]. The Oscilloscope is implemented using the Analog Digital Convertor (ADC) provided by
the Nucleo board. An interrupt service routine (ISR) is developed in ANSI C to capture the ADC analog
output of a potential meter and plot it on the STM32CubeIDE. The Universal Asynchronous Receiver
Transmitter on the Nucleo board is configured to output messages to the screen. A General-Purpose
Input Output (GPIO) pin is configured to capture the rising edge of the push button provided on the
Nucleo board. An Interrupt Service Routine for this pin will turn on and off a light emitting diode (LED)
provided by the Nucleo board.

## 2.3 After the hardware was constructed and configured, two sets of experiment were attempted. In the
first scenario, the super loop was allowed to run without any payload. A square wave with the
period of 40 [ms] was observed. In addition, the potential meter analog output was captured and
plotted on the screen. In the second scenario a pay load was introduced by adding a while loop to
increment a 4-byte integer to two million and reset to 1. A gap was observed in the square wave
[figure 1]. Furthermore, a gap was also observed in the potential meter output captured by the
analog digital converter [figure 2]
Figure 1: Square Wave produced after pay load applied to the super loop architecture.
Figure 2: Output of potential meter after pay load applied to the super loop architecture.Additional experiments were exercised by varying the length of the payload from two million to eight
million in incremental steps of 2 million. The result showed that the length of the gap increases
accordingly (note the results are not shown here). It is easy to induce that the combination of the single
core hardware and super loop software architecture does not handle internal and external interrupt
service routine while it is fetching instructions for the payload’s while loop. After a series of trial and
error, it was observed that longer periods for the square wave and lighter computation tasks could be
set up to prevent this outcome. However, it is more of an art than science.

# 3. Real Time Operating System (RTOS)
## 3.1 The Real-time operating system architecture is for real-time application that process data and
events with critically defined time constraints. An RTOS is different from super-loop (time-sharing)
operating system since it manages the system resources with a kernel (scheduler). It prioritizes and
processes time requirements with defined constraints. The OS can monitor the pre-defined priority
of competing tasks, so it is event-driven and preemptive.
## 3.2 A preemptive fixed priority scheduling algorithm was selected for this experiment using holistic
methods. Trial and error showed that a cooperative and/or round-robin scheduling would not
render a relevant comparison between the two algorithms and the results would be inconclusive.
FreeRTOS kernel (scheduler) was downloaded and integrated with the application to run on the
same Cortex-M4 MCU platform [2]. SEGGER monitoring application was downloaded and integrated
with the application to allow for embedded level debugging (context switching) [3]. Hardware
Abstraction Layer (HAL) was used to abstract away bare machine code for peripheral drivers [1].
The application included four tasks with priority of 4 and all the ISRs were implemented with priority
of 1. The detailed architecture is deciphered below:UART ISR (0)

* Square Wave task (4)
* freeRTOS Process
* Incoming
* Data
* Computational task (4)
* ADC task (4)
* ADC ISR (0)

The basic unit of time or a tick is set to 1 [ms] in the RTOS configuration file. The ‘xTaskCreate’
method from freeRTOS is used to set up the four tasks with priority of 4. The square wave task
utilized the ‘vTaskDelayUntil’ method. The pay load is while loop inside of the compute task. The
‘xCreateQueueCreate’ is used to manage communication between the interrupt service routines
and their corresponding tasks [2].

## 3.3 After the hardware was constructed and configured, two sets of experiment were attempted. In the
first scenario, the RTOS was allowed to run without any payload. A square wave with the period of
40 [ms] was observed. In addition, the potential meter analog output was captured and plotted on
the screen. In the second scenario a pay load was introduced by adding a while loop to increment a
4-byte integer to two million and reset to 1. Absolutely no gap was observed in the square wave
[figure 3]. Furthermore, absolutely no gap was observed in the potential meter output captured by
the analog digital converter [figure 4]Figure 3: The square wave in RTOS architecture does not show a gap while payload applies.
Figure 4: The potential meter’s output is plotted indicating no gap while payload applies.
The reason for this difference in behavior is contributed to the RTOS architecture. The freeRTOS kernels
scheduler is configured a priory to preempt the computational task with a priority of four when an
interrupt service routine of with priority 0 has been invoked. The kernel performs context switching and
moves the computation task from running state to ready state and allows for the program counter to
fetch code from the ADC ISR. Once the light weight ISR is complete, the kernel performs context
switching and move the computation task or another high priority task to running mode.Figure 5: The computation task runs for 993 [us] and it is preempted by the ‘systick’ ISR which runs for
5.48 [us]. The ‘systick’ starts the ‘scheduler’ task to decide the next high priority task and this task
completes after 7.3 [us]. The task for ADC is invoked due to ADC ISR. Once the task is complete, the
scheduler starts the square wave task.

# 4. conclusion
Both the super loop and RTOS architecture have high impact on an embedded platform. There is no
general rule when an RTOS should be used vs a super loop. Even very complex projects can be
accomplished with a super loop architecture and carefully chosen interrupts. However, there are some
scenarios that an RTOS is superior. If there are multiple highly computational tasks that need to run in
parallel, the RTOS is superior to a state machine. It is complicated for super loop to keep track of each
task. High level communications like IP networking and Bluetooth will almost certainly require an RTOS
kernel. Under other circumstances, a supper loop can be better. For example, if the application needs
to run on very constrained hardware, the overhead of an RTOS may become a roadblock. Especially the
amount of RAM can be critical, as each RTOS task requires its own stack space. For short high-priority
tasks that need to interrupt a slow main loop, a simple super loop using ISRs is sufficient and easy to
maintain.Reference

# 5. Reference

[1] Arm Developer (2022), Cortex-M4 Devices Generic User Guide, Arm Limited , 19 December 2022,
<https://developer.arm.com/documentation/dui0553/latest>.

[2] FreeRTOS (2023), Real-time operating system for microcontrollers, 1 January 2023, <
https://www.freertos.org/>.

[3] SEGGER (2023), Software development tools supporting programming and debugging embedded
applications, 1 January 2023, <https://www.segger.com/>.

# 6. File in pdf format:

[superloop_rtos_report.pdf](https://github.com/aradf/DeepLearning/files/10471392/superloop_rtos_report.pdf)
