### 1. Setup toolchain
* https://github.com/leesy24/dialog-1.3-20190211/wiki/Setup-toolchain-for-OpenWrt-chaos-calmer-15.05.1-x86-64

### 2. Build
```
$ export PATH=/opt/toolchain-x86_64_gcc-4.8-linaro_uClibc-0.9.33.2/bin/:$PATH

$ ./autogen.sh

$ ./configure --host=x86_64-openwrt-linux

$ make

$ x86_64-openwrt-linux-strip src/fping
```