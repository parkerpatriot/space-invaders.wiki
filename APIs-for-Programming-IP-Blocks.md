# APIs for Programming IP Blocks

### Reading

Read through the following files that are #include'd in the skeleton file that I gave you:

xgpio.h, xgpio_l.h, xgpio.c
xintc_l.h
These files are located in the the following directory: hello_world_bsp_0/microblaze_0/libsrc

Also, look at the xparameters.h file that is contained in the following directory: hello_world_bsp_0/microblaze_0/include


### Q&A

1. What does `XGpio_WriteReg()` do? What functions call it? Is it a function or a macro?

   `XGpio_SetDataDirection()` and `XGpio_DiscreteWrite()`   
Function is a macro: `XGpio_Out32((BaseAddress) + (RegOffset), (u32)(Data))`   
See `XINT_I.H`   

2. `XIntc_EnableIntr()` accepts two parameters: BaseAddress and EnableMask. What are these parameters? Is it a function or a macro?

  Parameters are u32; `XIntc_EnableIntr()` is a macro 

3. What is the purpose of `XIN_IAR_OFFSET`?

   Interrupt Acknowledge Register

4. What service do you think that the macro `Xil_Out32` performs? Can you find where this function is defined?

   `xil_io.h`; perform an output operation for a 32-bit memory location by writing the specified value to the specified address.

5. What does the xparameters.h file contain? Why is this file significant?

   Contains the memory map and device IDs

6. What is the significance of XPAR_PUSH_BUTTONS_5BITS_BASEADDR (contained in the xparameters.h file)?

   This is the base memory address of the button peripherals. This is the address we used to reference the buttons in hardware.