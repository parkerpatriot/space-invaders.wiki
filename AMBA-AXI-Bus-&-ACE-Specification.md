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

   True.

1. _(T or F) AXI channels are bidirectional._   

   False. Each AXI channel transfers information in only one direction.

1. _What is a register slice? What advantage do they provide?_   
    
   A register slice is a memory block/buffer which can latch data on the bus. This makes possible:
    * a trade-off between cycles of latency and maximum frequency of operation
    * a direct, fast connection between a processor and high performance memory, but to use simple register slices to isolate a longer path to less performance critical peripherals.

1. _Why is it important that reset deassertion occur on the rising edge of ACLK?_   

   To keep the signals dependent on RESETn synchronous. ARVALID, AWVALID, or WVALID, require at least one clock cycle after RESETn has been deasserted before they can be driven HIGH .

1. _All 5 channels use the same VALID/READY handshake process. Please explain exactly when the handshake occurs._   

   

   **Q: On master and slave interfaces there must be no combinatorial paths between input and output signals. Why?**

1. (T or F) A slave can assert a VALID signal.
1. (T or F) A master can assert a READY signal.
1. (T or F) The source can wait for the READY signal before asserting VALID.
1. (T or F) The source can assert the READY signal before a VALID signal arrives.
1. Who (Master or Slave) sources AWVALID?
1. Who (Master or Slave) sources RVALID?
1. Who (Master or Slave) sources ARREADY?
1. How many channels are involved in every read operation?
1. How many channels are involved in every write operation?
1. (T or F) The master can wait for the slave to assert ARREADY before asserting ARVALID.
1. (T or F) The slave can wait for ARVALID to be asserted before it asserts ARREADY.
1. Name the signals involved in the handshake for the Read Data Channel.

These are extra questions that can be ignored for the quiz but we may discuss them if we have time

1. (T or F) The slave can assert BVALID as soon as WVALID and WREADY are asserted.
1. What is a “beat”?
1. (T or F) The slave can terminate a burst if an error occurs.
1. (T or F) The master can terminate a burst if an error occurs.
1. (T or F) All bus transactions are bursts.
1. How does the slave indicate the success or failure of a read or write transaction?