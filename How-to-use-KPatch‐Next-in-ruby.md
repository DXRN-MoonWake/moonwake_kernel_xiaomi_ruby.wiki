> [!CAUTION]
> ONLY FOLLOW THIS GUIDE IF YOU HAVE MOONWAKE 2.5.1+ (KSU VARIANT) OR HYPERMOON 1.0.2+ (KSU VARIANT).
> ANY VERSION BELOW THAT WON'T WORK AND CAUSE BOOTLOOP!!

## (IMPORTANT, DON'T SKIP) First, you need to backup your boot.img file
1. Open termux (make sure you add termux to su allowlist)
2. Use `su -c "dd if=/dev/block/by-name/boot_a of=/sdcard/boot_a.img" && su -c "dd if=/dev/block/by-name/boot_b of=/sdcard/boot_b.img"`
3. Copy `boot_a.img` and `boot_b.img` to your computer

## Now, you can follow this to patch your boot.img in order to work.
1. Download modified version of [kpatch-next here](https://github.com/DPR-MoonWake/KPatch-Next-Module/releases/latest).
2. Open your ksu root manager, flash that module and reboot.
3. Open kpatch webui in root manager, click on the not installed card.
4. Turn flash to device off
5. Embed your kpm (optional)
6. Click start to begin patching
7. Find the file in `Download` dir (Start with `kpatch_next_patched_`)
8. Copy to the computer
9. Reboot phone to fastboot (Hold power + vol down button to get into fastboot)
10. Flash that image file that you copied to the device using fastboot (Eg: `fastboot flash boot kpatch_next_patched.img`)
11. Reboot the device and enjoy!

## IF YOU HAVE BOOTLOOP, FOLLOW THIS GUIDE TO RECOVER (YOU HAVE TO DO THE BACKUP GUIDE ABOVE, I CAN'T HELP YOU IF YOU DON'T)
1. Reboot phone to fastboot (Hold power + vol down button to get into fastboot)
2. Flash the backed up boot_a.img file (`fastboot flash boot_a boot_a.img`)
3. Flash the backed up boot_b.img file (`fastboot flash boot_b boot_b.img`)
4. Reboot
