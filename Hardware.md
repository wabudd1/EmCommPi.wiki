## [Good](#Good), [Better](#Better), [Best](#Best)

### Best:

| Category | Item            | Cost     | Source(s)   |
|----------|-----------------|----------|-----------|
| SBC      | Pi 5 - 8GB      | $80 MSRP | [Adafruit](https://www.adafruit.com/product/5813) [PiShop.us](https://www.pishop.us/product/raspberry-pi-5-8gb) [CanaKit](https://www.canakit.com/raspberry-pi-5-8gb.html) [SparkFun](https://www.sparkfun.com/raspberry-pi-5-8gb.html?src=raspberrypi) |
| SBC      | UeeeKKoo        | ~$15     | [BezosMart](https://www.amazon.com/dp/B0DGTMXWHT) |
| SBC      | Official Fan    | $10      | [Adafruit](https://www.adafruit.com/product/5815) [PiShop.us](https://www.pishop.us/product/raspberry-pi-active-cooler) [CanaKit](https://www.canakit.com/raspberry-pi-5-active-cooler.html) [BezosMart](https://www.amazon.com/dp/B0CW164TCW) |
| SBC      | RTC Battery     | $5       | [Adafruit](https://www.adafruit.com/product/5817) [PiShop.us](https://www.pishop.us/product/rtc-battery-for-raspberry-pi-5/) [CanaKit](https://www.canakit.com/raspberry-pi-5-rtc-battery.html) |
| SBC      | 32GB SD Card | $7-$15       | [Adafruit](https://www.adafruit.com/product/6010) [PiShop.us](https://www.pishop.us/product/raspberry-pi-sd-card-32gb) [CanaKit](https://www.canakit.com/samsung-evo-plus-microsd-card-with-raspberry-pi-os.html) [BezosMart](https://www.amazon.com/dp/B07R8GVGN9/) |
| SBC      | Power Adapter   | $15      | [Adafruit](https://www.adafruit.com/product/5814) [PiShop.us](https://www.pishop.us/product/raspberry-pi-27w-usb-c-power-supply-black-us/) [CanaKit](https://www.canakit.com/official-raspberry-pi-5-power-supply-27w-usb-c.html) |

#### Custom Meshtastic and GPS board parts
| Category | Item            | Cost     | Source    |
|----------|-----------------|----------|-----------|
| HAT      | Proto HAT       | $4.95    | [Adafruit](https://www.adafruit.com/product/2310) |
| HAT      | GPS Module      | $29.95   | [Adafruit](https://www.adafruit.com/product/746) |
| LoRA     | RFM95W Breakout | $19.95   | [Adafruit](https://www.adafruit.com/product/3072) |
| HAT      | uFL SMT Connector x2 | $1.50 | [Adafruit](https://www.adafruit.com/product/1661) | 
| Antenna  | LoRa ant + adapter | $12 | [BezosMart](https://www.amazon.com/dp/B0D47HVCK7) |
| Antenna  | GPS Antenna     | $20      | [Adafruit](https://www.adafruit.com/product/960) |

#### Optional parts, depending on your use case

| Category | Item               | Cost     | Source    |
|----------|--------------------|----------|-----------|
| TNC      | DigiRig Mobile     | $40      | [DigiRig](https://digirig.net/product/digirig-mobile/) |
| TNC      | DigiRig Cable      | $30      | [DigiRig](https://digirig.net/product/yaesu-ft-8xx-cables) |
| Router   | GL.iNET GL-A1300   | $70      | [BezosMart](https://www.amazon.com/dp/B0B4ZSR2PX) |
| Power    | Charging Station   | $50      | [BezosMart](https://www.amazon.com/Anker-Charging-Station-Undetachable-Extension/dp/B0C5QY4BL2) |
| Power    | Anker USB-C Cables | $12      | [BezosMart](https://www.amazon.com/Anker-Charger-Charging-iPhone-MacBook/dp/B09LCJPZ1P) |

#### Alternative Options

- Replace RTC battery with holder and CR2032 battery that produces less waste when the battery dies [CR2032 Holder](https://www.amazon.com/dp/B0D3HBNRKQ) [CR2032 Battery](https://www.amazon.com/Energizer-Electronic-Specialty-Battery-2032BP4/dp/B00D8P5T0U) 
  - RTC battery is entirely optional, but it keeps the system clock running (accurate) while unplugged
- Use the Anker charger instead of the official power adapter reduces cables if you're using a lot of USB powered devices in your setup, including the recommended router
- Replace uFL connectors with [Edge SMA connectors](https://www.adafruit.com/product/1865)
  - Will also need to obtain SMA-M to SMA-F jumpers to connect the antennas to the outside of the case
- Other USB-based KISS TNCs should work

#### TBD

- An m.2 SSD HAT and 2230 drive can replace the SD card
  - Pros:  More robust, larger drive space
  - Cons:  Doesn't fit in many cases, costs more, requires additional configuration

### Better
TODO

- Pi 4, lower RAM

### Good
TODO

- Pi Zero
- USB Micro-B instead of USB-C