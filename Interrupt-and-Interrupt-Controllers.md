# Interrupt and Interrupt Controllers
#### Interrupt Controller, Fixed Interval Timer and GPIO, and Microblaze Interrupts

***

### Resources

![](http://ee427plblabs.groups.et.byu.net/wiki/lib/exe/fetch.php?w=800&tok=2df2d5&media=lab1systemdiagram.jpg)

### Study Questions & Answers

1. _What C functions do you use to enable/disable interrupts for the Microblaze?_

   `void microblaze_enable_interrupts(void)'   
   `void microblaze_disable_interrupts(void)`

2. _What C function do you invoke to register an interrupt routine with the Microblaze?_   

   `void microblaze_register_handler(XInterrupt Handler Handler, void *DataPtr)`  

3. _Name one of the registers used to enable interrupts on the GPIO block._   

   Global Interrupt Enable Register (GIE)   

4. _Name one of the registers used to enable interrupts on the Interrupt Controller._

   Interrupt Enable Register (IER)

5. How do you configure the Fixed-Interval Timer (FIT) so that it generates interrupts at the frequency that you desire?

   By setting the FIT parameter `C_NO_CLOCKS` which is the number of clock cycles between strobes(interrupts)