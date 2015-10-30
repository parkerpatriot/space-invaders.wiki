# APIs for Programming IP Blocks

### Reading

Xilinx Material

* xgpio.h
* xgpio_l.h
* xgpio.c
* xintc_l.h   
(located in hello_world_bsp_0/microblaze_0/libsrc)
* xparameters.h    
(located in hello_world_bsp_0/microblaze_0/include)


### Study Questions & Answers

1. What does `XGpio_WriteReg()` do? What functions call it? Is it a function or a macro?

   `XGpio_WriteReg()` is a marcro which writes a value to a GPIO register (32 bit write). It is utilized by both `XGpio_SetDataDirection()` and `XGpio_DiscreteWrite()`. The macro maps to the following routine: `XGpio_Out32((BaseAddress) + (RegOffset), (u32)(Data))`   
(see also `XINT_I.H`)   

2. `XIntc_EnableIntr()` accepts two parameters: BaseAddress and EnableMask. What are these parameters? Is it a function or a macro?

  Parameters are u32; `XIntc_EnableIntr()` is a macro 

3. What is the purpose of `XIN_IAR_OFFSET`?

   Contains the offset for referencing the Interrupt Acknowledge Register (IAR)

4. What service do you think that the macro `Xil_Out32` performs? Can you find where this function is defined?

   This macro performs an output operation for a 32-bit memory location by writing the specified value to the specified address. It can be found in `xil_io.h`

5. What does the xparameters.h file contain? Why is this file significant?

   Contains the memory maps, device IDs, and other parameters necessary for referencing peripherals, registers, interrupt hardware, etc.   

6. What is the significance of XPAR_PUSH_BUTTONS_5BITS_BASEADDR (contained in the xparameters.h file)?

   This is the base memory address of the button peripherals. This is the address we used to reference the buttons in hardware.