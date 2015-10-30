1. _Which interrupt type does the processor in your specific expect: level-sensitive or edge-sensitive (rising or falling) interrupts? Hint: Look in the system assembly view in XPS._   

   Level 

1. _Can you change the interrupt type (see question above) without rebuilding the hardware?_

   No

1. _What is the difference between an edge-sensitive and a level-sensitive interrupt?_ 


   When using level-sensitive interrupts, the Interrupt input must remain set until MicroBlaze has taken the interrupt, and jumped to the interrupt vector. Software must clear the interrupt before returning from the interrupt handler. If not, the interrupt is taken again, as soon as interrupts are enabled when returning from the interrupt handler.

   When using edge-sensitive interrupts, MicroBlaze detects and latches the Interrupt input edge, which means that the input only needs to be asserted one clock cycle. The interrupt input can remain asserted, but must be deasserted at least one clock cycle before a new interrupt can be detected. The latching of an edge sensitive interrupt is independent of the IE bit in MSR. Should an interrupt occur while the IE bit is 0, it will immediately be serviced when the IE bit is set to 1.

1. _What bit in the Machine Status Register determines if the microblaze processor reacts to interrupts?_

   30

1. _When the processor reacts to the interrupt, what steps does it take?_

   It disables further interrupts, then jumps to an absolute fixed address. 0x0000_0010

1. _What limitations are there to the approach taken by the MicroBlaze? For example, most processors allow the interrupt handler to be interrupted by a high-priority interrupt. Does the microblaze support this?_ 

   It only supports it if it is wired to enable different peripherals to cause interrupts.

1. _After reading this documentation and based upon your experience with Lab 2, what do you think these function do: `microblaze_enable_interrupts()`, `microblaze_disable_interrupts()`, `microblaze_register_handler()`? Be specific, try to figure out exactly what they do._ 

   The enable and disable interrupts set/reset bit 30 (IE) of the MSR. The register handler places a function handle (address) in the interrupt vector table.

Answer the following questions after carefully reading the reading assignment:  

1. _Do you need to disable microblaze interrupts in your interrupt handler?_   

   No

1. _Do you need to re-enable microblaze interrupts in your interrupt handler?_    

   No

1. _If you are worried about handling a very high priority interrupt, should you re-enable interrupts in your interrupt handler?_   

   Yes

1. Do you need to enable interrupts at all? Yes
1. Are there advantages to the way that the microblaze handles interrupts? If so, what are they? 
1. This prevents long lockouts of other (possibly higher priority) interrupts
1. Are there disadvantages to the way that the microblaze handles interrupts? If so, what are they? Handlers have to be short, most of the work is left to the application