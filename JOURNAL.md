---
title: "Macropad"
github: "https://github.com/janiboss/MCPAD"
description: "Personal Macropad for my PC with 10 buttons.\n"
created_at: "2026-12-06"
total_time: "5h 12m"
---

# December 6, 2026: Planned, Made the Schematic and routed the PCB

This was a fairly easy but necessary project. I need a Macropad for my PC to controll various thing with the push of a button. I quickly made everything in less than 3 hours and were ready to buy.

First I looked at the requirements and what i could do. I have a 3d Printer so the shell wont be a problem. I decided to use Keyboard Switches for the buttons and a ESP32-S2 Mini for the Brain. It will be connected via USB-Cable

![](https://fabricate.hackclub-assets.com/bef53b22648279f923e1d037e51e043da6bf92ca617b3f78ab8b1f2427ea70f3/image-png/imagepcb.png)
![](https://fabricate.hackclub-assets.com/ebd6a90991b20a1050b4cdea5e35d41fc00d3f1ef4c22a26e610538cd171fe43/image-png/shematicimage.png)

**Total time spent: 3h**

# December 6, 2026: Writing the code and making the BOM and Shell

I imported the PCB in OnShape and designed from that an outer shell to print with my 3d Printer, so it will look good and professional. Besides that I gathered all Information from Google and searched the needed parts on Amazon to make the BOM

![](https://fabricate.hackclub-assets.com/7507273f597aa5e2fbff542b7265af2f179ee59111fbc094d96464daa38c9f8a/image-webp/shell.png)

**Total time spent: 2h**

# December 10, 2026: Answer for Reviewer

I rewrote the README, that was my fault.
The PCB has no flaws. It doenst need a extern power input, because everythin becomes power over the ESP, which is connected per USB-Cable with my computer and gets power over it. Everythin is connected to GND, because I designed a copper pour on both sides of the PCB, so there is no need for extra GND traces, as the whole PCB acts as GND. The same with the switches. The PCB doesnt need extra mountin holes, because in my printed shell, the switches get clicked in and hold the pcb in place. 
I'm sorry for the misunaderstanding, should have made my decisions clearer :)
![](https://fabricate.hackclub-assets.com/974fbc10a8953ae7346281ae4cd67c608fd00d4433776d6e16d55e84ef2e036f/image-png/image.png)
The red in picture is the copper GND pour.

**Total time spent: 6m**

# December 13, 2026: Press fitted switches 

The PCB is going to hold in the enclosure by fit pressing the switches in place, like in the picture: The holes for the switches are exactly 14x 14mm wide so that they hold them tightly 

![](https://fabricate.hackclub-assets.com/78bb0159398e8321df8af5aae22863da2b09a997c7ffcc1bea46980b2bc1afd6/image-jpeg/image.jpg)
![](https://fabricate.hackclub-assets.com/8b2e7e16251910dce8a48c10f6a7b8c59fb420d99e25a6a797f67eae793ce039/image-jpeg/image.jpg)

**Total time spent: 6m**
