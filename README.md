## Summary  
This document is meant to serve as guidelines on building your own smartphone, not an exhaustive walkthrough. It also assumes familiarity with Raspberry Pi and linux, there is already lots of great guides that walk through many actions described here.  
Feel free to deviate from what is described below, I hope that this breakdown helps demystify what is necessary for a smartphone. Especially since the only physical skills needed are basic soldering and _maybe_ design if you want a fancy case.

# Guides  
[In the beginning...](#in-the-beginning)  
[GUI and touchscreen setup](#gui-and-touchscreen-setup)  
[Optional: log2ram](#optional-log2ram)  
[Speaker setup](#speaker-setup)  
[Microphone setup](#microphone-setup)  
[Camera setup](#camera-setup)  
[Cellular setup](#cellular-setup)  
[Power management](#power-management)  
[Recommended additional programs](#recommended-additional-programs)  
# Specs  
[Hardware used](#hardware-used)  

## In the beginning...
On the first day we set up the base system!  
- Load Raspbian Lite onto your SD card for the Pi. Using the "Lite" variant you won't have an unused desktop environment taking up space.  
- Join the CM4 and the Waveshare Nano Base Board, power it up.  
- Connect it to a display and a keyboard (unless you are going to initially connect via SSH).  
- Check and run any ```apt``` updates.
## GUI and touchscreen setup
Time to get the display and desktop environment running! I recommend using the KDE Plasma Mobile desktop environment. It comes with a very touch/gesture friendly interface.  
- Install Plasma Mobile with additional phone apps: ```sudo apt install plasma-mobile plasma-mobile-phone sddm lightdm```.  
- Run `sudo raspi-config` and set the system to boot into the GUI. I include ```lightdm``` in the command above because I found I could not successfully select the _GUI_ option without it.  
- Now we need to add a binary blob so the Nano Base Board can pass through the DSI connection to the RPi.  
- Download the blob directly with ```wget https://files.waveshare.com/upload/4/41/CM4_dt_blob.7z```. If that link is broken, I have also included it in the [Binaries](Binaries) folder.  
- Unzip it with ```7z x CM4_dt_blob.7z -O./CM4_dt_blob```.  
- Move the file ```dt-blob0.bin``` to the _boot_ directory: ```sudo cp dt-blob0.bin /boot```.  
- Update the _/boot/firmware/config.txt_ file by adding the following line in the _\[CM4\]_ section: ```dtoverlay=vc4-kms-dsi-waveshare-panel,6_25_inch```.

Adding the touchscreen:  
- Power off your RPi and disconnect any HDMI cables.  
- Connect your display via the DSI cable to the DSI port on the Nano Base Board and also connect the 5V and GND from the display to the RPi 5V and GND ports.  
- Power up your RPi. It should now boot up into a lovely GUI on your touchscreen! At this stage I like to mess with display settings to make it feel right (e.g. increasing the size of the top status bar).

If there are any blank screen issues, I recommend troubleshooting with the [Waveshare touchscreen](https://www.waveshare.com/wiki/6.25inch_DSI_LCD) wiki.

## Optional: log2ram
Your system is continuously writing new data to logfiles which can wear out SD cards quicker than you might expect. To help with this, I recommend installing ```log2ram```. You can do this using their instructions on the [Github page](https://github.com/azlux/log2ram).

## Speaker setup
Now to add a speaker and make some noise!  
- Wire up the speaker as described in the [Adafruit guide](https://learn.adafruit.com/adafruit-max98357-i2s-class-d-mono-amp/raspberry-pi-wiring).  
- Update the _/boot/firmware/config.txt_ file with the following:  
  - Adding ```dtoverlay=googlevoicehat-soundcard```.  
  - Remove/comment out ```dtparam=audio=on```.  
- Reboot the RPi.  
- Test connectivity with: ```aplay -l```.

If successful, you should see a device that references the amp chip _MAX98357A_. If this doesn't work, troubleshoot with the Adafruit guide above.  
Try it out with a music video or ```speaker-test -D pipewire -c1```.

## Microphone setup
Adding in a microphone so your RPi can hear you.  
- Wire up the microphone as described in the [Adafruit guide](https://learn.adafruit.com/adafruit-i2s-mems-microphone-breakout/raspberry-pi-wiring-test).  
- Ensure the _/boot/firmware/config.txt_ file has the following setting from above: ```dtoverlay=googlevoicehat-soundcard```.  
  - If this setting was not present, add it and reboot the RPi.  
- Test connectivity with: ```arecord -l```.

If successful, you should see a new device appear! Otherwise, troubleshoot with the Adafruit guide above.  

- Test recording capability with the following:  
  - Record some sound with: ```arecord -D pipewire -c1 -r 48000 -f S32_LE -t wav -V mono -v test_mic.wav```.  
  - Play it back with media player (e.g. VLC).

## Camera setup
Let's give your RPi some eyes!
- Update the _/boot/firmware/config.txt_ file with the following:  
  - Adding ```dtoverlay=imx708,cam0```.  
  - Remove/comment out ```camera_auto_detect=1```.  
- Power off RPi.  
- Connect your camera to the Nano Base Board via the camera's CSI cable.  
- Power up RPi.  
- Install the camera programs: ```sudo apt install libcamera-apps```.  

Test camera functionality with:
- A 10s video: ```rpicam-vid -t 10s --codec libav -o test.mp4```.  
- A photo: ```rpicam-jpeg -o test.jpg```.

## Cellular setup
Converting your RPi from a "smart" to a "smartphone".  
- Connect the modem to the Nano Base Board by the USB port.

Management of the modem should be mostly taken care of by software installed earlier. But you may need to set up the APN (for cellular data) and the MMS (image messaging) settings.  
  - Your SIM provider have a website documenting:  
    - Their public APN address.  
    - The MMSC settings for MMS.  
  - If updating the settings doesn't give you connectivity straight away, you may need to reboot your RPi.  

## Power management
_Work in progress_  
Currently planning on using a Witty Pi 4 L3V7 with a 6000mAH battery  

## Recommended additional programs
- Dolphin: The standard file explorer. Download from ```apt```.  
- Gwenview: A simple image viewer with convenient editing tools. Download from ```apt```.  
- Pi Camera GUI: A Python script that can run as a camera program. [Download it here](https://github.com/jackyu412/pi-camera-gui).  
- VLC: The only media player you will ever need. Runs any video file.  
- Flatpak to easily install the following programs if needed:  
   - Signal  
   - WhatsApp (Whatsie)  

## Hardware used

### Computing board stuff  
Raspberry Pi CM4  
Waveshare Nano Base Board B  
SD card (if not using a CM4 with eMMC flash, I will be assuming an SD card is used)
### Cellular  
SIMCOM SIM7600E-H 4G (use the appropriate modem variant for your region)  
Antenna
### Camera  
Raspberry Pi Camera Module 3 (SC0872)
### Touchscreen  
Waveshare 6.25inch DSI LCD
### Speaker  
Adafruit I2S 3W Class D Amplifier (MAX98357A)  
4 Ohm, 2.5W speaker
### Microphone  
Adafruit I2S breakout (MEMSSPH0645LM4H)
### Power  
Witty Pi 4 L3V7  
6000mAH battery
### Misc.  
Wires  
Buttons  
Fingers

## Disclaimer  
This mad idea was my own, which should perhaps be a warning.