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

# The PDF format of the scientific report:

[superloop_rtos_report.pdf](https://github.com/aradf/DeepLearning/files/10471392/superloop_rtos_report.pdf)
