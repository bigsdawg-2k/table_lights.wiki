## MCU
ESP-WROOM-32 Wi-Fi+BT+BLE MCU IEEE802.11b/g/n
https://docs.espressif.com/projects/esp-idf/en/latest/esp32/hw-reference/esp32/get-started-devkitc.html

![Pinout](https://github.com/bigsdawg-2k/table_lights/blob/main/datasheets/PinoutPhoto.png)

To get board into program mode: 
1. Hold PB_BOOT
2. Press and release PB_EN
3. Release PB_EN

Confirmed GPIOS (It seems like the Arduino pin numbers are based on GPIO#):
* GPIO2 (Ard.2) - J3.15 on Espressif Dev Kit, Pin24 in diagram above (built-in LED)
* GPIO23 (Ard.23) - J1.2 on Espresssif Dev Kit