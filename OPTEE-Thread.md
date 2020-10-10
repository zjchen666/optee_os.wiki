## Optee OS Entry Points
**Where?**:  thread_optee_smc_a64.S  
**Caller?** : ATF -> Opteed_main.c -> optee_vector_table.  
**How does caller get it?** : OPTEE SPD 第一次进入OPTEE后,返回 thread_vector_table给ATF (entry_64.S)  
**Entry**:  
        1. std call entry(thread_optee_smc_a64.S) - vector_std_smc_entry 通过 thread_exit() thread_rpc() return to ATF.  
        2. fast call entry(thread_optee_smc_a64.S) - vector_fast_smc_entry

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