# AMBA AXI Bus & ACE Specification Cont.

***
### Resources


### Study Questions & Answers

1. _A burst length of 256 is supported for what type of burst?_   

   INCR burst type

1. _Why must you be careful when discarding data when accessing a FIFO?_   

    Discarding read data that is not required can result in lost data when accessing a read-sensitive device such as a FIFO. When accessing such a device, a master must use a burst length that exactly matches the size of the required data transfer.

1. _How do you reduce the number of data transfers in a write burst?_   

    To reduce the number of data transfers in a write burst, the master can disable further writing by deasserting all the write strobes.

1. _What value must you assign to ARSIZE if you want to read 128 bytes in a single transfer?_   

   0b111

1. _What values are possible for ARSIZE if you want to read 128 bytes over multiple transactions (think about it, what is the difference between a transfer and a transaction)? Assume that the data read bus is 1024 wires wide._   

    0b000 - 0b011 (except 0b111 -- that would be one transaction)

1. _What limits the maximum number of bytes that can be transferred in a beat?_    

   The data bus size

1. _Explain the difference between a FIXED and INCR burst type._   
   
   INCR increments the address after every transfer. FIXED is used to access the same memory address over multiple transactions.

1. _Explain how to specify a INCR burst type?_   

   AxBURST[1:0] = 0b01

1. _How many write strobes are there for a 512-bit bus? a 256-bit bus? an 8-bit bus?_   

    64, 32, 1 (one for each byte) 

1. _What is a byte lane?_   

   groups of 8 bits each having a corresponding strobe signal to indicate the value on the byte lane is valid

1. _When does the master use different strobes for each beat of a transfer?_   

   When a master generates a transfer that is narrower than its data bus, the address and control information determine which byte lanes the transfer uses. In incrementing or wrapping bursts, different byte lanes are used on each beat of the burst.

1. _Explain how byte invariance works in your own words._    

   Data is written to memory exactly as it is passed on the bus.

   Byte lane 0 is bits 0-7 (also the lowest address)

1. For a fixed-width, 32-bit, little-endian slave, connected to a 32-bit bus, how should the byte lanes be connected to the slave?

    High byte to high bus byte, low bytes to low bus byte

1. _For a fixed-width, 8-bit, big-endian slave, connected to a 32-bit bus, how should the byte lanes be connected to the slave?_   

   Reversed; high byte to low bus byte, low byte to high bus byte

1. _Assume a starting address of 0X4, a 64-bit bus, and a 32-bit transfer. Which bits of the data bus will be written during the first transfer? Is this an aligned access?_   

    32-64; No.... **QUESTION**

1. _How does the slave indicate the success or failure of a read or write transaction?_   

   Using BxRESP   

1. _(T or F) The slave terminates the bus by transmitting an error response._   

   False

1. _(T or F) A slave can signal different responses for a burst write transaction._   

   True

1. _The AXI bus is asymmetric with regard to read and write channels, e.g., reads can have a response per transfer and writes have a single response per transaction. Why do you think they did things this way?_   

   ???

1. _How does AXI control ordering of transactions?_   

    Transaction IDs

1. _Why does performing transactions out of order potentially improve performance?_    

   By using AXI IDs, a master can issue transactions without waiting for earlier transactions to complete. This can improve system performance, because it enables parallel processing of transactions

1. _What is the read reordering depth? How is it used?_   

   The read data reordering depth is the number of addresses pending in the slave that can be reordered.

1. _How can you force order between read and write operations?_    

   

1. _(T or F) Once the master has sent all of the write data, the write transaction is complete._   

   False

1. _Why do master transaction IDs vary in bit-width?_    

   

1. _(T or F) Transactions issued by multiple masters with the same IDs must be performed in order._
1. What does this statement mean: Any write transaction for which it has issued a response must be observed by any subsequent write or read transaction, regardless of the transaction IDs (see Page A6-87).

The questions below correspond to the section on AMBA AXI4-Lite.

1. What is the burst length for a transaction?
1. (T or F) All accesses must be 32 or 64 bits wide.
1. (T or F) Slaves don't have to support byte slaves.
1. (T or F) Masters don't have to support byte slaves.
1. (T or F) AXI-Lite doesn't support multiple outstanding transactions because it does not support transaction IDs.
1. Explain ID reelection.
1. Why must you provide a bridge if the slave does not implement ID reflection?