# ESP 2400 Tx
* Deep sleep if no activity, wake on (RTC_GPIO14) GPIO13 (GPIO_RC_SIGNAL_RX/TX) use esp_sleep_enable_ext0_wakeup()
  * Can we power down the SX1280 module? TXEN and RXEN disabled?
* WS2812 on GPIO15
  * extensions to RGB led colors for status

# ESP 2400 Rx

# ESP Targets
* ~~Modify web page to scan and save "_home_" network~~
  * ~~If "_home_" network stored then run in STA or AP mode when doing WIFI update depending on if connection to AP is available~~
  * https://github.com/ExpressLRS/ExpressLRS/pull/527
* ~~Check firmware during upload to see if it's target name matches~~
  * https://github.com/ExpressLRS/ExpressLRS/pull/545
