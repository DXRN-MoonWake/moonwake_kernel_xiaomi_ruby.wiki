**BACKUP YOUR boot.img BEFORE FOLLOW THE GUIDE!!!! I'MMA BLAME YOU IF YOU DON'T!!!!**

This guide with teach you how to patch your stock boot.img with MoonWake kernel (ruby only) using magiskboot

## Prepares
- Your stock `boot.img`
- [MoonWake build](https://github.com/RainyXeon/moonwake_kernel_xiaomi_ruby/releases/latest)
- magiskboot <https://github.com/svoboda18/magiskboot/releases/tag/1.0-3>

## Steps
- Open terminal where `magiskboot.exe` stored (you can open by hold `shift + right` click to open `powershell` in that dir, extract the zip if needed)
- Extract MoonWake build and copy & paste `Image.gz-dtb` to that magiskboot dir
- copy & paste your `boot.img` to that magiskboot dir
- In powershell, type `./magiskboot unpack boot.img`
- Go back to that magiskboot dir, delete `kernel` file
- Extract `Image.gz-dtb` file to get `Image` file (if `7zip` said anything, ignore it)
- Rename `Image` to `kernel`
- In powershell, type `./magiskboot repack boot.img`
- The output file is `new-boot.img`
- After that, you can reboot your device to fastboot and use `fastboot flash boot new-boot.img`

## Video
<https://www.youtube.com/watch?v=PqicUUlMfek>