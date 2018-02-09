# Cochran Interdive Events #

In the sample block prior to the first dive, between dives and after the last dive are events called Interdive events. These events describe significant events that have occurred above the surface. These are not generally interesting to the average diver but they need to be understood to a limited degree in order to understand the sample data structure.

Interdive events have a different format than sample data and dive events. Interdive events are much larger and the first byte does not have bit 0x80 set, like dive events. We know these are events because they are pointed to by the pre-dive pointer in the dive log and occur after the dive-end pointer in the dive log.

Corrupt dives sometimes occur on the Cochran, a low battery can cause a corrupt dive. With a corrupt dive the end-dive log has useless data (all 0xFF). The sample data may still be there and it may help to know how to detect the end of interdive events. If you don't have a pointer to use to determin the end of interdive samples, you can look for 0x40 which is always the first depth sample. Or you can look for a 0xE3 or 0xF3 which are events that begin open circuit dives on computers that support CCR diving.

## Gemini Interdive Event Size ##

It appears that Gemini Interdive events are the same as Commander Interdive events.

| Event | Size | Description | Event specific data |
|-------|------|-------------|---------------------|
|   0   | 17 bytes | Unit intialize |
|   1   | 21 bytes | Altitude change | Bytes 0-1 altitide in Kft (LE), divide by 1024, Bytes 2-3 previous alt, Bytes 4-5 max alt |
|   2   | 18 bytes | Unit turned on |
|   3   | 17 bytes | Unit acquired (transmitter?) |
|   6   | 19 bytes | Low PBatt alarm on  (presume wrist unit) |
|   7   | 19 bytes | Low PBatt alarm off (presume wrist unit) |
|   8   | 19 bytes | Low SBatt alarm on  (presume transmitter) |
|   9   | 19 bytes | Low SBatt alarm off (presume transmitter) |
|  10   | 19 bytes | Bad PBatt alarm on |
|  11   |          | Presumed Bad PBatt alarm off |
|  12   | 19 bytes | Bad SBatt alarm on |
|  13   | 19 bytes | Bad SBatt alarm off |
|  14   | 19 bytes | Sensor failure |

### Interdive Event Structure ###

Gemini Events have a common structure. The first 15 bytes share the same format.

Example: 00 6b 59 0f 1c 34 3b 01 0a 06 0c 2c 03 25 03 4c 01

| Bytes | Example data | Description |
|-------|--------------|-------------|
|   1   | 00           | Event code |
|   4   | 6b 59 0f 1c  | Time stamp (internal clock) in little endian format. In this case it's 470767979 seconds. |
|   6   | 34 3b 01 0a 06 0c | Display time (i.e. set by user) in MIN SEC DAY HOUR YEAR MON format. In this case 10:52:59 01 Dec 2006. |
|   2   | 2c 03        | PBatt (Wrist Unit?) Battery voltage in LE format, divide by 256. In this case it's 3.171875 volts. |
|   2   | 25 03        | SBatt (Transmitter) Battery voltage in LE format |
|   2+  | 4c 01 ...    | Event specific bytes. |


## Commander Interdive Event Sizes ##

| Event | Size |
|-------|------|
|   0   | 17 bytes |
|   1   | 21 bytes |
|   2   | 18 bytes |
|   3   | 17 bytes |
|   6   | 19 bytes |
|   7   | 19 bytes |
|   8   | 19 bytes |
|   9   | 19 bytes |
|  10   | 19 bytes |
|  11   | 21 bytes |
|  12   | 19 bytes |
|  13   | 19 bytes |
|  14   | 19 bytes |
|  16   | 21 bytes |

## EMC Interdive Event Sizes ##

| Event | Size |
|-------|------|
|   0   | 19 bytes |
|   1   | 23 bytes |
|   2   | 20 bytes |
|   3   | 19 bytes |
|   6   | 21 bytes |
|   7   | 21 bytes |
|  10   | 21 bytes |
|  11   | 21 bytes |
|  15   | 19 bytes |
|  16   | 21 bytes |
