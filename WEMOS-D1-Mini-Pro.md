## Installation

1. Install the [latest version](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers) of the CP210x driver (Windows, macOS)
2. Connect the device to computer using MicroUSB cable.

TODO: Coming soon.

## Features

The support for WEMOS D1 mini Pro is incomplete.

Currently supported features:

* MicroPython REPL over USB


## Notes

* How to flash MicroPython to the device:

	```
	esptool.py --port /dev/tty.SLAB_USBtoUART --baud 115200 write_flash --flash_size=32m 0 --flash_mode=dio <path-to-micropython-image> 
	```
	
* The only difference from [WEMOS D1 Mini](https://github.com/vlasovskikh/intellij-micropython/wiki/WEMOS-D1-mini) seems to be increased flash size (4MB -> 16MB).

## Source Code

* [WemosD1MiniProDeviceProvider](https://github.com/vlasovskikh/intellij-micropython/blob/master/src/main/kotlin/com/jetbrains/micropython/devices/WemosD1MiniProDeviceProvider.kt)
* [Scripts](https://github.com/vlasovskikh/intellij-micropython/tree/master/scripts)

## Links
* [D1 mini Pro on WEMOS site](https://wiki.wemos.cc/products:d1:d1_mini_pro)

## Maintainers

* [@lensvol](https://github.com/lensvol)