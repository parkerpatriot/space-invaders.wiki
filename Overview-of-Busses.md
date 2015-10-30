# Overview of Busses

### Resources

1. [[Wiki Entry for Bus | http://ee427plblabs.groups.et.byu.net/wiki/lib/exe/fetch.php?hash=d49919&media=http%3A%2F%2Fen.wikipedia.org%2Fwiki%2FBus_%28computing%29]]
1. [[http://en.wikipedia.org/wiki/Memory-mapped_I/O]]

### Study Questions & Answers

1.  _Early computer systems usually had 2 busses, one for memory, one for peripherals. True or false?_

   True

2. _Provide two reasons why engineers added interrupts to computer systems._

   Early computer programs performed I/O by waiting in a loop for the peripheral to become ready. This was a waste of time for programs that had other tasks to do. Also, if the program attempted to perform those other tasks, it might take too long for the program to check again, resulting in loss of data.

3. _What is a serious drawback for simple bus systems, i.e., those systems that use a single bus to communicate with memory and all peripherals?_

   All the equipment on the bus has to talk at the same speed, as it shared a single clock. Increasing the speed of the CPU becomes harder, because the speed of all the devices must increase as well.

   ![Single Sytem Bus](https://upload.wikimedia.org/wikipedia/commons/thumb/6/68/Computer_system_bus.svg/400px-Computer_system_bus.svg.png)


4. _Why were peripheral-independent busses like AGP IDE, and SCSI developed?_

   Peripherals were outpacing bus speeds and there was a need for new high-speed buy standards.

5. _How does an internal bus differ from an external bus?_

   The internal bus, also known as internal data bus, memory bus, system bus or Front-Side-Bus, connects all the internal components of a computer, such as CPU and memory, to the motherboard. Internal data buses are also referred to as a local bus, because they are intended to connect to local devices. This bus is typically rather quick and is independent of the rest of the computer operations.

   The external bus, or expansion bus, is made up of the electronic pathways that connect the different external devices, such as printer etc., to the computer.

6. _How does a bus that communicates across a backplane differ from an internal or front-side bus?_

   A backplane bus system is used to connect peripherals directly to CPU pin, whereas a front-side bus connects the CPU to its memory controller and internal resources only.

7. _What is linear addressing? What is good/bad about it?_

   Requires no decoding, but wastes a lot of address space.

8. _What is partial addressing? What is good/bad about it?_

   Requires cheaper decoding hardware, but not a good choice of all the CPU memory locations are needed. It can only "partially" address the available memory locations.

9. _What is exhaustive addressing? What is good/bad about it?_

  Takes advantage of all memory locations but requires more thorough address bus decoding (all lines must be evaluated) 

10. _What is address decoding circuitry?_

   The hardware of the system is arranged so that devices on the address bus will only respond to particular addresses which are intended for them, while all other addresses are ignored. This is the job of the address decoding circuitry, and that establishes the memory map of the system.

11. _What is DMA?_

   Direct Memory Access

12. _How do I/O instructions affect DMA?_

   A device's direct memory access (DMA) is not affected by CPU-to-device communication methods, like memory mapping. This is because by definition DMA is a memory-to-device communication method that bypasses the CPU.

13. _What is memory-mapped I/O?_

   Memory locations which constitute the communication lines with a particular I/O device. In other words, the CPU uses the same address bus to address the I/O devices.



14. _What is port-mapped I/O?_

   Port-mapped I/O often uses a special class of CPU instructions designed specifically for performing I/O, such as the in and out instructions found on microprocessors based on the x86 and x86-64 architectures. In other words, it uses a different addressing scheme and utilizes a specialized instruction set.

   From software perspective, slight disadvantage because more instructions are required to accomplish the same task. e.g., if we wanted to test one bit on  a memory mapped port, there is a singly instruction to test a bit in memory, but for ports we must read the data into a register then test the bit.   

15. _Name one benefit of memory-mapped I/O?_

   The processor architecture can remain the same, allowing it to operate faster, unencumbered by a special I/O instruction set.   

16. _What is a bus cycle?_

    The bus cycle is the cycle or time required to make a single read or write transaction between the cpu and the external memory.   