# AIRDOS data format
This description of data format is for format version G2.

Example of output:
```
$AIRDOS,G2,d2d1e0d,1290c00806a20090f457a000a00000f0
$CANDY,499,5743,99,18149,3270,17,6,6,3,0,1,0,0,1,0,2,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,24445,20,255
$GPVTG,18.58,T,,M,485.858,N,899.809,K,A*0C
$GPGGA,153859.00,5721.19196,N,01655.45164,E,1,05,3.68,11520.5,M,30.0,M,,*54
$GPGSA,A,3,23,09,19,17,01,,,,,,,,4.57,3.68,2.71*0A
$GPGSV,2,1,08,01,19,161,16,06,,,41,09,32,224,42,14,08,054,19*47
$GPGSV,2,2,08,17,23,251,41,19,29,267,43,23,67,198,34,31,28,049,23*71
$GPGLL,5721.19196,N,01655.45164,E,153859.00,A,A*68
$GPRMC,153900.00,A,5721.31916,N,01655.52972,E,486.373,18.62,010919,,,A*51
$GPVTG,18.62,T,,M,486.373,N,900.763,K,A*06
$GPGGA,153900.00,5721.31916,N,01655.52972,E,1,05,3.68,11523.3,M,30.0,M,,*5F
$GPGSA,A,3,23,09,19,17,01,,,,,,,,4.57,3.68,2.71*0A
$TIME,5759
```
### $AIRDOS - power-on initial message

`$AIRDOS,<data format version>,<git hash>,<s.n.>`

There is a message with initial protocol information. 

Value | Length | Type |Note
--- | --- | --- | ---
$AIRDOS | 7 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
data format version |  1 - 10 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Version of data format
git hash | 4 B | [Hex](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Hex) | Git hash tag of source file
s.n. | 16 B | [Hex](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Hex) | Serial number of this specific piece of hardware

### $CANDY - dosimeter data

`$CANDY, <measurement No.> , <uptime>,  <1-st ch.>, <2-nd ch.>, <3-rd ch.>,..., <filter suppressions>, <flux>, <position of the 1-st channel>` 

There is a message with measured data.  

Value | Range | type |Note
--- | --- | --- | ---
$CANDY | 6 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
measurement No. | 0..65535 | Dec | Sequential number
uptime | 0..4294967295 | Dec | Time in seconds from power-on
1-st ch. | 0..65535 | Dec | Number of events in 1-st ch.
2-nd ch. | 0..65535 |  Dec |Number of events in 2-nd ch.
... | ... |
256-th ch. | 0..65535 |  Dec |Number of events in 256-th ch.
filter suppressions | 0..65535 | Dec | Number of ussage of digital filter for double peak suppression
flux | 0..65535 | Dec | Flux calculated for channels above noise
position of the 1-st channel | 0..511 | Dec | Offset of ADC

### $GPRMC, $GPGGA, $GPVTG,... - NMEA messages

Please see [NMEA documentation](http://aprs.gids.nl/nmea/).

### $TIME - time from power-on 

`$TIME,<seconds>`

There is a message with run time in seconds for purpose of time synchronisation with real time obtained from NMEA messages. 

Value | Length | Type |Note
--- | --- | --- | ---
$TIME | 5 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
seconds | 0..4294967295 | Dec | time in seconds from power-on

