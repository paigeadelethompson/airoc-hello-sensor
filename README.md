# AIROC hello sensor

Sample PlatformIO project for AIROC Bluetooth SoCs using
[platform-airoc](https://github.com/paigeadelethompson/platform-airoc)
(no ModusToolbox). Envs for cyw20819 (default, plus `-debug`),
cyw20820, cyw20719, cyw20721, cyw20706, cyw20735, cyw20835,
cyw43012, cyw20736, cyw20739.

Drop BTSDK application sources (e.g. Infineon
mtb-example-btsdk-ble-hello-sensor `*.c`/`*.h`,
`COMPONENT_btstack_v1/`) into `src/`, then:

```sh
pio run -e cyw20819
pio run -e cyw20819 -t upload
pio debug -e cyw20819-debug
```

`src/airoc_pins.h` is the pin definition file (force-included;
override with `custom_airoc_pins`). SDK version pinning via
`platform_packages` is documented in `platformio.ini` and the
platform README.
