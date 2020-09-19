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