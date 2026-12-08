# ESP32 PLC: hardware bring-up and FreeRTOS boiler control

Bring-up, hardware validation and FreeRTOS firmware for **PLC_ESP32**, an industrial ESP32 controller board with relay and triac outputs, opto-isolated inputs, analog I/O and an OLED display.

**Status:** built, validated and running on real hardware.

**Case study:** [nicojramos.github.io/esp32-plc-freertos](https://nicojramos.github.io/esp32-plc-freertos/)

![Assembled PLC_ESP32 board](docs/img/board-3d.webp)

## Who did what

This was my final project for Advanced Embedded Systems II (Universidad Nacional de Rosario, 2026).

| | |
|---|---|
| Original PCB design (2021) | Agustín Zuliani, classmate, in KiCad |
| Design revision, assembly and soldering (THT and SMD) | Nicolas Ramos |
| Pin mapping and hardware validation of every block | Nicolas Ramos |
| Board support library, OLED driver, FreeRTOS firmware, UML model | Nicolas Ramos |

The board's KiCad files are not in this repository because the original design is my classmate's.

## The board

| Block | Description | ESP32 pins |
|---|---|---|
| I0.0 – I0.3 | 4 opto-isolated digital inputs (PC817) | GPIO 5, 15, 16, 34 |
| Q0.0 – Q0.2 | 3 relay outputs | GPIO 4, 17, 18 |
| Q0.3 – Q0.7 | Triac outputs with MOC3021 opto-drivers | GPIO 19, 23, 27, 32, 33 |
| A0.0 – A0.1 | 2 analog inputs (ADC1) | GPIO 36, 35 |
| DAC0.0 – DAC0.1 | 2 analog outputs (8-bit DAC) | GPIO 25, 26 |
| OLED | 128×64 SH1106, I²C address 0x3C | SDA 21, SCL 22 |
| Buzzer / RGB LED | Alarm sounder and status LED | GPIO 2 / 14, 13, 12 |
| RTC | DS3231 module with CR2032 backup | I²C |

## Hardware validation

`firmware/hardware-validation/` holds the Arduino sketch I used to test each block before writing the real-time firmware:

- Digital inputs: idle and active levels on every opto input.
- Outputs: sequential and input-driven switching of all 8 outputs on real loads.
- Analog inputs: applied voltage against ADC counts, logged over serial.
- DACs: fixed 1.2 V and 3.0 V outputs, checked with a multimeter.
- OLED, buzzer and RGB LED.

## Firmware: boiler temperature control

`firmware/freertos-temp-control/` is an ESP-IDF project (built with ESP-IDF 5.5):

- **Control:** an LM35 on A0.0 measures temperature. Q0.0 drives the heater with ±1 °C hysteresis around the setpoint.
- **Setpoint:** sent as a line over UART0 (USB).
- **Alarm:** a pressure switch on I0.0 triggers an over-pressure alarm. The heater turns off, the fan on Q0.1 turns on and the buzzer pulses. The alarm clears after 2 s with the input inactive.
- **Local display:** temperature and setpoint on the OLED.
- **Web interface:** the ESP32 runs its own Wi-Fi access point. Open `http://192.168.4.1` for the status page, or `/api/status` for JSON.

| Task | Priority | Period | Job |
|---|---|---|---|
| `task_control` | 5 | 100 ms | Hysteresis loop, alarm state machine, outputs |
| `task_adc` | 4 | 200 ms | Calibrated LM35 reading |
| `task_uart` | 3 | blocking | Setpoint parsing, sent through a queue |
| `web_ui_task` | 3 | once | Starts the Wi-Fi AP and HTTP server, then deletes itself |
| `task_display` | 2 | 500 ms | OLED refresh |

Shared state is a single struct guarded by a mutex. Tasks copy what they need and release the mutex before slow work, such as I²C writes or JSON formatting. If the web handler can't get the mutex within 80 ms it answers 503 rather than serve inconsistent data.

### Build

```
cd firmware/freertos-temp-control
idf.py set-target esp32
idf.py build flash
```

The console is disabled (`sdkconfig.defaults`) because UART0 carries the setpoint. Open any serial terminal on the USB port at 115200 baud, type a value such as `45` and press Enter.

The Wi-Fi network name and password are set in `main/web_ui.c` (`WEB_AP_SSID`, `WEB_AP_PASSWORD`). Change the password before using the board outside a lab.

## License

© 2026 Nicolas Ramos.
