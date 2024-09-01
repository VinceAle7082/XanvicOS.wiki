# How to build XanvicOS
<hr>
If you want to try XanvicOS you need to:
* clone the XanvicOS repo
`git clone https://github.com/VinceAle7082/XanvicOS.git`
* compile it
`make` 
Now all the files compliled are in the build/ directory, including the floppy image (main_floppy.img).
* Install dependencies: openwatcom, mtools, dosfstools and qemu.
* Now run 
'qemu-system-x86_64 -fda build/main_floppy.img' 
(This command may change on your distro or architecture)