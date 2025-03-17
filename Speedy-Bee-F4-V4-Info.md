## Description

Manufacturer website: 

This website provides ardupilot related details about the board: 


## Software

You'll need the [STM32CubeProg](https://www.st.com/en/development-tools/stm32cubeprog.html) software to reflash the board's firmware.

The Speedy Bee F4 board so Lua scripting is not available for it ([source](https://ardupilot.org/copter/docs/common-lua-scripts.html)). To implement custom functionality you will need to recompile the firmware as described [here](https://ardupilot.org/copter/docs/common-oem-customizations.html#common-oem-customizations).

Flight configurations can be uploaded by a mission planning software such as Mission Planner (Windows) or QGroundControl (Windows, Linux)