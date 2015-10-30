# Introduction to MircroBlaze
***

### Resources

### Study Questions & Answers

1. _How many 32-bit general-purpose registers?_   

   32

1. _How many operands? addressing modes?_   

   Three operands; two address modes   

1. _What does “single-issue” pipeline mean?_   

   A single instruction processed at a time (no parallelism); each stage takes one clock cycle to complete.   

1. _What does SPR[x] refer to?_   

   Special Purpose Register number x

1. _What do Ra, Rb and Rd refer to?_   

   General purpose registers (operand a, b and destination)

1. _What is an immediate operand?_   

   The operand is contained in the instruction itself.   

1. _What is the difference between a Type A and Type B instruction?_  
 
   Type A takes two operands, Type B takes one operand and an immediate.  

1. _What operation does the instruction AddKC perform?_   

    Add with Carry and Keep Carry (AddKC)   

1. _What value does register R0 contain at all times?_   
   
   Zero

1. _Which registers are considered general-purpose?_   
   
   R0-R31 (although some are dedicated)

1. _What is R14 used for?_   

   Return addresses for interrupts   

1. _What is R15 used for?_   

   Return addresses for user vectors

1. _What pipeline depths does the microblaze support? Why does it support different pipeline depths?_   
   
   3-stage and 5-stage pipelines; used for optimizing area and performance respectively

1. _What is a delay slot?_   

   It is a slot that effectively flushes the fetch pipeline stage and reduces branch penalty from two clock cycles to one

1. _What is the branch target cache?_   

   It stores the branch target address for all delay slots   

1. _Does microblaze prefetch instructions? What is prefetching?_   

   Pre-loading instructions from memory and placing them in quick-access buffer.

1. _What determines how long it takes for the Microblaze to to enter the interrupt service routine once it detects the interrupt?_   

  The configuration of the processor and the latency of the memory controller storing the interrupt vectors

1. _What is a volatile register?_   

   Caller-save register; they are temporary and do not retain values across function calls 
  
1. _Is R14 a volatile register?_ 

   No, it is dedicated

1. _What is a non-volatile register?_ 

   Callee-save registers; it retains its values across function calls.   

1. _What is a dedicated register?_   

   It is a register dedicated (by convention) to a specific purpose. The programmer should avoid using them for any other purpose other.


1. _The microblaze memory model consists of 4 areas. What are they named and what will they contain at run-time (after being loaded)?_  
  
   1. Small Data Area: global initialized variables   
   1. Data Area: large initialized variables   
   1. Common un-initialized area: uninitialized global variables 
   1. Literals/Constants: constants