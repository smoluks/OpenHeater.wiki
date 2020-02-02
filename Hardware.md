You need to make main and power PCB (and optional remote). All PCB source in DipTrace format, you can send to production as is to [Resonit](https://www.rezonit.ru/). For china factory like [JLCPCB](https://jlcpcb.com/) you need to convert it to  [gerber format](https://www.rezonit.ru/directory/v-pomoshch-konstruktoru/instrukcii-po-eksportu-gerber-dannyh/eksport-iz-diptrace-i-programm-sverleniya/). For homemade there is _LUT version with all holes 0.4mm.

### Main PCB:
![Main](https://github.com/smoluks/OpenHeater/blob/master/Docs/Schemas/Main.png)

### Power:
![Power](https://github.com/smoluks/OpenHeater/blob/master/Docs/Schemas/Power.png)

### Remote BT
Use HC-05 module configured to 9600 ODD

### Remote WIFI
Use any ESP8266 module with Modbus TCP-RTU bridge firmware
PCB for ESP12:
![Remote_WIFI](https://github.com/smoluks/OpenHeater/blob/master/Docs/Schemas/Remote_WIFI.png)