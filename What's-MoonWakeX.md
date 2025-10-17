So... `MoonWakeX` is a exclusive version for `ruby` (not `rubypro` or rubyplus) global device. This version bring back all patches that not compatible with `MIUI/HyperOS` and some features if `IN` and `CN` variant doesn't support it

# So what's the features here?

Well currently, `MoonWakeX` will include these features:
- Updated clang to new version
- Added back `lz4kd` compression
- Updated `lz4` compression to `1.10.0`
- Much more experimental or exclusive update

# Okay sounds cool, what about the warning?
- You have to know how to flash the build
- Your device doesn't use `ln8000` charge driver
- Your device is running AOSP Custom ROM (Mod or Stock AOSP, Port ROM will cause bootloop)
- It will always include `sukisu` since I'm using it

# Oh I see soo how can I check if my device using ln8000 charge driver
1. Download [Device Info HW app](https://play.google.com/store/apps/details?id=ru.andr7e.deviceinfohw)
2. Open the app
3. In `general`, scroll down to see `Charger` section
4. If it says `sc8551_charger` (can be 2 of them) then you're gtg. But if you see `ln8000_charger`, sorry, your device does not compatible with `MoonWakeX`

# Okay cool now I see my device supported, where I can find the build
MoonWakeX will only release in <https://t.me/deepinrain> channel, it will have #MoonWakeX or #MoonWake_With_Extended (only of that's the experimental build). The naming scheme is `MoonWakeX-experimental-xiaomi-ruby-DATE-GIT_RUN_NUMBER` or `MoonWakeX-xiaomi-ruby-DATE-GIT_RUN_NUMBER`