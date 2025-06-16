##  1. install
* [g chrome](https://www.google.com/chrome/what-you-make-of-it/) 
* [blender 4.1](https://download.blender.org/release/Blender4.1/)
* [renderdoc 1.20 x64 portable](https://renderdoc.org/stable/1.20/RenderDoc_1.20_64.zip)

## 2. make gchrome shortcut to desktop 
* open properties of shortcut and change target to 
<br>`C:\Windows\System32\cmd.exe /c "SET RENDERDOC_HOOK_EGL=0 && START "" ^"C:\Program Files\Google\Chrome\Application\chrome.exe^" --disable-gpu-sandbox --gpu-startup-dialog --disable_direct_composition=1"`
* make sure path points to gchrome

## 3. use renderdoc to capture gmaps
* open renderdoc > ignore update popup > File > inject Into Process
* open Gchrome shortcut > DO NOT click ok > remember PID > goto renderdoc > refresh and find PID > Inject
* back to Gchrome > now click ok > Gmaps and find POI > layers > more > check Wereldbolweergave

[mesh cleanup script](https://gitlab.com/VupliDerts/maps-3d-mesh-cleanup/-/blob/master/mesh_cleanup.py?ref_type=heads)