# AIRDOS data format
This description of data format is only for Aragats deployment.

Example of output:
```
1593039608.86,$CANDY3,41721,470705,7932,10637,1330,140,31,6,1,0,0,0,0,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,25825,2,255
```
### $CANDY - dosimeter data

`<Unix Tomestamp>, $CANDY3, <measurement No.> , <uptime>,  <1st ch.>, <2nd ch.>, <3rd ch.>,..., <filter suppressions>, <flux>, <position of the 1st channel>` 

There is a message with measured data.  

Value | Range | type |Note
--- | --- | --- | ---
Unix Timestamp | 13 B | [Unix Time](https://en.wikipedia.org/wiki/Unix_time) | UTC
$CANDY3 | 7 B | [Char](https://github.com/ODZ-UJF-AV-CR/SPACEDOS01/wiki/Char) | Header
measurement No. | 0..65535 | Dec | Sequential number
uptime | 0..4294967295 | Dec | Time in seconds from power-on
Noise ch. | 0..65535 | Dec | Number of events
Noise ch. | 0..65535 | Dec | Number of events
Noise ch. | 0..65535 | Dec | Number of events
Noise ch. | 0..65535 | Dec | Number of events
Noise ch. | 0..65535 | Dec | Number of events
Noise ch. | 0..65535 | Dec | Number of events
1st ch. | 0..65535 | Dec | Number of events in the 1st ch. <br /> (1st ch. if <position of the 1st channel> == 255)
2nd ch. | 0..65535 |  Dec | Number of events in the 2nd ch. <br /> (1st ch. if <position of the 1st channel> == 254) <br /> (2nd ch. if <position of the 1st channel> == 255)
... | ... |
256th ch. | 0..65535 |  Dec | Number of events in 256th ch.
filter suppressions | 0..65535 | Dec | Number of ussage of digital filter for double peak suppression
flux | 0..65535 | Dec | Flux calculated for channels above noise
position of the 1st channel | 0..511 | Dec | Offset of ADC

Deposited energy in the 1st channel is 200 keV +- 40 keV. Channel width is 38 keV +- 3 keV.