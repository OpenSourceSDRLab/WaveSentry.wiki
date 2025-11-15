# Method A: Flashing the firmware via Flash Download Tool
## Step 1:
Open the "[[Flash Download Tool](https://dl.espressif.com/public/flash_download_tool.zip)]" tool and the following interface will appear: Select ESP32 and click the "OK" button;

<img width="333" height="285" alt="image" src="https://github.com/user-attachments/assets/4dc563ae-14cf-4614-a762-110cde550ffd" />


## Step 2:
Import the bin file according to the following diagram, and set the address bit, serial port, and baud rate.
<img width="863" height="634" alt="image" src="https://github.com/user-attachments/assets/9f1d9370-682d-4ea1-9f70-93c70a87ba90" />

As shown in the above figure, the settings have been completed and we are waiting to flash the firmware.
 (The serial port corresponding to each computer is different, so according to the device manager, select the serial port number of the device).

## Step 3: 
Connect the Wavecenter product to your computer, hold down the "Flash" button without releasing it, and then press the "RESET" button one time;
At this point, the device enters into the DFU mode.

Click the "START" button with the mouse to start flashing the firmware.

However, if your device does not enter into the DFU mode according to the above operation. The specific interface will be in the state shown in the following figure. 
<img width="851" height="186" alt="image" src="https://github.com/user-attachments/assets/8a790034-4510-496d-bdb6-ba4f5f0af91c" />


At this time, please rotate the 360 degree rotation button on the device counterclockwise or clockwise by one step, then your device will enter the DFU  mode successfully. The display will be like the following figure.

<img width="851" height="350" alt="image" src="https://github.com/user-attachments/assets/14d71928-8e83-45f2-92c9-4848564e10f3" />

# Method B: Flashing the firmware via TF Card
After changing the file name "wavesentry_pro.ino.bin" to "update. bin", copy it to a TF card (FAT32 format);
After inserting the TF card, turn on the power; The TF card icon above the LCD screen will be green. Click to enter the "Device" menu, and then click "Update Firmware" to upgrade the firmware.