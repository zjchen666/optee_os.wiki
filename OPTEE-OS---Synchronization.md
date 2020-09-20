## Synchronization Primitives
### Spin Lock:  
 - interrupt disabled before take it.
### Mutex:
  - Implemetation: Spin Lock + wait queue. 
  - 睡眠怎么办? RPC 回normal world 睡眠. 唤醒后从normal world回来.
  - unlock 时如果有在mutex上睡眠的线程, 要RPC回normal world唤醒.
### condition variable:  
  - 注意要和mutex 一起使用,什么情况下使用?  
  - 为很么没有semphore? 和semphore的区别?  
  