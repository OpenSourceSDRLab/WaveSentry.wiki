# Method A: Flashing the firmware via Flash Download Tool
## Step 1 - Open the Expressif Flash Download Tool

- Download the Tool from https://dl.espressif.com/public/flash_download_tool.zip
- Open the "[[Flash Download Tool](https://dl.espressif.com/public/flash_download_tool.zip)]" tool
- The following interface will appear
<img width="333" height="285" alt="image" src="https://github.com/user-attachments/assets/4dc563ae-14cf-4614-a762-110cde550ffd" />

- Select ESP32 and click the "OK" button

## Step 2 - Choose the Firmware file (.bin)
Go to the tab 'SPIDownload' and import the .bin file.  
Enter the addresses behind the shown files:
- \bin\esp32_marauder.ino.bootloader.bin @ 00001000
- \esp32_marauder.ino.partitions.bin @ 00008000
- \boot_app0.bin @ 0000e000
- \esp32_marauder.ino.bin @ 00010000

Change the following settings below:
- serial port: COM4 (see windows device manager for the correct COM port number on your system)
- baud rate: 921600
<img width="863" height="634" alt="image" src="https://github.com/user-attachments/assets/9f1d9370-682d-4ea1-9f70-93c70a87ba90" />


## Step 3 - Connect the WaveSentry for flashing
- Connect the WaveSentry to your computer
- Press and Hold the "Flash". At the same time press the "RESET" button one time.
- Now the device enters the DFU mode.

- In the Flash Download Tool click the "START" button to start flashing the firmware.

### Troubleshooting
If your device does not enter into the DFU mode according to the above steps. You will see the folowing screen:
<img width="851" height="186" alt="image" src="https://github.com/user-attachments/assets/8a790034-4510-496d-bdb6-ba4f5f0af91c" />

To solve this, rotate rotation wheel on the WaveSentry counterclockwise or clockwise for 360 degree in one move. The device will enter the DFU mode. The Firmware Download Tool will show the boot into DFU:

<img width="851" height="350" alt="image" src="https://github.com/user-attachments/assets/14d71928-8e83-45f2-92c9-4848564e10f3" />

# Method B: Flashing the firmware via SD Card

- Changing the file name "wavesentry_pro.ino.bin" to "update.bin"
- Copy the firmware file to a FAT32 formated SD card
- Insert the TF card to the WaveSentry
- Turn on the WaveSentry

The SD card icon above the LCD screen will be green. Click to enter the "Device" menu, select "Update Firmware" and click to upgrade the firmware.