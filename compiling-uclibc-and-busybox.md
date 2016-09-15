It turned out that the compiler I used to compile the kernel produced strange internal errors when trying to compile uClibc. So I needed to build the latest gcc as well.

I've tried to include all necessary files, apart from
binutils-2.27.tar.bz2
gcc-6.2.0.tar.bz2
which need to be downloaded separately, into [build-binutils-gcc-uClibc-busybox.tar.bz2](/uploads/a6d6e55d9e60fcb6dee52df9a47f9157/build-binutils-gcc-uClibc-busybox.tar.bz2) ... the (untested) script to build binutils, gcc, uClibc and busybox is named build-binutils-gcc-uClibc-busybox.sh. The script is just a note for myself on which steps I performed to build everything, so don't rely on it. Busybox would not compile without the patch included in the tarball. The .config files for busybox and uClibc are included as well.