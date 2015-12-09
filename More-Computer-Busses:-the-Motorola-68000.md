# More Computer Busses: the Motorola 68000

***

### Study Questions & Answers

1. _How many data registers are there? How wide are they?_   

   8, 32 bit registers

1. _How many address registers are there? How wide are they?_   

   7, 8 (including the USP), 32 bit registers;

1. _Name some differences between data and address registers._

   The address registers cannot be used for byte (8 bit) operations -- word (16 bit) and long-word (32 bit) only.

1. _What is PC-relative addressing?_   
   
   The program counter is essentially used as the base address. In other words, addressing is done relative to the program counter's address.   

1. _What is register-indirect with post increment addressing. Is it useful? Is it necessary?_   

   This uses the address register as the effective address but then increments the value in the address register.   
   EA = [An], [An] ← [An] + N

1. _What are the supported data types? What does it mean when a processor “supports” a data type?_   

   The data types supported by the M68000 MPUs are bit data, integer data of 8, 16, and
32 bits, 32-bit addresses, and binary-coded-decimal data. To "support" means the processor knows how these values are stored in memory and therefore knows how to extract them and perform operations on them appropriately.

1. _What endian is the 68000?_   

   Big endian -- high byte is stored in low address

1. _Looking at Table 3-4, Read/Write is listed as HI-Z in some situations. Why?_   

   If the bus is relinquished so that an external device can use the bus, the Read/Write signal moves into a HI-Z state in order to avoid a bus fight.

1. _Does the 68000 provide a non-maskable interrupt?_   

   Yes. Interrupt level 7 is non-maskable.

1. _What is an autovector interrupt?_   

   An interrupt which is associated with an interrupt vector number based solely on its priority. Thus, it is an "auto" interrupt vector.

1. _If it is not an auto vector interrupt, how does the 68000 know what interrupt is firing?_   

   It initiates an interrupt acknowledge cycle during which it retrieves the vector number from the bus.

1. _What is the signal AS? When is it asserted?_   

   This three-state signal indicates that the information on the address bus is a valid
address. It is asserted as part of any read/write opperation.

1. _What is the signal DTACK? When is it asserted?_   

   This input signal indicates the completion of the data transfer. When the processor
recognizes DTACK during a read cycle, data is latched, and the bus cycle is terminated.
When DTACK is recognized during a write cycle, the bus cycle is terminated.

1. _Does the 68000 use an asynchronous or synchronous bus?_   

   Asynchronous

1. _What is a read-modify-write cycle? Why is it useful? Is it essential?_   

   The read-modify-write cycle performs a read operation, modifies the data in the arithmetic
logic unit, and writes the data back to the same address. The address strobe (AS) remains
asserted throughout the entire cycle, making the cycle indivisible. The test and set (TAS)
instruction uses this cycle to provide a signaling capability without deadlock between
processors in a multiprocessing environment.

1. _What is the purpose of BGACK?_

   This input indicates that some other device has become the bus master. This signal
should not be asserted until the following conditions are met:   
   1. A bus grant has been received.   
   2. Address strobe is inactive, which indicates that the microprocessor is not using the
bus.   
   3. Data transfer acknowledge is inactive, which indicates that neither memory nor
peripherals are using the bus.   
   4. Bus grant acknowledge is inactive, which indicates that no other device is still
claiming bus mastership.   

1. _What is the purpose of DS?_

   This three-state signal and R/W control the flow of data on the data bus of the
MC68008. If asserted the data on the bus in NOT valid.

1. _How many states are in a bus cycle?_   

   8

1. _What purpose do the function codes (FC0, FC1, FC2) serve?_   

   These function code outputs indicate the mode (user or supervisor) and the address
space type currently being accessed. The function code outputs
are valid whenever AS (Address Strobe) is active.

1. _What is “wire-or” (5.2.1)? You may need to search the internet to find the answer to this one._   

   The wired OR connection electrically performs the Boolean logic operation of an OR gate, using a pull down resistor and one diode per input.

   ![](https://upload.wikimedia.org/wikipedia/en/8/82/WiredOR.JPG)

1. _What is fully asynchronous operation? What is the key idea?_   

   The designer of a fully asynchronous system can make no assumptions about address setup time, which could be used to improve performance. With the system clock frequency known, the slave device can be designed to decode the address bus before recognizing an address strobe.

1. _What is pseudo-synchronous operation? (5.7)_   

   A device can use a clock at the same frequency as the system clock (e.g., 8, 10, or 12.5, 16, and 20MHz), but without a defined phase relationship to the system clock. This mode of operation is pseudo-asynchronous; it increases performance by observing timing parameters related to the system clock frequency without being completely synchronous with that clock. A memory array designed to operate with a particular frequency processor but not driven by the processor clock is a common example of a pseudo-asynchronous device.

1. _What is fully synchronous operation? (5.8)_   

   In some systems, external devices use the system clock to generate DTACK and other asynchronous input signals. This synchronous operation provides a closely coupled design with maximum performance, appropriate for frequently accessed parts of the system. For example, memory can operate in the synchronous mode, but peripheral devices operate asynchronously. For a synchronous device, the designer uses explicit timing information. These specifications define the state of all bus signals relative to a specific state of the processor clock.

1. _Does fully asynchronous operation provide the best possible performance?_   

   No; fully synchronous.

1. _In Figure 5-37, Input Synchronizers are shown. Why did the designers of the 68000 include them?_   

   These latches quickly resolve a marginal signal into a valid state.

1. _What does it mean when it says “no defined phase relationship to the CPU clock”?_   

   In other words, the peripheral clock has no benefit of being related to the CPU clock by a simple phase difference -- they are completely different clocks.

1. _What does item 31 in the table on 10-25 refer to, in plain English?_    

   The setup time from when DTACK is asserted until the data on the bus is valid.

1. _When does the 68000 recognize a bus error?_   

   This input signal indicates a problem in the current bus cycle. The problem may be the
following:
   1. No response from a device.   
   2. No interrupt vector number returned.   
   3. An illegal access request rejected by a memory management unit.   
   4. Some other application-dependent error.   

   Either the processor retries the bus cycle or performs exception processing, as
determined by interaction between the bus error signal and the halt signal.
