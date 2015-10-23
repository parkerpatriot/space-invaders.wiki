# ATMEL AVR Microcontroller
---

## Resources

[Atmel AVR (Wiki article)](https://en.wikipedia.org/wiki/Atmel_AVR)   
[Atmel 8-bit AVR Microcontroller: pages 1-23](http://ee427plblabs.groups.et.byu.net/wiki/lib/exe/fetch.php?media=doc2466.pdf)

## Study Questions & Answers

Study Questions (mostly from the web page):

1. What is contained in the address space?
1. What is the register file?
1. How many registers does the AVR contain and how wide are they?
1. What does it mean when it says that the working registers are mapped in as the first 32 memory addresses? Can Xilinx microblaze registers be accessed in this manner?
1. What are I/O registers?
1. In The XMEGA variant, the working register file is not mapped into the data address space? What advantages are provided by NOT mapping the register file into the data address space?
1. How many stages is an AVR pipeline?
1. What does it mean when it says that the AVR instruction set is more orthogonal?
1. In general, can program code exist outside of the AVR?
1. What are typical clock rates for AVR processors?

Study Questions (from the ATmega16L data-sheet):

1. What is a “Harvard” architecture (look this up on Wikipedia for additional information)
1. How many ports are available?
1. How many operands are read from the register file in a typical ALU operation? How many operands are written to the register file during a typical ALU operation?
1. When is the status register updated?
1. What does the zero flag in the status register indicate?
1. What does negative flag in the status register indicate?
1. What is the address of general-purpose working register R15 in the data space?
1. What feature allows X-, Y-, and Z-pointer registers to index any register in the register file?
1. The addresses for interrupt service routines (also called interrupt vectors) are shown in Table 18 on Page 45. Do the interrupt-vector addresses conflict with the addresses of the working registers as shown in Figure 9 on Page 17? Explain why or why not.
1. True or False: When an interrupt occurs, all interrupts are disabled.
1. How many different memories are contained in the AVR processor?
1. Does the AVR use memory-mapped IO or special IO instructions to access peripherals?
1. What is the difference between “sourcing” and “sinking” current as these terms are used when discussing the IO ports for the AVR processor.