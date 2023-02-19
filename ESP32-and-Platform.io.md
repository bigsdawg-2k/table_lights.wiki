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

# Timers
Use prescaler of 80 to get 1 timer count to equal 1us.
 
>  timer = timerBegin(0, 80, true);
>
>  // Set alarm to call onTimer function every second 
>  // (value in pre-scaled counter ticks because of 1/80 prescaler and 80MHz default clock).
>  // Repeat the alarm (third parameter)
>  timerAlarmWrite(timer, 1000000, true);

If the prescaler were 40 then the number in timerAlarmWrite would be 2,000,000 because each prescaled tick is now 0.5us (40/80E6).