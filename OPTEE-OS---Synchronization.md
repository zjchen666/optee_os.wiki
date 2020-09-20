## Synchronization Primitives
### Spin Lock:  
 - interrupt disabled before take it.
### Mutex:
  - Implemetation: Spin Lock + wait queue. 
  - 睡眠怎么办? RPC 回normal world 睡眠. 唤醒后从normal world回来.
  - unlock 时如果有在mutex上睡眠的线程, 要RPC回normal world唤醒.
###
