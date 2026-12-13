I have built a 1ß-key macropad for my PC, built around an ESP-S2 Mini and is connected per USB, which also acts as the power source.
I built it, because i dont like keyboard shortcuts. I just want to press one button and everything works, like it should

The macropad has 10 switches in two rows of five. Each switch connects one GPIO pin of the ESP32-S2 Mini to GND. The module is powered by, and connected to, the PC through its own USB-C port. The firmware uses the internal pull-up resistors (`INPUT_PULLUP`), so pressing a key pulls its pin low. It debounces the key and sends a command over USB serial. Some keys also have a long-press action, and the volume keys auto-repeat while held. Python scripts in `Code/Python` receive these commands on the PC and run the actions, such as muting the mic, switching the audio output, controlling Spotify, media keys, taking a screenshot and locking the PC. The case is a 3D-printed shell that I designed in Onshape around the PCB.

<img width="851" height="910" alt="image" src="https://github.com/user-attachments/assets/3fe8546f-a0c8-4e18-9a57-e8b0c66e3262" />
<img width="1234" height="678" alt="shell" src="https://github.com/user-attachments/assets/233fa157-ace8-4768-ab4d-4e1e2be0d77c" />
<img width="408" height="442" alt="shematicimage" src="https://github.com/user-attachments/assets/7c7c322d-08fb-4caf-ab21-81f450885837" />
<img width="1057" height="414" alt="imagepcb" src="https://github.com/user-attachments/assets/22950893-4d45-456d-8718-67a5bf240c4e" />
https://cad.onshape.com/documents/ca5325248b277af140cd9aee/w/7733effaf6bab2d530ac81e3/e/d195dfe0302f5d782b994f95?renderMode=0&uiState=6b15e8b2ff46a58021996992

The PCB is going to hold in the enclosure by fit pressing the switches in place, like in the picture: The holes for the switches are exactly 14x 14mm wide so that they hold them tightly 

![](https://fabricate.hackclub-assets.com/78bb0159398e8321df8af5aae22863da2b09a997c7ffcc1bea46980b2bc1afd6/image-jpeg/image.jpg)
![](https://fabricate.hackclub-assets.com/8b2e7e16251910dce8a48c10f6a7b8c59fb420d99e25a6a797f67eae793ce039/image-jpeg/image.jpg)
