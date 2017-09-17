# DevKit1
DevKit1 was very recently released in a small batch of prototypes. It was designed with the ESP8266 as its main controller, an Atmega328p IOPU, an SSD1306 i2c module, and plenty of debugging ports.

[DevKit1 PCBs can be purchased directly from the manufacturer here.](https://www.seeedstudio.com/undefined-g-1040190)

The Bill Of Materials, along with links to digikey items, can be found in the source code files.

DevKit1 is not to be considered a commercial unit for regular play. It is instead solely intended for test-playing, debugging, and development.

![DevKit1](https://i.imgur.com/vw5WOd3.jpg)

### Features
* Contains footprints for an ESP8266 circuit, but can use an ESP-01 module instead.
* Can be configure run OpenCritter from the ESP8266 with the Atmega328p as an IOPU module.
* Can alternatively be configured to run OpenCritter Lite on the Atmega328p and control the ESP over UART.
* Breakouts for extra ESP8266 pins (if using custom circuit), and Atmega328p pins.
* Footprints for Atmega328p clock source.
* UART headers for the ESP and Atmega circuits.
* SPI header for Atmega328p circuit.
* Four i2c bus headers.
* Built-in ESP-01 programming circuit.
* Built-in input/output buttons, buzzer, motor header, heart LED, and OLED display.

### Known issues
* ***The + and - silk screen symbols are reversed on the UART headers!***
* The Chip Enable pin must be pulled high by bridging JP3. The pads of this jumper are incredibly fragile and will easily lift.

### Features planned for next DevKit
* Built-in Serial-to-USB.
* Built-in LiPo Battery charging circuit with regulator.
* Built-in battery charge meter.
* Attiny-based IOPU.