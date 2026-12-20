# GreysESOReshadePreset (Fork — ReShade 6.x Ready)
Fork of [IamGreyWolf/GreysESOReshadePreset](https://github.com/IamGreyWolf/GreysESOReshadePreset) maintained for **ReShade 6.x** compatibility (including Linux / Steam / Proton via [kawlyn/ESO-Linux-Graphics-Tweaks](https://github.com/kawlyn/ESO-Linux-Graphics-Tweaks)).

All original preset design and credit belong to **IamGreyWolf**.

## What Changed in This Fork
- Added `ReshadeVersion6.x/` (leaving `ReshadeVersion5.9.2/` and `ReshadeVersion4_OLD/` untouched).
- Updated `ReShade.fxh` and `ReShadeUI.fxh` from upstream `crosire/reshade-shaders` (`slim` branch).
- Updated `AmbientLight.fx` (`PS_AL_DetectLow`) to use `tex2Dlod` inside the loop after `discard` for strict ReShade 6.x / `d3dcompiler_47` compatibility.
- Added upstream `CAS.fx` (AMD Contrast Adaptive Sharpening, from `CeeJayDK/SweetFX`) and `qUINT_bloom.fx` (from `martymcmodding/qUINT`).
- Added **`kawlyn.ini`** as the default preset (`PresetPath=.\kawlyn.ini`) alongside the untouched **`Grey.ini`** — swaps `LumaSharpen.fx` → `CAS.fx` and `AmbientLight.fx` → `qUINT_bloom.fx` while keeping Grey's color grading (`PD80_02_Bonus_LUT_pack`, `MartysMods_LOCALLAPLACIAN`, `qUINT_lightroom`, `Vibrance`, `EyeAdaption`).
- Added **`kawlyn_lite.ini`** for handhelds / iGPUs (e.g., Legion Go Z1, Steam Deck) — keeps `PD80_02_Bonus_LUT_pack`, `CAS`, `Vibrance`, and `qUINT_lightroom` while dropping `qUINT_bloom`, `LocalLaplacian`, and `EyeAdaption` for minimal GPU overhead.
- Enabled `PerformanceMode=1` and bound the overlay hotkey to **`F10`** (`KeyOverlay=121,0,0,0` — avoids clashing with ESO's `Home` key) in `ReshadeVersion6.x/ReShade.ini`.
- Omitted bundled `dxgi.dll` from `ReshadeVersion6.x/` (install the latest official ReShade DLL from [reshade.me](https://reshade.me) or via `setup_eso_reshade.fish`).

---

# Original README
I worked on a light-weight, high performant yet beautiful ESO reshade preset.

## How to install (if you don't have Reshade)
0. Top-right click on the Code button - then Download ZIP
1. Extract and choose the desired folder (I suggest use the current Reshade version 5.9.2)
2. Go to your ESO installation folder. (Usually something like C:\Program Files (x86)\Steam\steamapps\common\Zenimax Online\The Elder Scrolls Online\game\client)
3. Make sure to remove any remnants of existing reshade installation (Make a backup). If you are not sure which files are relevant, check this link: https://reshade.me/forum/general-discussion/4398-howto-uninstall-reshade
4. Copy the following files and folders to your games client folder:  
   - [reshade-shaders]  
   - dxgi.dll  
   - ReShade.ini  
   - Grey.ini  
6. Start the game
7. Open reshade by pressing POS1 / F2
8. Check if all effects have been loaded correctly and have a checkmark
9. Set Performance mode in the bottom right
10. Close menu and enjoy

*Note: * To open the reshade menu, press pos1

## How to use (if you already have ReShade 5.9.2)
1. Load the Grey.ini into your games client folder
2. Start the game
3. open ReShade window and select Grey.ini preset
4. enjoy

## Effects in use
1. PD80LUT - using a color table I changed the colors of the game to change the overall very purple-ish shadow tint and make the colors pop more and more natural
2. AmbientLight- Adds a soft glow to certain illuminated areas without interfering with your map or other UI views.
3. LocalLaplacian - Gives clarity and contrast
4. LumaSharpen - Gives the image and textures way more clarity and sharpness
5. Lightroom - change color and exposure
6. EyeAdaption - Makes sure highlights and shadows never get too strong
