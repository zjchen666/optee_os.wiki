### 中断的处理
**secure interrupt**   
* 如果CPU在secure world, 直接被Optee OS处理.
* 如果CPU在normal world, trap到 ATF 转发 Optee OS 处理.

**non-secure interrupt**   
* 如果CPU在secure world, trap到 Optee OS, 转发nornal world 处理.
* 如果CPU在normal world, 直接被normal world OS 处理.