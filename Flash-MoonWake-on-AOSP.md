BACKUP YOUR boot.img BEFORE FOLLOW THE GUIDE!!!! I'MMA BLAME YOU IF YOU DON'T!!!!

Step to flash MoonWake in aosp rom recovery

1. [Download MoonWake to your phone](https://github.com/RainyXeon/android_kernel_xiaomi_ruby/releases/latest)
2. Reboot to recovery (command on pc, make sure to plug the phone to pc: adb reboot recovery)
3. Click on Apply update
4. Click on Apply from ADB
5. Flash MoonWake adb sideload moonwake.zip (Replace moonwake.zip with where your moonwake kernel is located on the computer. For example, `C:\Users\Name\Downloads\anykernel-ksun-susfs-159-xiaomi-ruby-20250817-494.zip`)
6. If it shows signature failed, click yes to process
7. After its complete reboot