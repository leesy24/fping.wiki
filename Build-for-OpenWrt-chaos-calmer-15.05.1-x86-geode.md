### 1. Setup toolchain
* https://github.com/leesy24/dialog-1.3-20190211/wiki/Setup-OpenWrt-toolchain

### 2. Build
```
$ export PATH=/opt/toolchain-i386_geode_gcc-4.8-linaro_uClibc-0.9.33.2/bin/:$PATH

$ ./autogen.sh

$ ./configure --host=i486-openwrt-linux

$ make

$ i486-openwrt-linux-strip fping
```