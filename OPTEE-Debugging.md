## Log System

![image](https://github.com/zjchen666/optee_os/assets/33012472/9665bdd3-c9d2-4dec-bc54-3e3d9e18cc99)

### TA log ###
```
#define TRACE_MIN       0
#define TRACE_ERROR     1
#define TRACE_INFO      2
#define TRACE_DEBUG     3
#define TRACE_FLOW      4
#define TRACE_MAX       TRACE_FLOW

/* Trace level of the casual printf */
#define TRACE_PRINTF_LEVEL TRACE_ERROR

// CFG_TEE_TA_LOG_LEVEL is defined in the Makefile of TA
./ta/mk/ta_dev_kit.mk:72:cppflags$(sm) += -DTRACE_LEVEL=$(CFG_TEE_TA_LOG_LEVEL)
```

