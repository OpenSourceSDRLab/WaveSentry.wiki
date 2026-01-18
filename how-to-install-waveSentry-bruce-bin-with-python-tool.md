# install esptool on windows or linux or arm
you can find your platform with official release.[v5.1.0](https://github.com/espressif/esptool/releases/tag/v5.1.0)

# copy your build firmware bin under your esptool folder
## for windows 11 platform example
esptool.exe --port **COMX** write-flash 0x00000 Bruce-WaveSentry-R1.bin

