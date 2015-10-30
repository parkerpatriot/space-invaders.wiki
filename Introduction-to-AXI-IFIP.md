# Introduction to AXI IFIP

***

### Resources

Documentation: [AXI Lite IFIP](http://ee427plblabs.groups.et.byu.net/wiki/lib/exe/fetch.php?media=axi_lite_ipif_ds765.pdf)


### Study Questions & Answers

1. _What is the purpose of the IPIF?_   

   Provides a convenient interface to the AXI bus.

1. _How many data busses does the IPIF provide to the user logic?_

   Two; read/write bus.

1. _What is the difference between the Chip Select Bus and the Read Chip Enable Bus and Write Chip Enable Bus?_
1. _What function does C_DPHASE_TIMEOUT control?_   

   Read or write transactions into the holes in the address space are addressed by the Data Phase Time out. If there is no response from the IP for a particular read or write transaction, the IPIF waits for the `C_DPHASE_TIMEOUT` clocks cycles from the assertion of `S_AXI_AWVALID/S_AXI_ARVALID` and sends the response to AXI interconnect. If the `C_DPHASE_TIMEOUT = 0`, the counter is not implemented in the design.

1. _When you look at the Bus2IP and IP2Bus signals, which ones are master → slave and which ones are slave → master?_   

   Bus2IP (master-to-slave); IP2Bus (slave-to-master)   

1. _(T or F) I would be better off just interfacing directly to the AXI bus and not use the IFIP?_   

   False