Since a few years, Linux supports MMU-less architectures. However, the kernel could still not be run on MMU-less computers like the original Atari ST, Amiga 500 or Apple Macintosh, because the nommu code is not yet integrated with the classic M680x0 architectures.

My project is to integrate the nommu and classic m68k code, in order to run Linux on the original Atari ST.

The current status of the project is that the kernel boots without any errors:
![grab0001](https://raw.githubusercontent.com/wiki/mattarroz/linux-m68k-atarinommu/grab0001.png)

See also the <a href=https://youtu.be/H0SJbXSJP8k>screengrab video</a>.

There is no init system yet, I plan to use busybox or toybox as an integrated Unix environment. My first attempts to do this are documented <a href=https://github.com/mattarroz/linux-m68k-atarinommu/wiki/compiling-uclibc-and-busybox>here</a>

A major part of the work consisted in adapting the m68k-classic interrupt handling routines (arch/m68k/kernel/ints.c, etc.) to the first generation of the m68k series. The original 68000 CPU found in the Atari ST differs from the models later in the family, because it has no vector base register and does not store the vector numbers on the exception stack. Therefore new routines in arch/m68k/kernel/entry.S were necessary; some lines were copied from the nommu part under arch/m68k/68000/entry.S as indicated. Other than that, the hwreg_present assembler routines (arch/m68k/mm/hwtest.c) were adapted, used to check for the presence of hardware.

Furthermore, the code to enable the MMU in arch/m68k/kernel/head.S was removed for obvious reasons, and arch/m68k/kernel/setup_mm.c was adapted to handle MMU-less CPUs. It should now be easy to port Linux to the Amiga 500 or the original Apple Macintosh as well, since they are using the same setup_arch() function and are 68000-based.

I am going to restructure the commits soon according to the standards published under https://kernelnewbies.org/UpstreamMerge/SubmittingPatches. For sure, the code could look nicer as well.

Here is the modified bootloader, including the kernel image that was used to produce the screenshot:
[ataboot-3.3-nommu.tar.gz](https://github.com/mattarroz/linux-m68k-atarinommu/wiki//ataboot-3.3-nommu.tar.gz)
The main modification was the removal of some 68020 code that does not work on Atari ST.

For some reason, the bootloader complains about "missing cookiejars" when using TOS versions other than 2.06.

The Atari emulator hatari (https://hatari.tuxfamily.org/) turned out to be a great debugging tool.

The m68k cross-compiler can be downloaded under:
https://www.kernel.org/pub/tools/crosstool/