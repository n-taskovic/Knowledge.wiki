### Connecting to win2016.example.org via (xFree)RDP

``` bash
xfreerdp /v:win2016.example.org /w:1440 /h:900 /bpp:24 \
	/u:someuser /p:password

xfreerdp /v:win2016.example.org /w:1600 /h:950 /bpp:24 \
	/u:someuser /p:password

xfreerdp /v:win2016.example.org /f /bpp:24 /u:someuser /p:password

xfreerdp /v:win2016.example.org /f /bpp:24 \
	+fonts +home-drive +clipboard +window-drag -wallpaper \
	/gdi:hw /u:someuser /p:password /t:someuser@Win2016
```
