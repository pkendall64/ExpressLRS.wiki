# ESP 2400 Tx
* WS2812 on GPIO15
  * ~~extensions to RGB led colors for status~~
    * https://github.com/ExpressLRS/ExpressLRS/pull/585
  * ~~Event framework for~~
    * ~~listeners: OLED, TFT, LUA, RGB, Buzzer~~
    * ~~sources: LUA, Joystick, Button~~
    * https://github.com/ExpressLRS/ExpressLRS/pull/941

# ESP 2400 Rx
  * ~~Betaflight Passthrough could return the target_name when a special telemetry message is sent~~
    * ~~This would allow the uploader to check that the firmware being uploaded is for the correct target~~
    * https://github.com/ExpressLRS/ExpressLRS/pull/545

# ESP Targets
* ~~Modify web page to scan and save "_home_" network~~
  * ~~If "_home_" network stored then run in STA or AP mode when doing WIFI update depending on if connection to AP is available~~
  * https://github.com/ExpressLRS/ExpressLRS/pull/527
* ~~Check firmware during upload to see if it's target name matches~~
  * https://github.com/ExpressLRS/ExpressLRS/pull/545

# General
* Move binding from a boolean to a connectionState
* Change Web UI to user material design
   - https://materializecss.github.io/materialize/