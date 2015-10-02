## General

Cortex-Mx ports supports the following processors:

* Cortex™-M0;
* Cortex™-M0+;
* Cortex™-M1;
* Cortex™-M3;
* Cortex™-M4;
* Cortex™-M4F.

Cortex-M4 is Cortex-M3 plus DSP instructions.

Cortex-M4F is Cortex-M4 plus FPU. 

This processors have standardized architecture, including interrupt system, SysTick timer and memory map. This allows to write an universal scmRTOS port for them.

## System details

User processes runs in `Thread mode`, interrupts runs in `Handler mode`.

User processes utilizes `Process stack`, interrupts utilizes `Main stack`. 

The Port uses one common stack for data and return addresses.

There are 16 registers accessible by process:

* 1 register is Status Register (CPSR);
* 1 register is Program Counter (PC);
* 1 register is Link Register (LR);
* 1 register is Stack Pointer (SP);
* 13 general purpose registers R0-R12 (GPR).

If processor has FPU (Cortex-M4F), there are additional 32 floating-point registers (S0-S31) available.

# Context size

Cortex-M3/M4 context consists of:

    13 (GPR) + 1 (PC) + 1 (LR) + 1 (CPSR) = 16 registers or 16*4 = 64 bytes.

(SP register contents stored in kernel's process table).

If processor has FPU (Cortex-M4F), context includes one additional word:

    1 (EXC_RETURN) = 4 bytes.

If processor has FPU (Cortex-M4F) AND if process uses floating point, context of this process grows by:

    32(FPR) + 1(FPSCR) = 33 * 4 = 132 bytes.

So, maximal context for Cortex-M4F is 64+4+132 = 200 bytes.

Obviously, each user's process must have stack at least [context size of this process + call depth multiplied by 4] bytes.


## Program Control Flow Transfer

Only one method - software interrupt - is supported in the port. This is because Cortex-Mx processors has native Software Interrupt that is very suitable for implementation of context switch. 

## Interrupts

Interrupts usage with scmRTOS does not make any special demands. The user should keep in mind those things:

* interrupt service routine (ISR) functions must be qualified with `OS_INTERRUPT` macro;
* `TISRW` object must be declared at the beginning of ISR which uses OS services. This object involves constructor and destructor that play very important role in the RTOS rescheduling mechanism and integrity.

## System Timer

By default, the SysTick timer is used as the OS System Timer.

All settings of the System Timer are done by the OS except timer clock frequency. Timer clock frequency and timer's interrupt rate must be set up by the user (with macros `SYSTICKFREQ`, `SYSTICKINTRATE` in `scmRTOS_TARGET_CFG.h` header file).

## Port implementations

There are two port implementations are present:

* [Cortex-M3 IAR Port](Cortex-M3 IAR Port)
* [Cortex-Mx universal GCC Port](Cortex-Mx GCC Port)
