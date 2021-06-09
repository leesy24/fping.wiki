### 1. Setup toolchain
* https://github.com/leesy24/dialog-1.3-20190211/wiki/Setup-toolchain-for-OpenWrt-chaos-calmer-15.05.1-x86-generic

### 2. Build
```
$ export PATH=/opt/toolchain-i386_i486_gcc-4.8-linaro_uClibc-0.9.33.2/bin/:$PATH

$ ./autogen.sh

$ ./configure --host=i486-openwrt-linux

$ make

$ i486-openwrt-linux-strip src/fping
```