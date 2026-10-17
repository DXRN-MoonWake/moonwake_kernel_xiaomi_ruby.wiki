BACKUP YOUR boot.img BEFORE FOLLOW THE GUIDE!!!! I'MMA BLAME YOU IF YOU DON'T!!!!

Steps to flash MoonWake kernel by patching your own boot image on hyperos (Using Orange Fox):

**Warning!**
**You must only flash the kernel after the device setup is complete.**
**If you flash it before setup, you will not be able to continue the initial configuration**

1. [Download HyperMoon to your phone](https://github.com/DXRN-MoonWake/hypermoon_kernel_xiaomi_ruby/releases/latest)
2. [Download OrangeFox](https://github.com/mino-ali/OrangeFox_device_xiaomi_ruby/releases/latest)
3. Reboot to fastboot `adb reboot fastboot`
4. Flash OrangeFox `fastboot flash boot boot.img` (Replace boot.img with where your OrangeFox recovery is located on the computer. For example, `C:\Users\Name\Downloads\boot.img`)
5. Reboot to recovery
6. Go to menu
7. Click flash current OrangeFox
8. Swipe to confirm
9. Reboot to recovery again
10. Go to menu
11. Click ADB & Sideload
12. Flash MoonWake, `adb sideload moonwake.zip` (Replace moonwake.zip with where your MoonWake kernel is located on the computer. For example, `C:\Users\Name\Downloads\moonwake.zip`)
13. After its complete reboot to system
14. Enjoy!