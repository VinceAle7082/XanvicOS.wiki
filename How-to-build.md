# How to build XanvicOS
<hr>
If you want to try XanvicOS you need to:<br>
* clone the XanvicOS repo
`git clone --branch stable https://github.com/VinceAle7082/XanvicOS.git`<br>
* compile it<br>
`make` <br>
Now all the files compliled are in the build/ directory, including the floppy image (main_floppy.img).<br>
* Install dependencies: openwatcom, mtools, dosfstools and qemu.<br>
* Now run <br>
'qemu-system-x86_64 -fda build/main_floppy.img' <br>
(This command may change on your distro or architecture) <br>