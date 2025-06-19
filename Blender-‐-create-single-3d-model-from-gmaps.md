##  1. install
* [Gchrome](https://www.google.com/chrome/what-you-make-of-it/) 
* [blender 4.1](https://download.blender.org/release/Blender4.1/)
* [maps model importer](https://github.com/eliemichel/MapsModelsImporter/releases/download/v0.7.0/MapsModelsImporter-v0.7.0.zip)
* [renderdoc 1.20 x64 portable](https://renderdoc.org/stable/1.20/RenderDoc_1.20_64.zip)

## 2. make Gchrome shortcut to desktop 
* open properties of shortcut and change target to <br>
`C:\Windows\System32\cmd.exe /c "SET RENDERDOC_HOOK_EGL=0 && START "" ^"C:\Program Files\Google\Chrome\Application\chrome.exe^" --disable-gpu-sandbox --gpu-startup-dialog --disable_direct_composition=1"`
* make sure path points to Gchrome

## 3. use renderdoc to capture gmaps
* open renderdoc > ignore update popup > File > inject Into Process
* open Gchrome shortcut > DO NOT click ok > remember PID > goto renderdoc > refresh and find PID > Inject
* back to Gchrome > now click ok > Gmaps and find POI > layers > more > check Wereldbolweergave

### checkpoint - you should now have;
* a chrome instance with Gmaps open, the window has opaque debug text rendered on top of browser content, at the top.
* a tab in renderdoc containing Status, Tools and Captures.

* set Capture After Delay Timer > start the timer > make sure you are moving the Gmaps window during the capture
* select and save the capture

## convert capture to model in blender

### setup blender
* open blender > Edit > preferences > Add-ons > Install > MapsModelImporter.zip (don't unzip) > Install Add-on > find MMI (Import-Export: Maps Models Importer) and enable plugin

## convert capture to model in blender
* open blender > file > import > Google Maps Capture (.rdc) > select capture from earlier > wait
* Hi welcome Back, my old friend, how have you been > press F3 > select france (we don't need france) > goto outliner > right click > DELETE HIERARCY 

## mesh cleanup
* goto [mesh cleanup script](https://gitlab.com/VupliDerts/maps-3d-mesh-cleanup/-/blob/master/mesh_cleanup.py?ref_type=heads) and copy text > goto blender > window > Toggle System Console > arrange window layout > Scripting > new > ctrl + v > read script and inspect settings > select collection in outliner > press play, go make coffee, pray to god and hope your system can handle this