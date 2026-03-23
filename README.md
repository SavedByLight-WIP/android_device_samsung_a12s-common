# android_device_samsung_a12s-common

## Clone a12s & universal3830-common trees
    git clone https://github.com/SavedByLight-WIP/android_device_samsung_a12s-common.git -b android-12.1 device/samsung/a12s; git clone https://github.com/SavedByLight-WIP/android_device_samsung_universal3830-common.git -b android-12.1 device/samsung/universal3830-common

## Build (twrp-12.1)
    . build/envsetup.sh; lunch twrp_a12s-eng; mka recoveryimage