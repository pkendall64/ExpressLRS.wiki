# Crashes

## 1 Powering on
```
Backtrace: 0x40083445:0x3ffc0110 0x4008fe2d:0x3ffc0140 0x4000bfed:0x3ffbbc60 0x40093d95:0x3ffbbc70 0x40151f6e:0x3ffbbc90 0x40151fcb:0x3ffbbcd0 0x400e7a65:0x3ffbbd00 0x400e7b27:0x3ffbbd20 0x400e8009:0x3ffbbd40 0x400e6205:0x3ffbbd80 0x400824db:0x3ffbbdc0 0x40092c22:0x3ffbbdf0
```

```
0x40083445: _uart_isr at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c:83
0x4008fe2d: _xt_lowint1 at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/xtensa_vectors.S:1154
0x4000bfed: ?? ??:0
0x40093d95: vTaskExitCritical at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/tasks.c:4274
0x40151f6e: esp_intr_alloc_intrstatus at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/esp32/intr_alloc.c:668
0x40151fcb: esp_intr_alloc at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/esp32/intr_alloc.c:688
0x400e7a65: uartEnableInterrupt at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c:110 (discriminator 12)
0x400e7b27: uartAttachRx at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c:151
0x400e8009: uartBegin at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c:219
0x400e6205: HardwareSerial::begin(unsigned long, unsigned int, signed char, signed char, bool, unsigned long) at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/HardwareSerial.cpp:55
0x400824db: CRSF::ESP32uartTask(void*) at /Users/paul/Projects/Quad/ExpressLRS/src/lib/CRSF/CRSF.cpp:784
0x40092c22: vPortTaskWrapper at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/port.c:143
```
```
Backtrace: 0x400e82a9:0x3ffce7d0 0x40092c22:0x3ffce7f0
```
```
0x400e82a9: loopTask(void*) at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/main.cpp:23
0x40092c22: vPortTaskWrapper at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/port.c:143
```
and

```
Backtrace: 0x40083494:0x3ffc0110 0x4008fe2d:0x3ffc0140 0x4000bfed:0x3ffbbb60 0x40093d95:0x3ffbbb70 0x40151f6e:0x3ffbbb90 0x40151fcb:0x3ffbbbd0 0x400e7a65:0x3ffbbc00 0x400e7b27:0x3ffbbc20 0x400e8009:0x3ffbbc40 0x400e6205:0x3ffbbc80 0x400824db:0x3ffbbcc0 0x40092c22:0x3ffbbcf0
```
```
0x40083494: _uart_isr at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c:86
0x4008fe2d: _xt_lowint1 at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/xtensa_vectors.S:1154
0x4000bfed: ?? ??:0
0x40093d95: vTaskExitCritical at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/tasks.c:4274
0x40151f6e: esp_intr_alloc_intrstatus at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/esp32/intr_alloc.c:668
0x40151fcb: esp_intr_alloc at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/esp32/intr_alloc.c:688
0x400e7a65: uartEnableInterrupt at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c:110 (discriminator 12)
0x400e7b27: uartAttachRx at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c:151
0x400e8009: uartBegin at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c:219
0x400e6205: HardwareSerial::begin(unsigned long, unsigned int, signed char, signed char, bool, unsigned long) at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/HardwareSerial.cpp:55
0x400824db: CRSF::ESP32uartTask(void*) at /Users/paul/Projects/Quad/ExpressLRS/src/lib/CRSF/CRSF.cpp:784
0x40092c22: vPortTaskWrapper at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/port.c:143
```
```
Backtrace: 0x40092b97:0x3ffce750 0x400e7bd9:0x3ffce770 0x400e6081:0x3ffce790 0x400d5142:0x3ffce7b0 0x400e82a9:0x3ffce7d0 0x40092c22:0x3ffce7f0
```
```
0x40092b97: uxQueueMessagesWaiting at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/queue.c:1749
0x400e7bd9: uartAvailable at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c:285
0x400e6081: HardwareSerial::available() at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/HardwareSerial.cpp:116
0x400d5142: loop() at /Users/paul/Projects/Quad/ExpressLRS/src/src/tx_main.cpp:1045
0x400e82a9: loopTask(void*) at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/main.cpp:23
0x40092c22: vPortTaskWrapper at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/port.c:143
```

## 2 Starting WiFi

Oh dear, looks like we should detach the interrupt before stopping the SPI bus!
https://github.com/ExpressLRS/ExpressLRS/pull/896

```
Backtrace: 0x4009571a:0x3ffc05a0 0x40094740:0x3ffc05c0 0x40092a5b:0x3ffc05e0 0x4019a285:0x3ffc0620 0x40186990:0x3ffc0640 0x401869a6:0x3ffc0660 0x400829ae:0x3ffc0680 0x40082669:0x3ffc06b0 0x40082682:0x3ffc06e0 0x400827ad:0x3ffc0700 0x40082dad:0x3ffc0720 0x4008fe2d:0x3ffc0740 0x4000bfed:0x3ffce5e0 0x40093b62:0x3ffce5f0 0x400925fc:0x3ffce610 0x4019a08b:0x3ffce650 0x4018692b:0x3ffce670 0x400e46c5:0x3ffce690 0x400e439a:0x3ffce6b0 0x400d2925:0x3ffce6d0 0x400d4281:0x3ffce750 0x400e5f5d:0x3ffce770 0x400d47eb:0x3ffce790 0x400d509f:0x3ffce7b0 0x400e82a9:0x3ffce7d0 0x40092c22:0x3ffce7f0
```
```
0x4009571a: vListInsert at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/list.c:188
0x40094740: vTaskPlaceOnEventList at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/tasks.c:2901
0x40092a5b: xQueueGenericReceive at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/queue.c:1590
0x4019a285: spiTransferBytes at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-spi.c:676 (discriminator 1)
0x40186990: SPIClass::transferBytes(unsigned char const*, unsigned char*, unsigned int) at /Users/paul/.platformio/packages/framework-arduinoespressif32/libraries/SPI/src/SPI.cpp:246
0x401869a6: SPIClass::transfer(unsigned char*, unsigned int) at /Users/paul/.platformio/packages/framework-arduinoespressif32/libraries/SPI/src/SPI.cpp:219
0x400829ae: SX1280Hal::WriteCommand(RadioCommands_u, unsigned char*, unsigned char) at /Users/paul/Projects/Quad/ExpressLRS/src/lib/SX1280Driver/SX1280_hal.cpp:166
0x40082669: SX1280Driver::ClearIrqStatus(unsigned short) at /Users/paul/Projects/Quad/ExpressLRS/src/lib/SX1280Driver/SX1280.cpp:280
0x40082682: SX1280Driver::TXnbISR() at /Users/paul/Projects/Quad/ExpressLRS/src/lib/SX1280Driver/SX1280.cpp:289
0x400827ad: SX1280Hal::dioISR() at /Users/paul/Projects/Quad/ExpressLRS/src/lib/SX1280Driver/SX1280_hal.cpp:347
0x40082dad: __onPinInterrupt at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-gpio.c:220
0x4008fe2d: _xt_lowint1 at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/xtensa_vectors.S:1154
0x4000bfed: ?? ??:0
0x40093b62: xTaskGetSchedulerState at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/tasks.c:4013
0x400925fc: xQueueGenericSend at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/queue.c:724
0x4019a08b: spiStopBus at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-spi.c:410
0x4018692b: SPIClass::end() at /Users/paul/.platformio/packages/framework-arduinoespressif32/libraries/SPI/src/SPI.cpp:79
0x400e46c5: SX1280Hal::end() at /Users/paul/Projects/Quad/ExpressLRS/src/lib/SX1280Driver/SX1280_hal.cpp:39
0x400e439a: SX1280Driver::End() at /Users/paul/Projects/Quad/ExpressLRS/src/lib/SX1280Driver/SX1280.cpp:44
0x400d2925: BeginWebUpdate() at /Users/paul/Projects/Quad/ExpressLRS/src/src/ESP32_WebUpdate.cpp:346
0x400d4281: operator() at /Users/paul/Projects/Quad/ExpressLRS/src/src/tx_main.cpp:611
 (inlined by) _FUN at /Users/paul/Projects/Quad/ExpressLRS/src/src/tx_main.cpp:628
0x400e5f5d: luaHandleUpdateParameter() at /Users/paul/Projects/Quad/ExpressLRS/src/lib/LUA/lua.cpp:273
0x400d47eb: HandleUpdateParameter() at /Users/paul/Projects/Quad/ExpressLRS/src/src/tx_main.cpp:748
0x400d509f: loop() at /Users/paul/Projects/Quad/ExpressLRS/src/src/tx_main.cpp:1008
0x400e82a9: loopTask(void*) at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/main.cpp:23
0x40092c22: vPortTaskWrapper at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/port.c:143
```
```
Backtrace: 0x40093c31:0x3ffc00c0 0x40094406:0x3ffc00f0 0x40092d0f:0x3ffc0110 0x4009559d:0x3ffc0130 0x4008fe36:0x3ffc0140 0x4000bfed:0x3ffbbd10 0x40093d95:0x3ffbbd20 0x40092ba7:0x3ffbbd40 0x400e7bd9:0x3ffbbd60 0x400e6081:0x3ffbbd80 0x40082330:0x3ffbbda0 0x400824e7:0x3ffbbdc0 0x40092c22:0x3ffbbdf0
```
```
0x40093c31: vPortCPUAcquireMutexIntsDisabledInternal at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/portmux_impl.inc.h:88
 (inlined by) vPortCPUAcquireMutexIntsDisabled at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/portmux_impl.h:98
 (inlined by) vTaskEnterCritical at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/tasks.c:4201
0x40094406: xTaskIncrementTick at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/tasks.c:2490
0x40092d0f: xPortSysTickHandler at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/port.c:289
0x4009559d: _frxt_timer_int at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/portasm.S:303
0x4008fe36: _xt_lowint1 at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/xtensa_vectors.S:1154
0x4000bfed: ?? ??:0
0x40093d95: vTaskExitCritical at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/tasks.c:4274
0x40092ba7: uxQueueMessagesWaiting at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/queue.c:1753
0x400e7bd9: uartAvailable at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-uart.c:285
0x400e6081: HardwareSerial::available() at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/HardwareSerial.cpp:116
0x40082330: CRSF::handleUARTin() at /Users/paul/Projects/Quad/ExpressLRS/src/lib/CRSF/CRSF.cpp:521
0x400824e7: CRSF::ESP32uartTask(void*) at /Users/paul/Projects/Quad/ExpressLRS/src/lib/CRSF/CRSF.cpp:790 (discriminator 1)
0x40092c22: vPortTaskWrapper at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/port.c:143
```


## 3 Starting WiFi

Same as #2

```
Backtrace: 0x4009571a:0x3ffc05a0 0x40094740:0x3ffc05c0 0x40092a5b:0x3ffc05e0 0x4019a285:0x3ffc0620 0x40186990:0x3ffc0640 0x401869a6:0x3ffc0660 0x400829ae:0x3ffc0680 0x40082669:0x3ffc06b0 0x40082682:0x3ffc06e0 0x400827ad:0x3ffc0700 0x40082dad:0x3ffc0720 0x4008fe2d:0x3ffc0740 0x40199b4c:0x3ffce630 0x4019a07d:0x3ffce650 0x4018692b:0x3ffce670 0x400e46c5:0x3ffce690 0x400e439a:0x3ffce6b0 0x400d2925:0x3ffce6d0 0x400d4281:0x3ffce750 0x400e5f5d:0x3ffce770 0x400d47eb:0x3ffce790 0x400d509f:0x3ffce7b0 0x400e82a9:0x3ffce7d0 0x40092c22:0x3ffce7f0
```
```
0x4009571a: vListInsert at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/list.c:188
0x40094740: vTaskPlaceOnEventList at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/tasks.c:2901
0x40092a5b: xQueueGenericReceive at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/queue.c:1590
0x4019a285: spiTransferBytes at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-spi.c:676 (discriminator 1)
0x40186990: SPIClass::transferBytes(unsigned char const*, unsigned char*, unsigned int) at /Users/paul/.platformio/packages/framework-arduinoespressif32/libraries/SPI/src/SPI.cpp:246
0x401869a6: SPIClass::transfer(unsigned char*, unsigned int) at /Users/paul/.platformio/packages/framework-arduinoespressif32/libraries/SPI/src/SPI.cpp:219
0x400829ae: SX1280Hal::WriteCommand(RadioCommands_u, unsigned char*, unsigned char) at /Users/paul/Projects/Quad/ExpressLRS/src/lib/SX1280Driver/SX1280_hal.cpp:166
0x40082669: SX1280Driver::ClearIrqStatus(unsigned short) at /Users/paul/Projects/Quad/ExpressLRS/src/lib/SX1280Driver/SX1280.cpp:280
0x40082682: SX1280Driver::TXnbISR() at /Users/paul/Projects/Quad/ExpressLRS/src/lib/SX1280Driver/SX1280.cpp:289
0x400827ad: SX1280Hal::dioISR() at /Users/paul/Projects/Quad/ExpressLRS/src/lib/SX1280Driver/SX1280_hal.cpp:347
0x40082dad: __onPinInterrupt at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-gpio.c:220
0x4008fe2d: _xt_lowint1 at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/xtensa_vectors.S:1154
0x40199b4c: spiInitBus at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-spi.c:395
0x4019a07d: spiStopBus at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/esp32-hal-spi.c:409
0x4018692b: SPIClass::end() at /Users/paul/.platformio/packages/framework-arduinoespressif32/libraries/SPI/src/SPI.cpp:79
0x400e46c5: SX1280Hal::end() at /Users/paul/Projects/Quad/ExpressLRS/src/lib/SX1280Driver/SX1280_hal.cpp:39
0x400e439a: SX1280Driver::End() at /Users/paul/Projects/Quad/ExpressLRS/src/lib/SX1280Driver/SX1280.cpp:44
0x400d2925: BeginWebUpdate() at /Users/paul/Projects/Quad/ExpressLRS/src/src/ESP32_WebUpdate.cpp:346
0x400d4281: operator() at /Users/paul/Projects/Quad/ExpressLRS/src/src/tx_main.cpp:611
 (inlined by) _FUN at /Users/paul/Projects/Quad/ExpressLRS/src/src/tx_main.cpp:628
0x400e5f5d: luaHandleUpdateParameter() at /Users/paul/Projects/Quad/ExpressLRS/src/lib/LUA/lua.cpp:273
0x400d47eb: HandleUpdateParameter() at /Users/paul/Projects/Quad/ExpressLRS/src/src/tx_main.cpp:748
0x400d509f: loop() at /Users/paul/Projects/Quad/ExpressLRS/src/src/tx_main.cpp:1008
0x400e82a9: loopTask(void*) at /Users/paul/.platformio/packages/framework-arduinoespressif32/cores/esp32/main.cpp:23
0x40092c22: vPortTaskWrapper at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/port.c:143
```
```
Backtrace: 0x40093c2e:0x3ffc00c0 0x40094406:0x3ffc00f0 0x40092d0f:0x3ffc0110 0x4009559d:0x3ffc0130 0x4008fe36:0x3ffc0140 0x4008249e:0x3ffbbca0 0x400824e7:0x3ffbbcc0 0x40092c22:0x3ffbbcf0
```
```
0x40093c2e: uxPortCompareSet at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/include/freertos/portmacro.h:353
 (inlined by) vPortCPUAcquireMutexIntsDisabledInternal at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/portmux_impl.inc.h:86
 (inlined by) vPortCPUAcquireMutexIntsDisabled at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/portmux_impl.h:98
 (inlined by) vTaskEnterCritical at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/tasks.c:4201
0x40094406: xTaskIncrementTick at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/tasks.c:2490
0x40092d0f: xPortSysTickHandler at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/port.c:289
0x4009559d: _frxt_timer_int at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/portasm.S:303
0x4008fe36: _xt_lowint1 at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/xtensa_vectors.S:1154
0x4008249e: CRSF::handleUARTin() at /Users/paul/Projects/Quad/ExpressLRS/src/lib/CRSF/CRSF.cpp:593
0x400824e7: CRSF::ESP32uartTask(void*) at /Users/paul/Projects/Quad/ExpressLRS/src/lib/CRSF/CRSF.cpp:790 (discriminator 1)
0x40092c22: vPortTaskWrapper at /home/runner/work/esp32-arduino-lib-builder/esp32-arduino-lib-builder/esp-idf/components/freertos/port.c:143
```
