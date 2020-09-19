### 1. 中断的类型:
*   本地及外部中断(Native and foreign interrupts)?
*   IRQ 和 FIQ.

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

### 4. 中断怎么转发?
中断路由由 SCR 寄存器来控制

**normal world 的中断路由:**  
secure interrupts trap to the Monitor that will forward to optee_os. 注意: secure 中断直接monitor的interrupt vector.  
non-secure interrupts to the executing world exception vector.

**secure world 的中断路由:**  
secure and non-secure interrupts to the executing optee_os exception vector. optee_os shall forward the non-secure interrupts to the normal  
world. Optee_os non-secure interrupts are always trapped in the state vector of the executing world.   
This is reflected by a static value of SCR_(IRQ|FIQ).  

## User Case:
### 1. normal world 进入 secure world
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


### 2. 处理normal world的 non secure 中断:

This section uses the Arm GICv1/v2 conventions: IRQ signals non-secure interrupts while FIQ signals secure interrupts. On a GICv3 configuration, one should exchange IRQ and FIQ in this section.

Forward a Foreign Interrupt from Secure World to Normal World

When an IRQ is received in secure world as an IRQ exception then secure world:
**当secure world收到IRQ**
  - 进入optee OS的 IRQ handler
  - 保存 trusted thread的上下文
  - Disable 中断.
  - 切换到 entry stack.
  - 发SMC 给ATF,进入ATF.
  - ATF恢复normal world 上下文 返回 Normal world 处理中断. 
  - Normal world处理完毕后, 发SMC回ATF.
  - ATF 恢复 secure world 上下文 切换回secure world. Optee 从IRQ handler 返回.

![](https://github.com/zjchen666/optee_os/blob/master/irq.png)
