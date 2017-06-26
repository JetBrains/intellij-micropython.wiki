## Installation

1. Install the latest version of the CH340G driver (Windows, macOS)

Note: For macOS Sierra the required driver version is 1.4 or higher. By the time of writing the official WEMOS website had only 1.3, so you had to get it from WCH, the CH340G manufacturer.

_TODO_


## Notes

How to flash MicroPython to the device:

```
python -m esptool --port <path-to-device> --baud 115200 write_flash --flash_size detect --flash_mode dio 0 <path-to-micropython-image>
```

## Maintainers

* [@vlasovskikh](https://github.com/vlasovskikh)