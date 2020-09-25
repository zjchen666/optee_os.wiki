## Optee OS Entry Points
**Where?**:  thread_optee_smc_a64.S  
**Caller?** : ATF -> Opteed_main.c -> optee_vector_table.  
**How does caller get it?** : OPTEE SPD 第一次进入OPTEE后,返回 thread_vector_table给ATF (entry_64.S)  
**Entry**:  
>     std call entry - vector_std_smc_entry
>     fast call entry - vector_fast_smc_entry

## RPC
**有那些RPC类型?**
