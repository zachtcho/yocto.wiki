Welcome to the yocto wiki!

2021/01/13
Install Ubuntu 18.043

https://docs.yoctoproject.org/brief-yoctoprojectqs/index.html#yocto-project-quick-build

Compatible Linux Distribution
Build Host Packages
git clone poky
5 hr to build

unqemu qemux86-64
runqemu - ERROR - Failed to run qemu: X Error:  BadValue
https://stackoverflow.com/questions/63787986/how-to-prevent-yocto-project-badvalue-error
https://stackoverflow.com/questions/56237078/yocto-failed-to-run-qemu-could-not-initialize-sdlx11-not-available


unqemu qemux86-64 nographic

Install vnc server: sudo gsettings set org.gnome.Vino require-encryption false


