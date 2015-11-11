# AMBA AXI Bus & ACE Specification

***

#### Study Questions & Answers

1. _How many transaction channels are in the AXI architecture?_   

   5 channels:   
   * read address
   * read data
   * write address
   * write data
   * write response   

1. _How many of the transaction channels are related to read transactions? How many are related for write transactions?_   

   2 read channels; 3 write channels

1. _What is the purpose of the Write Response Channel?_   

   The purpose of the write response channel is to signal the completion of a data transfer to the master.

1. _What is the allowable minimum width for the read data channel? for the write data channel?_   

   8 bits + 1 strobe; 8 bits + 1 strobe   

1. _What is the maximum allowable width for the read data channel? for the write data channel?_   

   1024 bits + 1 strobe; 1024 bits + 128 strobes   

1. _(T or F) The master can perform write transactions without slave acknowledgement for previous write transaction._   

   Write data channel information is always treated as buffered, so that the master can perform write transactions without slave acknowledgement of previous write transactions.   

1. _(T or F) AXI supports multiple address and data busses._   

   False.

1. _(T or F) AXI channels are bidirectional._   

   False. Each AXI channel transfers information in only one direction.

1. _What is a register slice? What advantage do they provide?_   
    
   A register slice is a memory block/buffer which can latch data on the bus. This makes possible:
    * a trade-off between cycles of latency and maximum frequency of operation
    * a direct, fast connection between a processor and high performance memory, but to use simple register slices to isolate a longer path to less performance critical peripherals.

1. _Why is it important that reset deassertion occur on the rising edge of **ACLK**?_   

   To keep the signals dependent on **RESETn** synchronous. Flip-flops must have time to stabilize before sampling on the next clock edge. For instance, **ARVALID**, **AWVALID**, or **WVALID**, require at least one clock cycle after **RESETn** has been deasserted before they can be driven HIGH.

1. _All 5 channels use the same **VALID**/**READY** handshake process. Please explain exactly when the handshake occurs._   

   The source presents the data and asserts **VALID**. The destination then asserts **READY**. Transfer occurs only when both the **VALID** and **READY** signals are HIGH. Once **VALID** is asserted it must remain asserted until the handshake occurs, at a rising clock edge at which **VALID** and **READY** are both asserted.

1. _On master and slave interfaces there must be no combinatorial paths between input and output signals. Why?_   

   Due to synchronous requirements. **READY** and **VALID** cannot overlap at odd times.

1. _(T or F) A slave can assert a **VALID** signal._   

   True; **BVALID**

1. _(T or F) A master can assert a **READY** signal._   

   True; **BREADY**

1. _(T or F) The source can wait for the **READY** signal before asserting **VALID**._   

   False; a source is not permitted to wait until **READY** is asserted before asserting **VALID**.

1. _(T or F) The source can assert the **READY** signal before a **VALID** signal arrives._   

   False

1. _Who (Master or Slave) sources **AWVALID**?_   

   Master

1. _Who (Master or Slave) sources **RVALID**?_   

    Slave

1. _Who (Master or Slave) sources **ARREADY**?_    

    Slave

1. _How many channels are involved in every read operation?_    

   2 channels

1. _How many channels are involved in every write operation?_    

   3 channels

1. _(T or F) The master can wait for the slave to assert **ARREADY** before asserting **ARVALID**._   

   False

1. _(T or F) The slave can wait for **ARVALID** to be asserted before it asserts **ARREADY**._    

   True

1. _Name the signals involved in the handshake for the Read Data Channel._   

   **RREADY**, **RVALID**, **RLAST**

These are extra questions that can be ignored for the quiz but we may discuss them if we have time

1. (T or F) The slave can assert BVALID as soon as WVALID and WREADY are asserted.
1. What is a “beat”?
1. (T or F) The slave can terminate a burst if an error occurs.
1. (T or F) The master can terminate a burst if an error occurs.
1. (T or F) All bus transactions are bursts.
1. How does the slave indicate the success or failure of a read or write transaction?