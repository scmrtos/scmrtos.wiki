# Welcome to the scmRTOS wiki!

**scmRTOS** stands for **s**ingle-**c**hip **m**icrocontroller **R**eal-**T**ime **O**perating **S**ystem.

As stated from its name, **scmRTOS** is a tiny, preemptive, real-time operating system intended for use with microcontrollers. scmRTOS is free and open source, licensed under permissive MIT license. It is capable to run on microcontrollers with as little amount of RAM as 512 bytes. scmRTOS is written on C++.

## List of supported platforms for now

* MSP430
* AVR
* Blackfin
* ARM7:
  * AT91SAM7;
  * LPC2xxx;
  * ADuC70xx; 
* Cortex-M3:
  * STM32F1XX;
  * STM32F2XX;
  * LPC17XX; 
* Cortex-M4:
  * STM32F4XX; 
* STM8


## Key Features

###Small
####Very small footprint:
* from 512 bytes of RAM
* from ~1K code

###Fast
####Minimal process switching latency:
* 900 ns on Cortex-M4 @ 168 MHz
* 1.8 us on Blackfin @ 200 MHz
* 2.7 us on Cortex-M3 @ 72 MHz
* 5 us on ARM7 @ 50 MHz
* 38-42 us on AVR @ 8 MHz
* 45-50 us on MSP430 @ 5 MHz
* 18-20 us on STM8 @ 16 MHz

###Modern
####Written entirely on C++:
* High reliability
* Simplicity and ease-of-use

###Extensible
####Extensions mechanism at kernel level:
* User defined extensions
* Debug features
