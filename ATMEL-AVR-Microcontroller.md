# ATMEL AVR Microcontroller
---

### Resources

[Atmel AVR (Wiki article)](https://en.wikipedia.org/wiki/Atmel_AVR)   
[Atmel 8-bit AVR Microcontroller: pages 1-23](http://ee427plblabs.groups.et.byu.net/wiki/lib/exe/fetch.php?media=doc2466.pdf)

### Study Questions & Answers

#### Study Questions (mostly from the web page):

1. _What is contained in the address space?_  
   The data address space consists of the register file, I/O registers, and SRAM.

1. _What is the register file?_   
   A register file is an array of processor registers in a central processing unit (CPU)

1. _How many registers does the AVR contain and how wide are they?_   
   32 x 8 general purpose registers

1. _What does it mean when it says that the working registers are mapped in as the first 32 memory addresses? Can Xilinx microblaze registers be accessed in this manner?_   
   
1. _What are I/O registers?_   
   Memory and registers of the I/O devices are mapped to (associated with) address values (see memory-mapped I/O).

1. _In The XMEGA variant, the working register file is not mapped into the data address space. What advantages are provided by NOT mapping the register file into the data address space?_   
  It allows more I/O peripherals to be addressed rather than using these memory locations to address registers.

1. _How many stages is an AVR pipeline?_   
   Atmel's AVRs have a two-stage, single-level pipeline design. This means the next machine instruction is fetched as the current one is executing. Most instructions take just one or two clock cycles, making AVRs relatively fast among eight-bit microcontrollers.

1. _What does it mean when it says that the AVR instruction set is more orthogonal?_   
   In computer engineering, an orthogonal instruction set is an instruction set architecture where all instruction types can use all addressing modes. It is "orthogonal" in the sense that the instruction type and the addressing mode vary independently. An orthogonal instruction set does not impose a limitation that requires a certain instruction to use a specific register.

1. _In general, can program code exist outside of the AVR?_   
   No; only available in the FPSLIC

1. _What are typical clock rates for AVR processors?_   
   The AVR line can normally support clock speeds from 0 to 20 MHz, with some devices reaching 32 MHz.

#### Study Questions (from the ATmega16L data-sheet):

1. _What is a “Harvard” architecture (look this up on Wikipedia for additional information)_   
   Program and data are stored in separate physical memory systems that appear in different address spaces, but having the ability to read data items from program memory using special instructions.

1. _How many ports are available?_   
   4; Ports A-C (8 bits wide)

1. _How many operands are read from the register file in a typical ALU operation? How many operands are written to the register file during a typical ALU operation?_   
   In a typical ALU operation, two operands are output from the Register File, the operation is executed, and the result is stored back in the Register File – in one clock cycle.

1. _When is the status register updated?_   
   Note that the Status Register is updated after all ALU operations, as
specified in the Instruction Set Reference. This will in many cases remove the need for using the
dedicated compare instructions, resulting in faster and more compact code

1. _What does the zero flag in the status register indicate?_   
   The Zero Flag Z indicates a zero result in an arithmetic or logic operation. 

1. _What does negative flag in the status register indicate?_   
   The Negative Flag N indicates a negative result in an arithmetic or logic operation.

1. _What is the address of general-purpose working register R15 in the data space?_   
   0x0F

1. _What feature allows X-, Y-, and Z-pointer registers to index any register in the register file?_     
   The addressing organization.

1. _The addresses for interrupt service routines (also called interrupt vectors) are shown in Table 18 on Page 45. Do the interrupt-vector addresses conflict with the addresses of the working registers as shown in Figure 9 on Page 17? Explain why or why not._   
   It appears they collide, but in fact they use different address spaces. Interrupts vectors are stored in the program address space, while the working registers are located in the data address space.

1. _True or False: When an interrupt occurs, all interrupts are disabled._   
   When an interrupt occurs, the Global Interrupt Enable I-bit is cleared and all interrupts are disabled.
The user software can write logic one to the I-bit to enable nested interrupts. All enabled
interrupts can then interrupt the current interrupt routine. The I-bit is automatically set when a
Return from Interrupt instruction – `RETI` – is executed. 

1. _How many different memories are contained in the AVR processor?_   
   Three memories: program, data, and EEPROM. The latter, however, can often be mapped in to the data or program address space depending on the configuration.

1. _Does the AVR use memory-mapped IO or special IO instructions to access peripherals?_   
   Even though there are separate addressing schemes and optimized opcodes for accessing the register file and the first 64 I/O registers, all can still be addressed and manipulated as if they were in SRAM.

1. _What is the difference between “sourcing” and “sinking” current as these terms are used when discussing the IO ports for the AVR processor?_   
  IO ports have the ability to provide current ("sourcing") or draw current ("sinking")