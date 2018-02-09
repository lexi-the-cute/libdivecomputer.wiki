![Commander](IMG_20170715_1859410.jpg)

# Cochran Commander Data Protocol #

The Cochran Commander data protocol provides several commands to access data from the dive computer. There are also commands to make configuration changes to the dive computer. The dive computer can be completely configured via serial interface.

The protocol involves sending a command and reading a response. There is no fixed block size. The software communicating with the dive computer must know how much data to read, there is no framing data that describes the size or provides checksum information. Although most response sizes are fixed the logbook and sample data are variable in size based on how many dives and dive samples are recorded on the dive computer.

## ID Block 0 ##

```
Size: 67 bytes
Command: 0x05, 0x9D, 0xFF, 0x00, 0x43, 0x00
```

Result:
```
00000000  e1 00 52 00 80 3f 3f e0  e0 e0 e0 00 ff 00 ff 84  |..R..??.........|
00000010  00 ff 9a 18 1d 78 11 b8  73 ff ec 57 ea ff ff 40  |.....x..s..W...@|
00000020  00 00 ff c7 f1 ff ff b7  7f 7f ff 00 c8 00 00 00  |................|
00000030  ff ff fc ff ff ff ff 00  1f 00 f0 f0 00 78 ff c7  |.............x..|
00000040  f7 10 f1                                          |...|
```

It's not clear what information this block contains.

## ID Block 1 ##

```
Size: 67 bytes
Command: 0x05, 0xBD, 0x7F, 0x00, 0x43, 0x00
```

Result:
```
00000000  28 43 29 20 32 30 30 31  20 43 6f 70 79 72 69 67  |(C) 2001 Copyrig|
00000010  68 74 20 43 4f 43 48 52  41 4e 20 43 4f 4e 53 55  |ht COCHRAN CONSU|
00000020  4c 54 49 4e 47 2c 20 49  4e 43 2e 30 39 2f 32 34  |LTING, INC.09/24|
00000030  2f 30 31 20 20 30 34 3a  30 31 20 41 4d 11 32 32  |/01  04:01 AM.22|
00000040  31 32 02                                          |12.|
```

This data holds the Cochran copyright, a date, presumably of the firmware, and a model code indicating the model and features enabled on the dive computer.

## Config Blocks ##

There are four configuration blocks for the Commander.

```
Size: 512 bytes
Commands: 0x96, 0x00
          0x96, 0x01
          0x96, 0x02
          0x96, 0x03
```

Result:
```
config0:
00000000  03 db 14 5a 05 6d 1c 42  8b 59 00 4f 00 0c 00 d0  |...Z.m.B.Y.O....|
00000010  fc 00 80 00 fd fd 01 47  82 ee 02 18 01 99 0a 05  |.......G........|
00000020  00 3e 00 43 ff ff ff ff  ff ff ff ff ff ff ff ff  |.>.C............|
00000030  ff ff ff ff ff 10 00 80  1c 1c 00 1a 00 00 9f e7  |................|
00000040  00 0c 04 50 00 00 01 58  05 bf 00 11 00 02 00 97  |...P...X........|
00000050  30 00 00 00 02 40 01 28  02 00 01 28 5a 00 00 40  |0....@.(...(Z..@|
00000060  00 70 00 48 00 57 01 51  02 3f 00 01 66 64 00 09  |.p.H.W.Q.?..fd..|
00000070  66 1a 00 09 58 00 00 01  00 80 7f ff 33 1a 00 b3  |f...X.......3...|
00000080  00 b3 00 00 02 58 15 00  15 00 04 44 04 b0 00 35  |.....X.....D...5|
00000090  01 66 00 82 00 00 3c 01  32 32 04 14 b9 cb 80 d8  |.f....<.22......|
000000a0  2c 40 00 00 10 31 10 35  00 00 12 34 00 00 07 ba  |,@...1.5........|
000000b0  00 00 00 1a 00 b3 00 b3  00 00 02 58 15 00 15 00  |...........X....|
000000c0  04 44 04 b0 00 35 01 66  00 82 00 00 3c 01 32 32  |.D...5.f....<.22|
000000d0  04 0a b9 cb 80 d8 0c 40  00 00 00 88 00 00 00 7a  |.......@.......z|
000000e0  00 00 00 6d 00 00 00 63  00 00 00 56 00 00 00 49  |...m...c...V...I|
000000f0  00 00 00 3f 00 00 00 34  00 00 00 2b 00 00 00 27  |...?...4...+...'|
00000100  00 00 00 23 00 00 00 21  00 00 00 20 80 00 00 20  |...#...!... ... |
00000110  00 00 00 1f 00 00 00 1e  00 00 00 03 9b 53 00 05  |.............S..|
00000120  1e ea 00 07 45 35 00 0a  52 80 00 0e a7 c2 00 14  |....E5..R.......|
00000130  ce a9 00 1d 8a ab 00 29  f1 4d 00 3b 8c 92 00 54  |.......).M.;...T|
00000140  8b e3 00 78 09 7d 00 aa  6d 03 00 f1 f7 75 01 57  |...x.}..m....u.W|
00000150  89 e2 01 e7 bf 86 02 b4  7e 54 ff ff ff ff ff ff  |........~T......|
00000160  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
*
00000200
```

In the above you can see the following data

| Byte range  | Bytes | Encoding | Description |
|-------------|-------|----------|-------------|
| 0x46 - 0x47 |  2 | BE | Number of dives (0x158 = 344) |
| 0x6c - 0x6f |  4 | BE (swapped words) | Pointer to end of current write in this memory block (e.g. 0x00096664). This may not be the same as the next value because of inter-dive events. |
| 0x70 - 0x73 |  4 | BE (swapped words) | Pointer to end of dive samples (e.g. 0x0009661a). This points to the next writable location, the ringbuffer head. |
| 0x78 - 0xa1 | 42 |    | Dive computer settings (matches 2 byte words in [[Configuration Commands|CochranConfigurationCommands]]) |
| 0xaa - 0xad |  4 | BE (swapped words) | Serial number (0x00001234 = (K)004660 |

config1:
```
00000000  69 61 09 00 50 d0 00 00  00 00 00 00 00 00 00 00  |ia..P...........|
00000010  3a 01 39 00 3a 01 3a 01  a7 43 3a 01 4d 0a 01 00  |:.9.:.:..C:.M...|
00000020  01 00 00 00 0d 3a 14 00  4a 00 37 00 57 02 00 00  |.....:..J.7.W...|
00000030  00 00 00 00 00 00 22 00  13 00 3e 04 cc 0d 01 00  |......"...>.....|
00000040  1a 00 4b 00 0d 3a 0d 3a  0d 3a 0d 3a 0d 3a 0d 3a  |..K..:.:.:.:.:.:|
00000050  0d 3a 00 15 00 15 00 15  00 15 0d 3a 0d 3a 0d 3a  |.:.........:.:.:|
00000060  00 00 00 00 0e 15 a0 3a  5d 5f 3a 3a 00 01 01 3c  |.......:]_::...<|
00000070  1e 21 24 25 27 2a 2c 2e  2f 29 24 1d 0a 07 05 04  |.!$%'*,./)$.....|
(redacted owner information coded in ascii)
```

In the above you can see the following data

| Byte range    | Bytes | Encoding | Description |
|---------------|-------|----------|-------------|
| 0x00 - 0x03   |    4  | LE       | Pointer to the start of last pre-dive samples. This value is used to populate new dive logs pre-dive-sample pointer. |
| 0x80 - 0x9d   |   30  | ASCII    | Name of owner |
| 0x9e - 0xd9   |       | ASCII    | Street address (probably two fields of 30 chars) |
| 0xda - 0xf7   |   30  | ASCII    | City |
| 0xf8 - 0x115  |   30  | ASCII    | Province, Country (comma is part of the data) |
| 0x116 - 0x124 |   15  | ASCII    | Postal code |
| 0x125 - 0x133 |   15  | ASCII    | Phone number |
| 0x134 - 0x142 |   15  | ASCII    | Phone number |

Config blocks 2 and 3 contain all 0xff.

## Miscellaneous Block ##

```
Size: 1500 bytes
Command: 0x89, 0x05, 0xCA, 0xFD, 0x00, 0xDC, 0x05
```

It's not clear what information is stored here.

## Logbook Block ##

```
Size: 256 bytes x dive_count
Command: 0x15, (3 byte address, LE), (3 byte size, LE), 0x15
```

Result:
```
(snip)
00000500  04 39 14 09 04 03 b2 87  02 00 1e 27 fa 16 20 24  |.9.........'.. $|
00000510  fa 16 1c 35 03 00 40 50  00 02 00 00 00 00 a0 87  |...5..@P........|
00000520  02 00 cb b9 d8 80 d4 02  2c 01 2c 01 98 59 2c 01  |........,.,..Y,.|
00000530  2c 01 40 00 2c 01 a4 03  1b 00 13 00 01 00 01 00  |,.@.,...........|
00000540  5c 2c 5c 2c 2e 00 05 00  58 00 a6 12 5c 2c 5c 2c  |\,\,....X...\,\,|
00000550  b0 04 b3 00 b3 00 00 00  58 02 00 15 35 00 66 01  |........X...5.f.|
00000560  40 2c 5c 2c 5c 2c 82 00  08 00 33 1a 01 00 02 2c  |@,\,\,....3....,|
00000570  00 00 00 00 06 13 27 3f  54 5a 58 4d 3e 30 25 1c  |......'?TZXM>0%.|
00000580  dc 9b 02 00 50 d0 00 02  00 00 00 00 00 00 00 00  |....P...........|
00000590  2c 01 38 00 2c 01 2c 01  02 51 2c 01 dc 00 01 00  |,.8.,.,..Q,.....|
000005a0  01 00 00 00 5c 2c 2a 00  f6 00 b6 00 11 00 21 00  |....\,*.......!.|
000005b0  00 00 00 00 00 00 30 00  2a 00 0b 01 59 19 06 00  |......0.*...Y...|
000005c0  00 00 80 00 5c 2c 5c 2c  5c 2c 5c 2c 5c 2c 5c 2c  |....\,\,\,\,\,\,|
000005d0  5c 2c 00 15 00 15 00 15  00 15 5c 2c 5c 2c 5c 2c  |\,........\,\,\,|
000005e0  00 00 0e 01 0e 27 ac 2c  78 8b 2c 2c 00 01 01 3c  |.....'.,x.,,...<|
000005f0  2f 42 58 6d 84 99 a8 ba  c9 c0 b2 98 78 5c 47 36  |/BXm........x\G6|
(snip)
```

The Commander stores 256 bytes of data for each logged dive as summary dive information. This block is really two parts, the first half is written when the dive starts and contains information known at the time like start time, a pointer to the start of inter-dive events (events that occurred between the previous dive and this one), a pointer to the start of dive samples, altitude, water type, temperature, and the current configuration values set. The second half is written at the dive's end and contains summary information about the dive itself. It contains the run time, a pointer to the end of samples, maximum depth, average depth, minimum temperature, etc.

We need to use several pieces of information to formulate a command to read the logbook data. First we need to know the memory address at which the log starts, so far it's always 0x00000000. The next piece of information is the number of logged dives stored on the computer, this is found in the '''config0''' block.

To calculate the size of the read multiply the number of logged dives by 256 bytes.

In the above example you can extract the date from the first 6 bytes (min, sec, day, hour, year, month) or March, 20, 2004 09:04:57. This is followed by the start dive pointer (0x000287b2). The pre-dive pointer is at 0x51E, or 0x000287a0. You can also see the two byte starting depth (needed when processing samples) at 0x538 (0x001b, or 27 decimal, feet is 27/4 = 6.75).

See [[Cochran Commander Log Format|CochranCommanderLogFormat]] for more detail.


## Sample Block ##

```
Size: (obtained from sample pointers in dive log)
Command: 0x15, (3 byte address, LE), (3 byte size, LE), 0x05
```

Result:
```
00000000  06 13 02 b8 0d 0d 02 16  0d 06 0c ff 01 34 01 74  |.............4.t|
00000010  02 01 00 07 14 02 b8 0d  0d 03 16 0d 06 0c 2d 02  |..............-.|
00000020  34 01 74 02 01 00 e3 f3  40 0d 40 81 01 12 40 80  |4.t.....@.@...@.|
00000030  41 14 40 80 41 88 01 80  40 08 40 80 40 03 40 80  |A.@.A...@.@.@.@.|
00000040  40 00 40 80 03 0d 04 80  40 1b 03 80 43 25 40 7f  |@.@.....@...C%@.|
00000050  01 04 41 7f 40 05 44 7f  43 92 40 7f 44 99 41 7f  |..A.@.D.C.@.D.A.|
...
000016f0  02 77 01 1b 40 77 47 99  40 77 07 96 44 77 43 91  |.w..@wG.@w..DwC.|
00001700  46 77 44 9b 44 77 c1 44  ab 40 77 43 ab 40 77 e1  |FwD.Dw.D.@wC.@w.|
00001710  c0 40 80 41 77 46 80 04  77 40 80 41 77 41 80 42  |.@.AwF..w@.AwA.B|
00001720  77 40 80 40 77 40 80 40  77 42 80 02 77 42 80 02  |w@.@w@.@wB..wB..|
00001730  77 03 80 43 77 40 80 01  77 41 80 05 77 01 80 44  |w..Cw@..wA..w..D|
00001740  77 43 80 41 77 40 80 01  77 01 80 42 77 40 80 40  |wC.Aw@..w..Bw@.@|
00001750  77 40 80 40 77 40 80 40  77 40 80 40 77 40 80 40  |w@.@w@.@w@.@w@.@|
```

Samples are recorded every second of the dive and continue during the off-gassing period. Intermixed within samples are dive events, e.g. alarms, deco events, gas changes, etc. Each sample is two bytes in size.

You can see in the above example that there are two inter-dive events, event 06 at byte 0 and event 07 at byte 0x13. The dive samples begin at byte 0x26 where you can see events E3 and F3 followed by 0x40, the first depth sample which decodes to -0. The first ascent rate sample 0x0D follows and indicates a 14ft descent rate. The first temp sample is at byte 0x2B, 0x81 (129 decimal) decodes to 129/2 + 20 = 84.5F. Also in the example you can see the dive end with events e1 and c0 at byte 0x170F. It's not safe to rely on this event to indicate the end of dive. It means a surface event but the dive could continue with a submerge. It's safest to rely on the end-dive pointer in the log.

### Sample Overview ###

The sample block contains all the sample data for logged dives. The dive computer has more capacity for logs than dive samples so on dive computers with lots of dives you may find that earlier dives don't have sample data. In order to use the sample data you first need the pointers contained in the logbook. Each log entry points to the pre-dive start of samples, the start of dive samples and the end of dive samples. These pointers are relative to the dive computer's memory. So a pointer that points to 0x20000 actually points to the first byte of the sample block.

A look at the raw data will show two distinct types of logs per dive. The pre-dive sample pointer points to events that occurred between this and the last dive. This is followed by dive samples.

| Data         | Description |
|--------------|-------------|
| 0x10........ | Pre-dive event, pointed to by pre-dive sample pointer in log |
| 0x02........ | Pre dive event |
| ...          | ... |
| 0x40 0x??    | Start of sample data, second '0', pointed to be start dive sample pointer in log |
| ...          | ... |

#### Inter-Dive (a.k.a Pre-Dive) Events ####

Before the first dive, between dives and after the last dive are inter-dive events. Cochran lists the various events in the menu but they include power-on, altitude change, temperature change, and configuration change events. These are multiple bytes (up to 20 bytes) because they contain a 6 byte time stamp (YMDhms bytes) and other data to describe the event.

Read [[Cochran Inter-Dive Events|CochranInterdiveEvents]] for more information.

### Dive Samples ###

The Commander records three pieces of information: change in depth, ascent rate and temperature. Depth is sampled every second and is stored in the first byte of the sample. Ascent rate is sampled in the first sample and every other second after and is recorded in the second byte. Temperature is sampled in the second sample and every other second after that.

| Seconds | Byte 1 | Byte 2 |
|---------|--------|--------|
|   0     | Depth  | Ascent rate |
|   1     | Depth  | Temperature |
|   2     | Depth  | Ascent rate |
|   3     | Depth  | Temperature |
|  ...    |  ...   | ... |

#### Depth Change Byte ####

| Bit | Description |
|-----|-------------|
|  7  | Flag indicating this byte is a dive event |
|  6  | Flag indicating this depth sample is negative (i.e. ascending) |
| 0-5 | Depth change in 1/4 ft increments |

Sample code:

```
if (sample[1] & 0x80) {
    event_size = process_dive_event(sample);
    sample += event_size; // Advance past event.
} else {
    // depth_feet starts at the start depth defined in the log
    depth_feet += (float) (sample[0] & 0x3F) / 4 * (sample[0] & 0x40 ? -1 : 1);
```

#### Ascent Rate Byte ####

| Bit | Description |
|-----|-------------|
|  7  | Flag indicating this ascent rate is negative (i.e. ascending) |
| 0-6 | Ascent rate in feet |

Sample code:

```
    if (time_seconds % 2 == 0)
        ascent_rate = (sample[1] & 0x7f) / 4 * (sample[1] & 0x80 ? 1 : -1);
```


#### Temperature Byte ####

| Bit | Description |
|-----|-------------|
| 0-7 | Temperature in 1/2 degrees F above 20 F |

Sample code:

```
    if (time_seconds % 2 == 1)
        temperature = (float) sample[1] / 2 + 20;

    sample += 2; // Advance to next sample
}
```

#### Dive Events ####

Most dive events are a single byte and indicate events like warnings (ascent rate, depth, battery, NDL, etc.) A few dive events have additional data bytes that describe the event more thoroughly, one example is a deco event where the deepest stop time and total stop time is encoded in four bytes that follow.

See [[Cochran Dive Events|CochranDiveEvents]] for more information on dive events.
