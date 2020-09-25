## Optee OS Entry Points
**Where?**:  thread_optee_smc_a64.S  
**Caller?** : ATF -> Opteed_main.c -> optee_vector_table.  
**How does caller get it?** : OPTEE SPD 第一次进入OPTEE后,返回 thread_vector_table给ATF (entry_64.S)  
**Entry**:  
>     std call entry - vector_std_smc_entry
>     fast call entry - vector_fast_smc_entry

## RPC
**有那些RPC类型?**  
    1. share memory alloc/free  
    2. Foreign interrupt  
    3. function:  
        - get_time  
        - wait_queue    
        - suspend  
        - share memory alloc/free(和1的区别?)  
        - supplicant command 
  
**谁来handle?** optee driver(optee/rpc.c)  

## Create/resume Thread
## Thread Context
## TA loading
## 系统调用 
**Where?** core/arch/arm/tee/arch_svc.c  