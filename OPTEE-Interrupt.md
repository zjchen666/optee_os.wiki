### 1. 中断的类型:
*   本地及外部中断(Native and foreign interrupts)?
*   IRQ 和 FIQ. 区别？
*   EL3 always 处理 FIQ，No secure 用处理IRQ处理No secure interrupt，S-EL0/1 用IRQ处理secure interrupt，No-secure interrupt可以被S-EL0/1 的FIQ处理或直接被EL3处理

### 2. 谁来处理中断?
**secure interrupt**   
* 如果CPU在secure world, 直接被Optee OS处理.
* 如果CPU在normal world, trap到 ATF 转发 Optee OS 处理.

**non-secure interrupt**   
* 如果CPU在secure world, trap到 Optee OS, 转发nornal world 处理.
* 如果CPU在normal world, 直接被normal world OS 处理.

### 3. 哪里配置中断向量?
Monitor的 中断向量寄存器:   
VBAR_EL3 in AArch64 and MVBAR in Armv7-A/AArch32. Secure 状态标识位 SCR_NS.

secure world 和 Non secure world 的中断向量寄存器:  
VBAR_EL2 or VBAR_EL1 non-secure or VBAR_EL1 secure for AArch64.  
HVBAR or VBAR non-secure or VBAR secure for Armv7-A and AArch32.

### 4. 中断向量表初始化  
1. entry_a64.S reset_vect_table (empty exception vector)
2. thread_a64.S thread_init_vbr->elx_irq (real exception vector)  
3. thread_spmc_a64.S thread_forign_init_exit (return to ATF)

### 5. 中断怎么转发?
中断路由由 SCR_EL3 and HCR_EL2 寄存器来控制
* SCR_EL3(FIQ/IRQ). 
* HCR_EL2(FMO/IMO). 

**normal world 的中断路由:**  
secure interrupts trap to the Monitor that will forward to optee_os. 注意: secure 中断 直接进入Monitor的interrupt vector.  
non-secure interrupts to the executing world exception vector.

**secure world 的中断路由:**  
secure and non-secure interrupts to the executing optee_os exception vector. optee_os shall forward the non-secure interrupts to the normal  
world. Optee_os non-secure interrupts are always trapped in the state vector of the executing world.   
This is reflected by a static value of SCR_(IRQ|FIQ).  

### EL3 状态如何处理中断?  
 - 进入ATF 以后, IRQ & FIQ 关闭.  
 - Normal world的FIQ 由EL3处理.

### 注意事项 
 - 要区分: FIQ/IRQ 以及 Fast SMC/Standard SMC(SMC 是同步异常, FIQ/IRQ是中断异常)  ???

## User Case:
### 1. normal world 发送 SMC 请求, secure world 处理并返回
**进入和退出Trusted OS:**  
    - 每个 CPU 使用一个独立的entry stack 同时block  IRQ 和 FIQ.   
    - SMCs call分为 fast SMC 和 standard SMC 两种.  
**Fast SMCs**   
    - optee_os 执行在 entry stack上, 中断关闭直到返回 normal world.    
**Standard SMCs**   
    - optee_os 执行时中断不关闭.执行在trusted thread上. 如果外部中断(from normal world)发生. 上下文保存在 trusted thread 上.  
    - trusted thread 代码(core/arch/arm/kernel/thread.c)   
    - SMC request 执行完毕后释放线程 返回entry stack.只有在thread 执行的时候开中断.其他情况都关中断.   
    - 只要在entry stack上的时候, 中断都是关闭的. standard SMC返回normal world之前也要从thread 切换回 entry stack.  

![](https://github.com/zjchen666/optee_os/blob/master/tee_invoke.png)


### 2. 处理 IRQ(non secure 中断):

**a.当secure world收到IRQ**  
  - 进入optee OS的 IRQ handler
  - 保存 trusted thread的上下文
  - Disable 中断.
  - 切换到 entry stack.
  - 发SMC 给ATF,进入ATF.
  - ATF恢复normal world 上下文 返回 Normal world 处理中断. 
  - Normal world处理完毕后, 发SMC回ATF.
  - ATF 恢复 secure world 上下文 切换回secure world. Optee 从IRQ handler 返回.

![](https://github.com/zjchen666/optee_os/blob/master/irq.png)  
**b.当normal world收到IRQ**  
  - normal world OS 直接处理  

### 处理 FIQ  

**a.normal world 收到 FIQ**  
 - 进入 EL3 ATF 向量表, 关IRQ和FIQ.
 - 保存 normal world context 恢复 secure world context from last secure world exit (which will have IRQ and FIQ blocked)
 - Clears SCR_FIQ when clearing SCR_NS, EL3 不处理FIQ.
 - 返回secure world , optee OS vector table处理FIQ.
 - 中断向量返回OPTEE OS. 
 - OPTEE OS issue SMC 返回normal world

**Normal world 收到 FIQ** 
![](https://github.com/zjchen666/optee_os/blob/master/fiq.png)  

**Normal 执行 IRQ时收到 FIQ**  
![](https://github.com/zjchen666/optee_os/blob/master/irq_fiq.png)  

**b.Secure World 收到 FIQ**  
 - Secure world 直接处理   

