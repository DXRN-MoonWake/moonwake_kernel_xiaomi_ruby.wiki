BACKUP YOUR boot.img BEFORE FOLLOW THE GUIDE!!!! I'MMA BLAME YOU IF YOU DON'T!!!!

Steps to flash MoonWake kernel by patching your own boot image on hyperos (Using Orange Fox):

**Warning!**
**You must only flash the kernel after the device setup is complete.**
**If you flash it before setup, you will not be able to continue the initial configuration**
**ONLY USE HyperMoon KERNEL FOR MIUI/HyperOS**

1. [Download HyperMoon to your phone](https://github.com/DXRN-MoonWake/hypermoon_kernel_xiaomi_ruby/releases/latest)
2. Download OrangeFox
     - [Android 13 / 14](https://t.me/ruby_updates/316)
     - [Android 15](https://t.me/ruby_updates/317)
3. Reboot to fastboot adb reboot fastboot
4. Flash OrangeFox fastboot flash boot boot.img (Replace boot.img with where your OrangeFox recovery is located on the computer. For example, `C:\Users\Name\Downloads\boot.img`)
5. Reboot to recovery
6. Click on files section in the bottom
7. Find the MoonWake file in the directory or where you saved the file and click on that
8. Swipe to install
9. After its complete reboot