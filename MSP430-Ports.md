## General

MSP430 is 16-bit RISC von Neumann processor from Texas Instruments. MSP430 processor has 16 main registers:

* 1 Program Counter register (PC);
* 1 Status Register (SR);
* 1 Stack Pointer register (SP);
* 1 Constant Generator register (CG);
* 12 general purpose registers (GPR).

Therefore, context in the processor consists of:

    12 (GPR) + 1 (SR) + 1 (SP) = 14 registers or 14*2 = 28 bytes.

This means that each user's process must have stack at least context size (28 bytes) + call depth multiplied by 2.

The Port uses one common stack for data and return addresses.

## Program Control Flow Transfer

Both methods - direct and software interrupt - are supported in the port.

In case of direct program control flow transfer there are no any peculiarities.

In case of software interrupt program control flow transfer a situation is the following: unfortunately, MSP430 has no special software interrupt, therefore, one of hardware interrupts has been used. Any port release has default Software Context Switch interrupt assignment. The user can leave this default assignment or override it in project-dependent part of the scmRTOS - `scmRTOS_TARGET_CFG.h` header file.

## Interrupts

The using of interrupts with scmRTOS does not make any special demands. The user should keep in mind two things:

* interrupt service routine (ISR) function must be qualified with `OS_INTERRUPT` macro;
* `TISRW` or `TISRW_SS` object must be declared at the beginning of the ISR. This object involves constructor and destructor that play very important role in the OS rescheduling mechanism and integrity. There are two scenarios when entering ISR: switch to separate ISR stack by software or work in current stack. In case of current stack `TISRW` object must be used, otherwise, in case of separate ISR stack - `TISRW_SS` object. Due to MSP430 does not support hardware switch to separate ISR stack, the using of separate ISR stack is not recommended.

When `TISRW_SS` object is used, interrupt body executed in separate ISR stack. This stack occupies the the space that was used by processor's stack before the OS starts. 

Size of this stack is defined through the linker options. It depends on compiler used. See [compiler-specific section](#port-implementations) for details.

## System Timer

Since v 3.0 scmRTOS allows for user to choose any available timer interrupt vector for System Timer, and fully configure this timer. Again, any port release has default assignment for System Timer. The user can leave this default assignment or override it by analogy with defaults according to project requirements. All project-dependent definitions of System Timer hardware implementation (settings, interrupt vector, etc.) resided in project-dependent part of the OS - `scmRTOS_TARGET_CFG.h` header file.

## Port implementations

Currently there are two scmRTOS port implementations for MSP430:

* [MSP430 IAR Port] (MSP430 IAR Port);
* [MSP430 GCC Port] (MSP430 GCC Port).