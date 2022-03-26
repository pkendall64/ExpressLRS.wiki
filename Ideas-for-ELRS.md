# TODO
- [ ] Port MUI to main formware
- [ ] Feature level debugging  i.e. DEBUG_LOG is general debugging and DEBUG_RCVR_LINKSTATS should be able to debug independently from DEBUG_LOG
- [ ] Investigate light-power mode for ESP8285
- [ ] Add Model/Match to TFT/OLED
  - Display current model# on idle screen

# Doing
- [x] Bump detection on Axis module
  - in branch `smack-transfer`
- [x] rx_main.cpp:MspReceiveComplete() allow LUA packets if no model match and allow RX LUA to send back model id
  - in PR#1436
- [ ] Binary firmware releases

```
DIY_2400_RX_STM32_CCG_Nano_v0_5_via_STLINK	0x4000  bootloader/sx1280_rx_nano_pcb_v0.5_bootloader.bin

Frsky_TX_R9M_via_STLINK				0x4000  bootloader/r9m_bootloader.bin
Frsky_TX_R9M_LITE_via_STLINK			0x4000  bootloader/r9m_bootloader.bin
Frsky_TX_R9M_LITE_PRO_via_STLINK		0x8000  bootloader/r9m_lite_pro_bootloader.bin
Frsky_RX_R9MM_R9MINI_via_STLINK			0x8000  bootloader/r9mm_bootloader.bin
Frsky_RX_R9SLIM_via_STLINK                      0x8000  bootloader/r9slim_no_btn_bootloader.bin
Frsky_RX_R9SLIMPLUS_via_STLINK			0x8000  bootloader/r9slim_plus_bootloader.bin
Frsky_RX_R9SLIMPLUS_OTA_via_STLINK		0x8000  bootloader/r9slim_plus_ota_bootloader.bin
Frsky_RX_R9MX_via_STLINK			0x8000  bootloader/r9mx_bootloader.bin
Jumper_RX_R900MINI_via_STLINK			0x8000  bootloader/jumper_r900_bootloader.bin

HappyModel_TX_ES915TX_via_STLINK		0x4000  bootloader/r9m_bootloader.bin
HappyModel_RX_ES915RX_via_STLINK	        0x8000  bootloader/r9mm_bootloader.bin
HappyModel_PP_2400_RX_via_STLINK		0x4000  bootloader/sx1280_rx_nano_pcb_v0.5_bootloader.bin

GHOST_2400_TX_via_STLINK                        0x4000  bootloader/ghost/ghost_tx_bootloader.bin
GHOST_2400_TX_LITE_via_STLINK                   0x4000  bootloader/ghost/ghost_tx_bootloader.bin
GHOST_ATTO_2400_RX_via_STLINK                   0x4000  bootloader/ghost/ghost_atto_bootloader.bin

NamimnoRC_VOYAGER_900_TX_via_STLINK             0x4000  bootloader/namimnorc/tx/namimnorc_tx_bootloader.bin
NamimnoRC_VOYAGER_900_RX_via_STLINK             0x8000  bootloader/namimnorc/rx/voyager_900_bootloader.bin
NamimnoRC_FLASH_2400_TX_via_STLINK              0x4000  bootloader/namimnorc/tx/namimnorc_tx_bootloader.bin
NamimnoRC_FLASH_2400_RX_via_STLINK              0x8000  bootloader/namimnorc/rx/flash_2400_bootloader.bin

FM30_TX_via_STLINK                              0x1000  bootloader/fm30_bootloader.bin
FM30_RX_MINI_via_STLINK                         0x4000  bootloader/fm30_mini_bootloader.bin
FM30_RX_MINI_AS_TX_via_STLINK                   0x4000  bootloader/fm30_mini_bootloader.bin
```
# ESP 2400 Tx

# ESP 2400 Rx

# ESP Targets

# General
* Move binding from a boolean to a connectionState
* Change Web UI to user material design
   - https://materializecss.github.io/materialize/