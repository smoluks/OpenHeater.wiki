You need to make main and power PCB (and optional remote). All PCB source in DipTrace format, you can send to production AS IS to [Resonit](https://www.rezonit.ru/). For china factory like [JLCPCB](https://jlcpcb.com/) you need to convert it to  [gerber format](https://www.rezonit.ru/directory/v-pomoshch-konstruktoru/instrukcii-po-eksportu-gerber-dannyh/eksport-iz-diptrace-i-programm-sverleniya/).

### Main PCB:
![Main](https://github.com/smoluks/OpenHeater/blob/master/Docs/Schemas/Main.png)

### Power:
![Power](https://github.com/smoluks/OpenHeater/blob/master/Docs/Schemas/Power.png)

### Remote
There is a UART interface with parameters 9600, parity ODD, stop bit 1 and 3.3v power. 
You may connect configured HC05 or ESP8266 module.

Protocol is modbus, default device address 1.