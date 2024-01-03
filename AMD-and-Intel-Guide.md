**Use DivaGL, works on all platforms, Intel, AMD, Mesa Zink.**
[Grab it here](https://github.com/korenkonder/DivaGL/releases)





**AMD has 3D now. for AMD users DO NOT FOLLOW THIS GUIDE.**

[FOR AMD USERS FOLLOW THIS GUIDE INSTEAD](https://notabug.org/PDModdingCommunity/PD-Loader/wiki/AMD+Compatibility+Pack)

If you have AMD and have issues with latest PD Loader, AMD Tools and DivaImGui. set `disableGpuDetect = 1`, `amd = 0` and `intel = 0` in graphics.ini.

Keep in mind that you are no longer required to use DivaImGui with latest PD Loader for AMD.

**This guide is only for 7.10 and may not work on an older version of the game. If you are using an older version then you are _on your own_ since the required sprite patches are only tested on 7.10**

**If you are using improper installation such as skinny repack, having no mdata or mdatas that is outside of M000-M999 range, It currently does not work at the moment.**

**Only tested on Intel HD 4600 and Radeon RX Vega. Older gpu may or may not work.**

**3D does not work. If that is not acceptable for you, you can stop following this guide and find other alternatives.**

If you are using **Intel HD Graphics**, have `intel = 1` or `disableSprShaders = 1` set, or using Mesa on Linux, **or if you are having a missing/yellow/green-ish sprite issue** then you must follow the **BC5Begone** process to have correct sprite rendering.

DivaImGui should detect your GPU and apply the patches if needed, **this feature is currently only available on the latest dev build** which you can download here https://ci.appveyor.com/project/lybxlpsv/divaimgui/build/artifacts

If it still doesn't work then there are couple of things you can try on `graphics.ini`.

**Troubleshooting :**

1. If you are on AMD and sprites still doesn't work, try setting `disableGpuDetect = 1` and `intel = 1`. You can create a new line below disableGpuDetect.

2. If nothing is still rendering then you can try setting `disableSprShaders = 1`, do reset your `graphics.ini` to default state first.

3. If nothing is still rendering with `disableSprShaders = 1` then there's nothing we can do about it.

**Do keep in mind that disableSprShaders is the last resort since it disable all sprite shaders.**

Keep in mind that you might need to wait the init process until you have something shown on the screen.

**How to do the 'BC5Begone' Process :**

Download bc5begone here : https://www.dropbox.com/s/1tsyx5osn4kp6c1/bc5begone.exe?dl=0

To use bc5begone, copy the bc5begone.exe into the game base folder and run it, it will create mdata\m999 mdata

If you are on older PDA version or having issues with mdata, copy the `mdata\m999\rom\2d` farc to `rom\2d`

**Misc faq :**


If you are using experiencing fps drops, disable dof on graphics.ini.

If you don't want to use ImGui, you can disable it in graphics.ini by setting `disableGui = 1`.