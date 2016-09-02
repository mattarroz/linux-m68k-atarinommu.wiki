Compiling uclibc:

1. Download https://www.uclibc.org/downloads/uClibc-0.9.33.2.tar.bz2
2. make allnoconfig
3. Make sure you installed the kernel headers using "make headers_install ARCH=m68k INSTALL_HDR_PATH=/path"; then "make menuconfig" and set kernel header and cross-compiler path (to be downloaded at https://www.kernel.org/pub/tools/crosstool/). I added an additional CFLAG '-m68000'; don't know if this is really necessary.
4. run "make"

Compiling busybox: