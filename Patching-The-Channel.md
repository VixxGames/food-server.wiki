In order to redirect the channel from Nintendo's dead server, we need to decrypt the file and open it in a hex editor and change the address to localhost or the base domain.

***
## Prequisites 
* lzx from [Nintendo DS/GBA Compressors](https://gbatemp.net/threads/nintendo-ds-gba-compressors.313278/).
* A SD Card (If your on A Wii Or vWii)
* A Hex Editor Installed
* Windows PC
* [HXD/Hex Editor](https://mh-nexus.de/en/hxd/)

***


# Locating And Decrypting The .app
You Will need lzx from [Nintendo DS/GBA Compressors](https://gbatemp.net/threads/nintendo-ds-gba-compressors.313278/). Download The Compressors and extract them to a location of your choosing. Note where the lzx.exe file is located. 



## Locating The App File


### Dolphin
Locate Your dolphin emulator folder(Usually it is in your documents folder). Once in the "Dolphin Emulator" Folder Navigate to | Wii --> Title --> 00010001 --> 4843484a --> content --> 00000001.app | Once You Locate 00000001.app copy the file path and paste it in a location for later use.

### vWii/Wii

Download [WiiXplorer](https://oscwii.org/library/app/wiixplorer) then install it, then run it in the HBC. Once In WiiXplorer click on the SD logo in the top right and select nand with the A button. Then navigate to | Title --> 00010001 --> 4843484a --> content | Once in the content folder, hit the plus button on the Wii mote while hovering over 00000001.app. Then select copy and click yes. After 00000001.app Is copied go back to the SD Card browser and hit the plus button while hovering over the root or what directory you want your app file to be in. Then select paste, then click yes. Insert your SD card back in your windows PC then copy the file path where your 00000001.app file is located.


***
### Decrypting 00000001.app

Open Windows Command Prompt And drag/paste lzx's file location. Then space, and then type -d to specify that we want to decrypt the file. After that press the space bar key, then paste your 00000001.app location either with Ctrl + V Or a Right Mouse Click. After that press enter and your .app is Now Decrypted!

Example Command:
```lzx -d "C:\Users\User\Desktop\Demae Channel (Japan) (v512) (Channel)\00000001.app"```

***

# Patching

Open HxD Or A hex editor of your choice. For Ease of use purposes we recommend using HxD. In HxD press Ctrl + O and find your 00000001.app, then open. 


### Locating Url's
To locate URLs hold down Ctrl + F and search "nwapi.demae-can.com" then press ok.

## Null Data
Nintendo has developed a security system to defend us from changing things in the hex editor. On bootup a channel checks that all of the channels files are the right size if not the channel will not boot. To Work around this we need to add a series of zeros that tricks the channel into booting. 

If you are using dolphin you can use dev.wiilink24.com which resolves to localhost. You dont need to calculate if using dev.wiilink24.com. We already calculated dev.wiilink24.com, It has 2 less bytes from the demae-can URL.

To do this open a notepad and paste the demae-can url and your server URL on a separate line. add zeros until both are URLs are the same length.

Example:
```
nwapi.demae-can.com
dev.wiilink24.com00
```

Take Note of how many zeros there are.

Back in the hex editor highlight one of the demae-can URLs and paste in your server URL, this will overwrite the existing URL. Now go to the end of the URL. And press zero once in the hex and then after you press it once you need to press it twice per zero. Keep adding Null Data Until The old URL and new URL are equal. Keep repeating this process until you patch all 4 URLs. If the old and the new URLs are equal just replace the URLs, no need to add any null data to the hex.

End Of URL:

```
nwapi.demae-can.com/nwapi.php?action= &platform=wii <-- The I Is the end
nwpic.demae-can.com/itemimg/� <-- Is the end
nwpic.demae-can.com/logoimg2/ <-- Slash Is the end
nwapi.demae-can.com/nwapi.php <-- "P" Is the end
``` 


