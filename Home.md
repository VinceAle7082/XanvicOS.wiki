**# Welcome to the XanvicOS wiki!**
<hr>

**Status of XanvicOS:** it boots the stage 1 of the bootloader, searches KERNEL.BIN in the floppy disk, if found loads it in the memory and jumps to it, the kernel displays a hello world message.

**How to build:** clone the repo, change directory to the repo, run 'make'. Now all the files compliled are in the build/ directory, including the floppy image (main_floppy.img). (You need QEMU to this step) Now run 'qemu-system-x86_64 -fda build/main_floppy.img' ('qemu-system-x86_64' may change in your distro) 