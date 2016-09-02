Compiling uclibc:

1. Download https://www.uclibc.org/downloads/uClibc-0.9.33.2.tar.bz2
2. make allnoconfig
3. Make sure you installed the kernel headers using "make headers_install ARCH=m68k INSTALL_HDR_PATH=/path"; then "make menuconfig" and set kernel header and cross-compiler path (to be downloaded <a href=https://www.kernel.org/pub/tools/crosstool/>here</a>). I added an additional CFLAG '-m68000'; don't know if this is really necessary. Furthermore, I got an <a href=>internal gcc error</a>. As a workaround I did the following:

In Rules.mak, search for "Os" and comment out the following lines:
> 
> # Use '-Os' optimization if available, else use -O2, allow Config to override
> #$(eval $(call check-gcc-var,-Os))
> #ifneq ($(CFLAG_-Os),)
> #OPTIMIZATION += $(CFLAG_-Os)
> #else
> #$(eval $(call check-gcc-var,-O2))
> #OPTIMIZATION += $(CFLAG_-O2)
> #endif

4. run "make"

Compiling busybox: