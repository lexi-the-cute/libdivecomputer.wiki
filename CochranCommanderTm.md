![Commander Tm](IMG_20170715_1900013.jpg)
![Commander Tm](IMG_20170630_2103517.jpg)
![Commander Tm](IMG_20170630_2104144.jpg)

## Cochran Commander TM Data Protocol ##

I'm not sure what to call the various models of Cochran Commander dive computers. This page describes the data protocol for what appears to be the first generation of Commander dive computers designed prior to 1995 and likely sold for a few years afterwards. This dive computer has a serial number that may be 4 digits or very low 5 digits. I call it the Commander TM because the model I have has "COMMANDER TM" painted on the outside.

### Overview ###

Communication can be done with the more modern USB-to-serial interface cables sold with EMC computers. The serial parameters are:

| Setting      | Value |
|--------------|-------|
| Baudrate     | 9600  |
| Bits         | 8     |
| Parity       | none  |
| Stop bits    | 1     |
| Flow control | none  |

### Heartbeat and Timing ###

Since there is no flow control we need to be very careful about timing before starting commands, between bytes of a multi-byte command and we need to poll the for received data regularly.

The heartbeat tells us that the DC is ready to receive a command. It is mandatory to wait for this on the first command but it seems subsequent commands, if done quickly, it's not needed.  To illicit a heartbeat send a 0x00 byte to the DC and wait up to a second for a reply.

### Commands ###

| Command | Bytes | Description |
|---------|-------|-------------|
| 0x05    | 6     | Read from memory, bytes 1-3 are the address, bytes 4-5 are the size to read, both in little-endian |
| 0x89    | 1     | Store state. This is done before reading some areas of memory in order to get current information like tissue pressures. |
| 0x96    | 1     | Read configuration page. |


### Important Blocks of Data ###

There are four important blocks of data: ID0, Config0, Logbook, and Profile. These can all be read using the 0x05 read command.

| Block   | Start   | Size  | Example Command | Description |
|---------|---------|-------|-----------------|-------------|
| ID0     | 0xFF9D  | 0x43  | 0x05 0x9D 0xFF 0x00 0x43 0x00 | Read the copyright and model information of the dive computer. |
| Config0 | 0xfb80  | 0x200 | 0x96 0x00 | Read the current settings and pointers to logbook and profile ringbuffers. |
| Logbook | 0x10000 | 0x2328 (9000 bytes) | 0x05 0x00 0x00 0x00 0x28 0x23 | Contains 100 log entries, each 90 bytes. |
| Profile | 0x12328 | 0xdcd8 (56536 bytes) | 0x05 0x28 0x23 0x01 0xff 0xff | Contains depth and temperature samples. |

#### ID0 Block ####

```
00000000  28 43 29 20 31 39 39 36  20 43 6f 70 79 72 69 67  |(C) 1996 Copyrig|
00000010  68 74 20 43 4f 43 48 52  41 4e 20 43 4f 4e 53 55  |ht COCHRAN CONSU|
00000020  4c 54 49 4e 47 2c 20 49  4e 43 2e 31 32 2f 30 36  |LTING, INC.12/06|
00000030  2f 39 36 20 20 30 37 3a  30 30 20 41 4d 0a 31 32  |/96  07:00 AM.12|
00000040  30 9e f2                                          |0..|
00000043
```

#### Config0 Block ####

```
00000000  80 80 80 80 80 80 80 80  80 80 80 80 80 80 80 80  |................|
*
000000e0  80 80 80 80 80 80 80 80  00 00 00 00 00 00 00 00  |................|
000000f0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000100  00 00 00 00 00 00 00 00  91 33 02 1c 17 26 00 00  |.........3...&..|
00000110  85 40 04 f8 1e 73 00 00  00 00 00 00 8f a5 80 2c  |.@...s.........,|
00000120  00 00 ff b7 dc c2 00 00  7c a5 00 00 07 5a 07 5c  |........|....Z.\|
00000130  33 6a 00 01 00 2f 00 00  00 02 01 66 00 00 00 3c  |3j.../.....f...<|
00000140  00 01 02 58 2c 3d 00 2f  00 03 00 0a 0c 35 00 00  |...X,=./.....5..|
00000150  00 13 00 00 10 86 00 00  2e d4 00 00 2a a6 00 00  |............*...|
00000160  e6 66 01 47 00 64 00 00  83 20 02 4c 50 4d 1e 04  |.f.G.d... .LPM..|
00000170  02 80 02 18 15 00 15 00  15 49 c3 08 18 00 00 e6  |.........I......|
00000180  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
```

| Variable      | Offset | Encoding | Description |
|---------------|--------|----------|-------------|
| dive_count    | 0x146  | 2 byte, BE | The number of dives recorded |
| last_log      | 0x158  | 4 byte, WORD BE | head pointer of the profile ringbuffer (0x123456 is stored as 34 56 12 34) |
| depth_alarm   | 0x17e  | 2 byte, BE | depth at which to sound an alarm |
| conservatism  | 0x16d  | 1 byte, / 255 | Conservativism percentage (e.g. 51 / 255 = 20%) |

#### Logbook Block ####

```
00000000  38 28 00 0f 2b 30 4d 37  2f 57 4b 3b 2a 2b 2c b3
00000010  60 bf 02 01 2d 00 00 00  34 00 04 5e 58 02 0a 00
00000020  5c 00 00 78 ef c7 ff b4  88 e7 c2 9e 74 6b 65 1f
00000030  00 10 02 f9 00 de 00 64  78 df 00 37 1d 10 00 45
00000040  00 a1 00 a1 49 c3 08 18  04 33 00 15 00 15 00 00
00000050  00 33 2f 3c 5b 5c 00 00  04 3c
```

| Variable              | Offset | Encoding                  | Description |
|-----------------------|--------|---------------------------|-------------|
| profile_begin         | 0x00   | 2 bytes, LE               | Pointer to start of profile data for this dive. Address is offset from 0x10000 |
| start_tissue_sat      | 0x03   | 12 bytes                  | Appears to be 12 compartments of tissue saturation at beginning of dive |
| timestamp             | 0x0f   | 4 bytes, LE, +694242000 = Unix time | Ticks since Jan 1, 1992 |
| dive_num              | 0x14   | 2 bytes, LE               | Dive number |
| sit                   | 0x18   | 2 bytes, LE               | Surface interval in minutes |
| voltage               | 0x1c   | 2 bytes, LE, /256 = Volts | Battery voltage  |
| end_tissue_sat        | 0x23   | 12 bytes                  | Appears to be 12 compartments of tissue saturation at end of dive |
| depth                 | 0x31   | 2 bytes, LE, /4 = feet    | Max depth |
| depth_avg             | 0x33   | 2 bytes, LE, /4 = feet    | Average depth |
| ndl_min/deco_omitted  | 0x35   | 2 bytes, LE, minutes      | Probably minimum NDL reached during dive, if deco was incurred, this is the minutes of deco omitted |
| deco_ceiling_missed   | 0x36   | 1 byte, LE, /2 = feet     | Probably the max depth of ceiling when dive ended |
| deco_ceiling_max      | 0x37   | 1 byte, LE, /2 = feet     | Probably the max ceiling depth |
| profile_interval      | 0x48   | 1 byte                    | Seconds between samples |
| o2_percent_mix_1      | 0x4a   | 2 bytes, LE, /256 = %     | Percentage of O2 in mix 1 |
| o2_percent_mix_2      | 0x4c   | 2 bytes, LE, /256 = %     | Percentage of o2 in mix 2 |
| temperature_average   | 0x51   | 1 byte, F                 | Average temperature |
| temperature_min       | 0x52   | 1 byte, F                 | Minimum temperature, Fahrenheit |
| temperature_start     | 0x53   | 1 byte, F                 | Temperature at start of dive (surface temp) |

#### Profile Block ####

```
00012838                           79 0c 04 02 02 40 91 03  |        y....@..|
00012840  03 02 03 04 04 04 01 91  04 03 04 03 04 02 06 91  |................|
00012850  04 04 04 04 91 03 02 91  02 04 02 06 91 03 04 05  |................|
00012860  91 03 91 04 02 91 07 04  06 02 02 91 03 04 91 04  |................|
00012870  04 91 03 06 91 03 05 04  91 04 05 ce 04 03 c5 ab  |................|
00012880  04 91 02 03 03 91 02 40  ab 91 04 07 08 91 04 ab  |.......@........|
00012890  06 ab 0d 03 03 c4 91 01  40 40 02 42 46 91 40 02  |........@@.BF.@.|
000128a0  40 91 40 40 40 40 40 91  44 44 04 04 40 40 ab 91  |@.@@@@@.DD..@@..|
000128b0  44 81 42 40 91 42 44 40  43 41 41 91 01 40 02 02  |D.B@.BD@CAA..@..|
000128c0  43 03 40 40 44 46 43 91  42 40 44 40 43 41 43 02  |C.@@DFC.B@D@CAC.|
000128d0  46 44 91 42 81 42 40 40  91 08 81 06 01 41 91 46  |FD.B.B@@.....A.F|
000128e0  40 81 42 40 91 02 81 40  41 41 43 91 01 81 40 91  |@.B@...@AAC...@.|
000128f0  40 40 40 40 42 45 40 01  40 41 42 81 41 91 01 41  |@@@@BE@.@AB.A..A|
00012900  41 02 40 01 40 41 42 44  40 40 40 03 01 07 04 44  |A.@.@ABD@@@....D|
00012910  40 04 91 04 40 81 40 01  41 40 40 44 40 03 91 04  |@...@.@.A@@D@...|
00012920  04 02 02 40 81 43 91 42  42 03 40 40 44 40 40 44  |...@.C.BB.@@D@@D|
00012930  43 44 43 41 40 43 40 44  44 44 44 45 42 91 44 81  |CDCA@C@DDDDEB.D.|
00012940  43 42 42 42 43 ab 43 ad  47 41 43 44 41 45 42 01  |CBBBC.C.GACDAEB.|
```
The first two bytes seem like starting points, I expect the first byte is temperature and the second byte is starting depth.

The next bytes are depth samples with temperature changes and events intermixed.

A depth byte never has bit 0x80 set and bit 0x40 indicates negative (ascent). The value located in the 0x1f bites is the change of depth in 1/4 foot increments.

A non-depth byte can be recognized because the 0x80 bit is set. If none of bits 0x60 are set the byte is a temperature change. Bit 0x10 indicates a negative value. The value in the last 4 bits is the temperature change in 1/2 degrees Fahrenheit.

If at least one of bits 0x60 are set then the byte is an event code. Examples of event codes are:

| Code | Description |
|------|-------------|
| 0xab | Decompression ceiling lower by 10 feet. |
| 0xad | Decompression ceiling higher by 10 feet. |
| 0xc4 | Depth exceeds warning threshold. |
| 0xc5 | Entered decompression mode. |
| 0xce | Non-decompression warning. NDL is 2 minutes or less. |
| 0xd6 | Depth is less than ceiling. |
| 0xd8 | End decompression mode. |

### Settings ###

Timestamp is apparent at 0xfd24 in the memory dump and a second counter exists at 0xfd28 that lags by a 7 hours or so. I'm not sure if I can set the date/time by writing to that location. With Commander II a write to 0xfdce with broken down time sets the user time. On that series the logs are stamped with broken down time and with an internal timestamp.
