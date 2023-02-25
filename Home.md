# Hello OPTEE OS!

## How To Make OPTEE QEMU Build:
### QEMU ARM V7 (no BL31)
https://www.op-tee.org/docs/qemu/  
Ubuntu 18.04

$ sudo apt-get install android-tools-adb android-tools-fastboot autoconf 
	automake bc bison build-essential cscope curl device-tree-compiler flex 
	ftp-upload gdisk iasl libattr1-dev libc6:i386 libcap-dev libfdt-dev 
	libftdi-dev libglib2.0-dev libhidapi-dev libncurses5-dev 
	libpixman-1-dev libssl-dev libstdc++6:i386 libtool libz1:i386 make 
	mtools netcat python-crypto python-serial python-wand unzip uuid-dev 
	xdg-utils xterm xz-utils zlib1g-dev
  
$ mkdir optee-qemu && cd optee-qemu  
$ repo init -u https://github.com/OP-TEE/manifest.git -m default.xml -b master  
$ repo sync  
$ cd build  
$ make toolchains -j3  
$ make all run  
$ make -f qemu.mk run-only  
(qemu) c

### QEMU ARM V8

#### ubuntu 18
 install https://gitlab.freedesktop.org/slirp/libslirp
 1. download release 4.2.0
 2. meson build
 3. sudo ninja -C build install

$ sudo apt install python3-pyelftools python3-pip build-essential python3-dev libssl-dev
$ pip3 install pycryptodomex  

$ repo init -u https://github.com/OP-TEE/manifest.git -m qemu_v8.xml -b master  
$ repo sync  
$ cd build  
$ make toolchains -j3  
$ make all run  
$ make -f qemu_v8.mk run-only  
(qemu) c

### Build ATF.
``` $ make arm-tf DEBUG=1 ```

### Build Optee OS
``` $ make optee-os ```

### Build Linux Kernel
``` 
    $ make linux-clean 
    $ make linux 
```

### Build CA
    cd ca folder.
``` make  CROSS_COMPILE=arm-linux-gnueabi- PLATFORM=vexpress-qemu_armv8a  TEEC_EXPORT=/home/zjchen/code/qemu/optee_client/out/export/usr  --no-builtin-variables ```

### Build TA
    cd ta folder  
``` make  CROSS_COMPILE=arm-linux-gnueabi- PLATFORM=vexpress-qemu_armv8a TA_DEV_KIT_DIR=/home/zjchen/code/qemu/optee_os/out/arm/export-ta_arm32 ```

### Log level control
   ```/mk/config.mk```
