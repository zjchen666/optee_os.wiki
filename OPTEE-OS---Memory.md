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

## MMU
### 转换表
OP-TEE 使用1级转换表, 
 - 4 GB TTBR1 for OP-TEE OS
 - 32MB TTBR 0 for TA
 - Memory space between small and large translation table is configured by TTBRC.???  
 - 转换表是转换表size对齐的, 转换表是静态分配的以避免内存碎片.  
 - 每个线程都有一个32MB的转换表,  

### 页表缓存 (Page table cache)
 - 页表使用cache来管理 pgt_alloc()/pgt_free()  
 - 转换表用memory pool管理, 数量有限, 分配时需要等待.

### Identity map  

### 页表缓存的配置.
 - 静态分配 (CFG_WITH_PAGER=n)
This is the easiest configuration. All page tables are statically allocated in the .nozi.pgt_cache section. pgt_alloc() allocates tables from the free-list and pgt_free() returns the tables directly to the free-list.

 - 动态分配 With paging enabled (CFG_WITH_PAGER=y)
Page tables are allocated as zero initialized locked pages during boot using tee_pager_alloc(). Locked pages are populated with physical pages on demand from the pager. The physical page can be released when not needed any longer with tee_pager_release_phys().

 - With CFG_WITH_LPAE=y ???   
each translation table has the same size as a physical page which makes it easy to release the physical page when the translation table isn’t needed any longer. With the short-descriptor table format (CFG_WITH_LPAE=n) it becomes more complicated as four translation tables are stored in each page. Additional bookkeeping is used to tell when the page for used by four separate translation tables can be released.

 - With paging of user TA enabled (CFG_PAGED_USER_TA=y) ???   
With paging of user TAs enabled a cache of recently used translation tables is used. This can save us from a storm of page faults when restoring the mappings of a recently unmapped TA. Which translation tables should be cached is indicated with reference counting by the pager on used tables. When a table needs to be forcefully freed tee_pager_pgt_save_and_release_entries() is called to let the pager know that the table can’t be used any longer.

When a mapping in a TA is removed it also needs to be purged from cached tables with pgt_flush_ctx_range() to prevent old mappings from being accidentally reused.

### 切换到用户态
 - kernel 的转换表要被释放的恢复.
 - CFG_WITH_LPAE=n CFG_CORE_UNMAP_CORE_AT_EL0=y

### 切换到normal world
 - 页表要重新配置