## OPTEE SPD
   1. opteed_main.c
   2. opteed_setup()
   3. opteed_init()
   4. opteed_smc_handler() - handle SMC call from OPTEE and normal world.   
       a. TEESMC_OPTEED_RETURN_ENTRY_DONE register optee_vector_table.  
       b. TEESMC_OPTEED_RETURN_FIQ_DONE
       c. TEESMC_OPTEED_RETURN_CALL_DONE
       d. recieve the Fast and yield call from normal world.  
   5. opteed_sel1_interrupt_handler() - handler for S-EL1 interrupt. enter into optee_fiq_entry() in OPTEE

## Optee OS Entry Points
**Where?**:  
    1. First Time entry. _start in entry_a64.S   
    2. runtime entry. thread_vector_table in thread_optee_smc_a64.S    
**Caller?** : ATF -> Opteed_main.c -> optee_vector_table(entry_a64.S).  

**How does caller get it?** :   
    1. OPTEE SPD 第一次进入OPTEE后,返回 thread_vector_table给ATF (entry_a64.S), ATF 把地址存到 optee_vector_table里.  
    2. 每次ATF返回Optee OS时,设置对应的entry到 el3_lr 寄存器里.                        
**Entry**:  
        1. std call entry(thread_optee_smc_a64.S) - vector_std_smc_entry 通过 thread_exit() thread_rpc() return to ATF.
> ---> vector_std_smc_entry -> thread_handle_std_smc (thread_optee_smc.c)      
> >  ----> thread_resume_from_rpc()(thread.c)   
> > > --------> thread_resume(thread_a64.S)  

> > ----> thread_alloc_and_run()(thread.c)  
> > >  --------> thread_resume(thread_a64.S) 
> > > > -----> entry_std.c, open_session/close session etc -> tee_ta_manger.c
> > > > > -----> user_ta.c user_ta_enter_invoke_cmd()-> thread_enter_user_mode(); -> thread.c 

2. fast call entry(thread_optee_smc_a64.S) - vector_fast_smc_entry
    >> ------> entry_fast.c

             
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
## Concurrency:
   Multi session or Multi TAs can be executed simultaneously https://github.com/OP-TEE/optee_os/issues/5983
## 系统调用 
**Where?** 
 >  user_ta_handle_svc(core/arch/arm/tee/arch_svc.c)  
 > > tee_svc_do_call (arch_svc_a64.S)

**OS 怎么知道是哪个进程call的系统调用？**   
A kernel system call executes within the context of the calling process, just at a different privilege level and with different support infrastructure. The Linux kernel has a per-CPU variable which tracks the current process, current_task; it uses that whenever it needs to know what the current process is. On a given CPU, the current task only changes when the scheduler decides, and the context switch takes care to save all the necessary information so that the kernel can keep track of what’s happening where. TSS(task state segment)
## thread context:
```cpp
struct thread_ctx {
	struct thread_ctx_regs regs;
	enum thread_state state;
	vaddr_t stack_va_end;
	uint32_t flags;
	struct core_mmu_user_map user_map;
	bool have_user_map;
#ifdef ARM64
	vaddr_t kern_sp;	/* Saved kernel SP during user TA execution */
#endif
#ifdef CFG_WITH_VFP
	struct thread_vfp_state vfp_state;
#endif
	void *rpc_arg;
	struct mobj *rpc_mobj;
	struct thread_shm_cache shm_cache;
	struct thread_specific_data tsd;
};
#endif /*__ASSEMBLER__*/
```
