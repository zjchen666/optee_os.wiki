## Memory

## Stack

**Temp stack** (small ~1KB)  
 bound to the CPU. 
Used when transitioning from one state to another. Interrupts are always disabled when using this stack, aborts are fatal when using the temp stack.  
**Abort stack** (medium ~2KB)  
bound to the CPU. 
Used when trapping a data or pre-fetch abort. 
Aborts 从user space 来, kill app.
Aborts 从kernel来, pager使用这个stack做页面申请的处理.  
**Thread stack** (large ~8KB)  
not bound to the CPU instead used by the current thread/task. 
Interrupts are usually enabled when using this stack.

**Register**  
SPSEL  
0b0 - Use SP_EL0 at all Exception levels.  
0b1 - Use SP_ELx for Exception level ELx.  

**Boot**- temp stack

**Entered from Normal world:**
For fast calls, temp stack is the only stack used.   
For normal calls, thread stack.  
**Exit to Normal World:**   
temp stack

## code 分析:  
 stack 的定义: ./core/arch/arm/kernel/thread.c   
