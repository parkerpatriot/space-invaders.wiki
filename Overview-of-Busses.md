# Overview of Busses

### Reading

1. [[Wiki Entry for Bus | http://ee427plblabs.groups.et.byu.net/wiki/lib/exe/fetch.php?hash=d49919&media=http%3A%2F%2Fen.wikipedia.org%2Fwiki%2FBus_%28computing%29]]
1. [[http://en.wikipedia.org/wiki/Memory-mapped_I/O]]

### Q&A

1. _Early computer systems usually had 2 busses, one for memory, one for peripherals. True or false?_

True

2. _Provide two reasons why engineers added interrupts to computer systems._

Early computer programs performed I/O by waiting in a loop for the peripheral to become ready. This was a waste of time for programs that had other tasks to do. Also, if the program attempted to perform those other tasks, it might take too long for the program to check again, resulting in loss of data.

3. _What is a serious drawback for simple bus systems, i.e., those systems that use a single bus to communicate with memory and all peripherals?_

All the equipment on the bus has to talk at the same speed, as it shared a single clock. Increasing the speed of the CPU becomes harder, because the speed of all the devices must increase as well.

![Single Sytem Bus](https://upload.wikimedia.org/wikipedia/commons/thumb/6/68/Computer_system_bus.svg/400px-Computer_system_bus.svg.png)


4. _Why were peripheral-independent busses like AGP IDE, and SCSI developed?_

High-speed data transfers

5. _How does an internal bus differ from an external bus?_

The internal bus, also known as internal data bus, memory bus, system bus or Front-Side-Bus, connects all the internal components of a computer, such as CPU and memory, to the motherboard. Internal data buses are also referred to as a local bus, because they are intended to connect to local devices. This bus is typically rather quick and is independent of the rest of the computer operations.

The external bus, or expansion bus, is made up of the electronic pathways that connect the different external devices, such as printer etc., to the computer.

6. How does a bus that communicates across a backplane differ from an internal or front-side bus?

A backplane bus system is used to connect peripherals directly to CPU pin, whereas a front-side bus connects the CPU to its memory controller and internal resources only.

7. What is linear addressing? What is good/bad about it?



8. What is partial addressing? What is good/bad about it?
9. What is exhaustive addressing? What is good/bad about it?
10. What is address decoding circuitry?
11. What is DMA?
12. How do I/O instructions affect DMA?
13. What is memory-mapped I/O?
14. What is port-mapped I/O?
15. Name one benefit of memory-mapped I/O?
16. What is a bus cycle?