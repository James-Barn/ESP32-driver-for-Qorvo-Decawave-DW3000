# ESP32 driver for Qorvo/Decawave DW3000

This code is a driver for interfacing with a DW3000 with the ESP32.

The driver has been tested with ESP IDF v5.5.1, and an ESP32C3 - although it's likely to work equally as well on other libraries due to basic funcionality.
## Installation

It can be added to your ESP-IDF project as a component via:

```bash
  set(EXTRA_COMPONENT_DIRS components/dw3000-driver/)
```
    
The config settings can be found in the menu editor for your ESP-IDF project's configuration.

## Usage/First Steps

To ensure that your DW3000 is working normally I recommend first initialising it via this code.

```cpp
dw3000_hw_init();
dw3000_hw_reset();
uint32_t dev_id = dwt_readdevid();
LOG_INF("DEVID %x", devid);
```

Then test transmission and receiving via the receive and transmit functions found in the library.


## Authors

- [@James-Barn](https://github.com/James-Barn)


## Contributing

Contributions are always welcome!
