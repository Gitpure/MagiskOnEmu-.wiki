Welcome to the MagiskOnEmu- wiki!
Welcome to MagiskOnNox Wiki.
## Introduction
Magisk doesn't official support installing on Android on PC becuase Android on PC usually doesn't have "boot image", but you may have not known that you could install Magisk on Android on PC even you can install it into "/system". Actualy you don't even need boot image to be able to install Magisk. Almost Emulator (Android 9 and lower) have shipped with ramdisk. We can also patch ramdisk instead to Magisk become more hidden
### Things Magisk can do but other root method can't:
- **Magic Mount (modules)**: Replace/Add system files without actually modify system partition, so easy to revert changes
- ~~**MagiskHide**: Hide Magisk from almost detection~~ For hiding, it is recommended to use Shamiko (zygisk module)
- **resetprop**: Replace any properties include read-only system properties (start with "ro.")
- **Boot script**: 
  - Post-fs-data: run before zygote start and after data has been decryptd and mounted.
  - late_start service: After post-fs-data jobs are completed, zygote has started from here
- **Custom Sepolicy**: inject custom sepolicy patches
- **Zygisk**: inject codes into every app process
- **DenyList**: revert Magisk changes, unload Zygisk and opt-out app from Magisk (this should not be called hiding!)
### Why I write this Magisk on emulator script?
- Original Magisk installation only support patch boot image
- Magisk doesn't official support emulator
- Benefits of Magisk above
## Screenshot
<p><h3>Magisk on NoxPlayer Android 9 emulator</h3>
<img src="https://i.imgur.com/dkuKfDt.png" />
</p>
<p>
<h3>Magisk on BlissOS 11 - Android 9</h3>
<img src="https://i.imgur.com/udNrMx2.jpg"/>
</p>
<p><h3>Magisk on PrimeOS Beta - Android 11</h3>
<img src="https://i.imgur.com/4NKieaC.png"/>
</p>


## Magisk build link
> Magisk Alpha is not recommended to use due to a "only chinese" drama. I recommended to use TheHitMan7 fork if you want MagiskHide

1. [Magisk Canary](https://github.com/topjohnwu/magisk-files/blob/canary/app-debug.apk?raw=true) - official by topjohnwu
2. [Magisk Canary](https://github.com/TheHitMan7/Magisk-Files)  by TheHitMan7
- including **MagiskHide**, **Hide the Magisk app**, **Magisk-Module-Repository** features
- Restore **MagiskHide**, it will spoof/alter/manipulate non-Magisk related signals or traces to circumvent device state detection
- Include new features: **Zygisk**
3. [Magisk Stable](https://github.com/topjohnwu/Magisk/releases) - official by topjohnwu