## Known Working
* **SKSE64** - With custom Proton version included with this guide.
* **SSEEdit** - Sometimes the 'I Know What I'm Doing' pop up doesn't count down. To avoid this, run the program with `-IKnowWhatImDoing` argument. 
* **Wyre Bash** - Manually dragging to sort mods crashes the program. You can use `ctrl `+ `up`or `down`arrows instead.
* **Nifskope**
* **SSELODGen**

## Not Working or Broken
* **Mod Organizer 2** - is broken under Wine currently. See [details](https://github.com/ModOrganizer2/modorganizer/issues/372) here. Workaround [here](https://appdb.winehq.org/objectManager.php?sClass=version&iId=36189) under 'How to / Notes'
* **DynDOLOD** works and loads as it should, however texconv.exe failes to convert the textures during processing. Sheson is aware of this problem and It can be fixed in a future version. 
* **Vortex** - Since .Net 4.0 and higher is broken in Wine 64 bit Vortex will not run nicely. I have not looked at workarounds
* **LOOT** - Installs but doesn't launch. Will look at workarounds.

## Untested
* **Nexus Mod Manager**
* **SkyProc Patcher**
* **FNIS**
* **Creation Kit**
* **Bodyslide**