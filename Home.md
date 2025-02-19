<This board is under development> Welcome to the esp32multiboard wiki!

Using ESP32C3 module with following ports and features;

* 4 temp measurement ports to connect DS18B20 one wire temp sensors
* 1 Analog port
* +5V input port
* +3.3V output port
* Serial uart port
* SPI port
* I2C port
* 1 port with MosFET driver to drive higher loads.
* 2 Oscilloscop ports - compatible with [Bojan Jurcas's ESP 32 SW](https://www.hackster.io/news/bojan-jurca-s-esp32-oscilloscope-turns-low-cost-microcontroller-boards-into-web-connected-tools-74b3cdf95839)

* All ports can of course be configured as general IO ports if needed.

HW adapted to +12 volt CH0 and +5V CH1 inputs but can easily be adapted by changing resistor for the voltage divider
Python scripts for reading clients and storing measurement for long period mesurements to an InfluxDB for analysis.

Can easily be used with Homeassistant, Arduino studio, Espressif development environment etc.


![03082494624b64f4fb23441bcbf1d849d47c78e862422](https://github.com/user-attachments/assets/e1cf30d5-2140-4758-a9f6-29ea05e32af1)


Multiboard equiped with 4 DS18b20 for temp measurements
![m2](https://github.com/user-attachments/assets/08c36ff9-1e6b-43fc-ab2e-3b1ee0a08456)

Homeassistant view
<img width="406" alt="image" src="https://github.com/user-attachments/assets/e8939616-acbc-4b30-877e-c4d929ab73a3" />
