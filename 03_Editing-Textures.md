The goal with textures is to upscale them while maintaining the original style. We are currently able to modify textures and load them into the game 

__Limitations/requirements__
* 3dfx version seems to be stuck at 256 x 256 px, but tweaking interp.zbd,  ~1024 x 1024 px~ 2048 x 2048 textures using the DirectX version 
* if the new textures have a different aspect ratio than they originally had, the game doesn't care as long as you specify the resolution correctly in the `manifest.json` of the `*texture*.zbd`'s.
* experiment, to see which `*texture*.zbd` the game uses. 
Results: No matter the settings, only `rtexture4.zbd` is used. `(tested by maki)`
```
modified the cemwall5.png in all 6 texture files. 
I made sure to use colours from the already existing colour palette for T2 - T6, 
and then used rezbd.exe to repack them all. 
After that, I started up the game both in 3DFX and DirectX mode
and tested the first level with varying graphic settings to see which files were used.
```


AI upscaling approaches are being experimented with to ease the processing of these textures where practical. Some tools in use include:
* ESRGAN (+ its various models)
* Waifu2x
* GameWorks: Materials & Textures Nvidia [Nvidia NGX] (Seems to only work on `RTX 20XX Graphics Card`)
* A.I. Gigapixel

Training our own model specifically for recoil textures is also an option.
__Standardise approach? Other tools used?__

In recoil, texture repeats are found across all levels. Given that manual touchups will be required even with AI processed textures, to minimise the amount of redundant work required the unique textures have been catalogued here [Texture Catalogue](https://github.com/Recoil1999/RecoilDev/wiki/Texture-Catalogue)