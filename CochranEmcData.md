![EMC](IMG_20170715_1900313.jpg)

# Cochran EMC Data Protocol #

The Cochran EMC data protocol provides several commands to access data from the dive computer. There are also commands to make configuration changes to the dive computer. The dive computer can be completely configured via serial interface.

The protocol involves sending a command and reading a response. There is no fixed block size. The software communicating with the dive computer must know how much data to read, there is no framing data that describes the size or provides checksum information. Although most response sizes are fixed the logbook and sample data are variable in size based on how many dives and dive samples are recorded on the dive computer.

## ID Block 0 ##

```
Size: 67 bytes
Command: 0x05, 0x9D, 0xFF, 0x00, 0x43, 0x00
```

Result:
```
00000000  28 43 29 20 32 30 30 37  20 43 6f 70 79 72 69 67  |(C) 2007 Copyrig|
00000010  68 74 20 43 4f 43 48 52  41 4e 20 43 4f 4e 53 55  |ht COCHRAN CONSU|
00000020  4c 54 49 4e 47 2c 20 49  4e 43 2e 30 38 2f 31 36  |LTING, INC.08/16|
00000030  2f 30 37 20 20 31 31 3a  30 30 20 41 4d 32 33 31  |/07  11:00 AM231|
00000040  35 a3 71                                          |5.q|
                                      |...|
```

This data holds the Cochran copyright, a date, presumably of the firmware, and a model code indicating the model and features enabled on the dive computer. Note that the '3' at 0x3E seems to indicate the version of log and sample data to expect, '3' means CommanderIII format which has 512 byte logs and three byte samples.

## Config Blocks ##

```
Size: 512 bytes
Commands: 0x96, 0x00
          0x96, 0x01
```

Result:
```
config0:
00000000  7c f5 86 3b ad f3 fb 47  e9 8b 2f 00 5c 00 35 00  ||..;...G../.\.5.|
00000010  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000020  ff ff ff ff ff ff ff ff  ff ff ff ff 00 00 ff ff  |................|
00000030  ff ff ff ff ff ff 00 00  00 80 fb fb aa 01 aa 05  |................|
00000040  80 02 33 02 23 23 ff ff  ff ff ff ff ff ff ff ff  |..3.##..........|
00000050  ff ff ff ff ff ff ff ff  ff ff ff ff 7b 04 03 06  |............{...|
00000060  1e 06 ff ff ff ff ff ff  ff ff 74 09 01 00 ff ff  |..........t.....|
00000070  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
*
000000c0  ff 25 e5 03 b7 a2 14 00  00 00 9d d2 03 00 5e 24  |.%............^$|
000000d0  00 00 72 00 7d 02 0e 00  0a 00 29 00 3d 0c 00 00  |..r.}.....).=...|
000000e0  ff ff ff ff ff ff ff ff  ff ff ff ff 00 00 1a 03  |................|
000000f0  48 00 04 00 48 00 9a 01  2c 00 e7 00 1e 00 4d 00  |H...H...,.....M.|
00000100  4f 00 ff ff ff ff ff ff  fe 00 ff ff ff 3c ff ff  |O............<..|
00000110  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000120  ff ff ff ff 33 33 03 00  ff ff ff ff ff ff ff ff  |....33..........|
00000130  ff ff 00 00 00 01 09 01  ff ff ff ff ff ff ef 14  |................|
00000140  19 00 67 14 19 00 00 e4  00 00 00 00 ff 7f 33 1a  |..g...........3.|
00000150  b3 00 b3 00 b3 00 b3 00  b3 00 b3 00 b3 00 b3 00  |................|
00000160  b3 00 00 00 46 00 28 00  1a 00 44 04 b0 04 66 01  |....F.(...D...f.|
00000170  82 00 00 00 3c 01 32 32  06 14 bd eb 00 d8 2f 4a  |....<.22....../J|
00000180  01 00 00 00 00 00 ff ff  ff ff ff ff ff ff ff ff  |................|
00000190  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
000001a0  ff ff 00 15 00 15 00 15  00 15 00 15 00 15 00 15  |................|
000001b0  00 15 00 15 00 15 00 00  00 00 00 00 00 00 00 00  |................|
000001c0  00 00 00 00 00 00 00 00  00 00 ff ff 00 00 00 00  |................|
000001d0  ff ff 0f ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
000001e0  10 1f 2c 1f 00 00 34 12  00 00 ff ff ff ff 1b 19  |..,...)}........|
000001f0  00 00 00 1a b3 00 b3 00  b3 00 b3 00 b3 00 b3 00  |................|
```

| Bytes | Encoding | Description |
|-------|----------|-------------|
| 0xd2 -0xd3    | LE | The last dive number recorded, e.g. 0x0072 = 114 |
| 0x13e - 0x141 | LE | Memory location of end of last recorded dive sample |
| 0x142 - 0x145 | LE | Memory location of end of last recorded inter-dive sample |
| 0x1e6 - 0x1e9 | LE | Serial number, e.g. 0x00001234 = 004660 |

```
config1:
00000000  b3 00 b3 00 b3 00 00 00  00 00 58 02 1a 00 44 04  |..........X...D.|
00000010  b0 04 66 01 82 00 00 00  3c 01 32 32 04 0a bd eb  |..f.....<.22....|
00000020  00 d8 0f 4a 01 00 00 00  00 00 ff ff ff ff ff ff  |...J............|
00000030  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000040  ff ff ff ff ff ff 00 15  00 15 00 15 00 15 00 15  |................|
00000050  00 15 00 15 00 15 00 15  00 15 00 00 00 00 00 00  |................|
00000060  00 00 00 00 00 00 00 00  00 00 00 00 00 00 ff ff  |................|
00000070  20 21 ac 00 cd cc 99 00  00 00 88 00 00 00 7a 00  | !............z.|
00000080  00 00 6d 00 00 00 63 00  00 00 56 00 00 00 49 00  |..m...c...V...I.|
00000090  00 00 3f 00 00 00 34 00  00 00 2b 00 00 00 27 00  |..?...4...+...'.|
000000a0  00 00 23 00 00 00 21 00  00 00 20 00 00 80 20 00  |..#...!... ... .|
000000b0  00 00 1f 00 00 80 1f 00  00 00 1e 00 00 c0 1e 00  |................|
000000c0  00 40 46 00 00 00 38 00  52 78 2f 00 66 66 29 00  |.@F...8.Rx/.ff).|
000000d0  7b 54 25 00 8f 42 22 00  3d 8a 20 00 c3 b5 1f 00  |{T%..B".=. .....|
000000e0  e1 7a 1e 00 f6 a8 1e 00  b8 1e 1d 00 00 c0 1d 00  |.z..............|
000000f0  00 80 1d 00 0a 57 1d 00  52 38 1d 00 66 26 1d 00  |.....W..R8..f&..|
00000100  9a 19 1d 00 ec 11 1d 00  cd 0c 1d 00 ae 07 1d 00  |................|
00000110  1f 05 01 00 f8 c9 02 00  05 8a 03 00 53 9b 05 00  |............S...|
00000120  1f 1f 07 00 6c 45 0a 00  b6 50 0e 00 64 a8 14 00  |....lE...P..d...|
00000130  bd cd 1d 00 e1 8b 29 00  6c f0 3b 00 f1 8d 54 00  |......).l.;...T.|
00000140  bc 8a 78 00 40 08 aa 00  f2 6c f1 00 04 f8 57 01  |..x.@....l....W.|
00000150  d8 88 e7 01 10 bf b4 02  5e 7e d7 03 a8 2e 73 05  |........^~....s.|
00000160  90 e8 ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|
00000170  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  |................|

```

There are two configuration blocks for the EMC. Block 0 contains information such as dive count and some pointers to sample data. This block also contains the dive computer configuration, like conservatism factor, gases, alarm thresholds, etc.

## Miscellaneous Block ##

```
Size: 1500 bytes
Command: 0x89, 0x05, 0xE0, 0x03, 0x00, 0xDC, 0x05
```

It's not clear what information is stored here.

## Logbook Block ##

```
Size: 256 bytes x dive_count
Command: 0x15, (4 byte address, LE), (4 byte size, LE), 0x05
```

Result:
```
00000000  28 2b 0a 08 06 0e 34 48  09 00 12 72 33 2a 4a 70  |(+....4H...r3*Jp|
00000010  33 2a 00 00 00 00 50 40  00 00 00 00 00 00 00 40  |3*....P@.......@|
00000020  09 00 bd eb 00 d8 2f 4a  01 00 53 06 00 00 d1 02  |....../J..S.....|
00000030  00 00 00 00 00 00 2f 2d  00 00 00 00 00 00 3d 00  |....../-......=.|
00000040  00 00 ee ff 00 00 00 00  50 04 00 00 00 00 00 00  |........P.......|
00000050  ff ff ff ff 07 00 00 00  3a 02 00 00 00 00 ff ff  |........:.......|
00000060  ff ff 38 00 01 00 ff ff  ff ff ff ff 00 00 b0 04  |..8.............|
00000070  b3 00 b3 00 b3 00 b3 00  b3 00 b3 00 b3 00 b3 00  |................|
00000080  b3 00 00 00 ff ff 00 00  58 02 00 15 1a 00 66 01  |........X.....f.|
00000090  00 15 00 15 00 15 00 15  00 15 00 15 00 15 00 15  |................|
000000a0  00 15 00 15 00 00 00 00  00 00 00 00 00 00 00 00  |................|
000000b0  00 00 00 00 00 00 00 00  82 00 00 00 04 00 ff ff  |................|
000000c0  ff ff ff ff ff ff 00 00  33 1a ff 00 00 ff ff 00  |........3.......|
000000d0  3c 3c 00 03 00 00 00 00  00 00 00 00 00 00 00 00  |<<..............|
000000e0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00000100  95 4a 09 00 00 00 00 00  50 50 00 00 00 00 00 00  |.J......PP......|
00000110  00 00 e9 02 00 00 00 00  3c 00 00 00 00 00 00 00  |........<.......|
00000120  00 00 00 00 73 2a 00 15  ff ff ff ff 00 00 00 00  |....s*..........|
00000130  03 00 6c 00 00 00 4b 00  57 02 00 00 00 00 00 00  |..l...K.W.......|
00000140  00 00 00 00 00 00 00 00  00 00 23 00 00 00 03 00  |..........#.....|
00000150  60 00 01 00 3c 00 03 00  53 00 00 15 00 00 00 15  |`...<...S.......|
00000160  00 00 ff 14 00 00 00 00  ff ff ff ff 00 00 ff ff  |................|
00000170  ff ff 00 00 00 00 ff ff  ff ff 00 00 ff ff ff ff  |................|
00000180  00 00 00 00 ff ff ff ff  00 00 d1 02 ff ff ff ff  |................|
00000190  ff ff e9 2c 03 00 5f 32  00 00 aa 2b ff ff ff ff  |...,.._2...+....|
000001a0  00 00 00 00 00 00 00 00  00 00 34 00 2e 0c 04 00  |..........4.....|
000001b0  00 00 00 01 01 51 00 00  00 00 00 00 00 00 00 00  |.....Q..........|
000001c0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
000001d0  00 00 00 00 00 00 00 00  2f 12 fb 0f 45 0d 8b 0a  |......../...E...|
000001e0  1a 08 14 06 79 04 41 03  57 02 ad 01 31 01 d8 00  |....y.A.W...1...|
000001f0  99 00 6c 00 4c 00 35 00  25 00 1a 00 12 00 0c 00  |..l.L.5.%.......|

(snip)
```

The EMC stores 512 bytes of data for each logged dive as summary dive information. This block is really two parts, the first half is written when the dive starts and contains information known at the time like start time, a pointer to the start of inter-dive events (events that occurred between the previous dive and this one), a pointer to the start of dive samples, altitude, water type, temperature, and the current configuration values set. The second half is written at the dive's end and contains summary information about the dive itself. It contains the run time, a pointer to the end of samples, maximum depth, average depth, minimum temperature, etc.

We need to use several pieces of information to formulate a command to read the logbook data. First we need to know the memory address at which the log starts, so far it's always 0x00000000. The next piece of information is the number of logged dives stored on the computer, this is found in the '''config0''' block.

To calculate the size of the read multiply the number of logged dives by 512 bytes.

In the above example you can extract the date from the first 6 bytes (sec, min, hour, day, month, year) or June, 8, 2014 10:42:40. This is followed by the start dive pointer (0x0094834). The pre-dive pointer is at 0x1E, or 0x00940000. The start depth is needed when processing the samples. It can be seen at 0x2a. The value 0x0653, or 1619 dec divided by 256 = 6.32 feet.

See [[Cochran EMC Log Format|CochranEmcLogFormat]] for more detail.


## Sample Block ##

```
Size: (obtained from sample pointers in dive log)
Command: 0x15, (4 byte address, LE), (4 byte size, LE), 0x05
```

Result:
```
00000000  10 d6 cb 2c 2a 26 28 07  03 06 0e c1 02 00 00 00  |...,*&(.........|
00000010  00 49 4f 00 00 00 d7 cb  2c 2a 27 28 07 03 06 0e  |.IO.....,*'(....|
00000020  c1 02 00 00 00 00 49 4f  02 42 c9 2c 2a 26 1d 08  |......IO.B.,*&..|
00000030  03 06 0e 04 03 00 00 00  00 37 50 00 03 a6 cb 2c  |.........7P....,|
00000040  2a 32 27 08 03 06 0e df  02 00 00 00 00 69 51 01  |*2'..........iQ.|
...
00000830  4d 31 4e 3b e3 f3 40 04  00 04 32 00 40 15 00 40  |M1N;..@...2.@..@|
00000840  32 00 41 13 00 01 32 00  40 02 00 41 32 00 01 01  |2.A...2.@..A2...|
00000850  00 40 32 00 01 04 00 02  32 00 40 0c 00 41 31 00  |.@2.....2.@..A1.|
00000860  41 07 00 40 31 00 40 87  00 40 31 00 01 06 00 02  |A..@1.@..@1.....|
00000870  31 00 02 0f ff 01 31 ff  01 17 00 40 31 00 01 10  |1.....1....@1...|
00000880  01 01 31 01 40 09 01 40  31 00 01 07 00 40 31 00  |..1.@..@1....@1.|
00000890  40 05 00 01 31 00 40 06  00 01 31 00 02 0f 00 02  |@...1.@...1.....|
000008a0  31 00 01 14 00 01 31 00  02 15 00 04 31 00 03 26  |1.....1.....1..&|
000008b0  00 03 31 00 03 2d 00 02  31 00 01 28 ff 02 31 ff  |..1..-..1..(..1.|
000008c0  01 1b 00 01 31 00 02 14  03 01 30 02 04 1e 02 04  |....1.....0.....|
```

Samples are recorded every second of the dive and continue during the off-gassing period. Intermixed within samples are dive events, e.g. alarms, deco events, gas changes, etc. Each sample is three bytes in size.

You can see in the above example that there are several inter-dive events, event 0x10 at byte 0 and event 00 at byte 0x15, there were too many pre-dive events to display.

The dive samples begin at byte 0x834 where you can see events E3 and F3 follo
wed by 0x40, the first depth sample which decodes to -0. The first ascent rate sample 0x04 follows and indicates a 4ft ascent rate. The third byte is the tissue load for the fastest tissue compartment. The first temp sample is at byte 0x2B, 0x81 (129 decimal) decodes to 129/2 + 20 = 84.5F. Also in the example you can see the dive end with events e1 and c0 at byte 0x170F. It's not safe to rely on this event to indicate the end of dive. It means a surface event but the dive could continue with a submerge. It's safest to rely on the end-dive pointer in the log.

### Sample Overview ###

The sample block contains all the sample data for logged dives. The dive computer has more capacity for logs than dive samples so on dive computers with lots of dives you may find that earlier dives don't have sample data. In order to use the sample data you first need the pointers contained in the logbook. Each log entry points to the start of interdive events prior to the dive, the start of dive samples and the end of dive samples. Following the dive samples are 10 to 20 minutes of surface samples. Surface samples are recorded in case the diver descends. If that happens the surface samples become part of the dive. If not the dive end pointer points to the beginning of the surface samples. These pointers are relative to the dive computer's memory. So a pointer that points to 0x20000 actually points to the first byte of the sample block.

```
+------------------+--------------+-----------------+------------------+
| interdive events | dive samples | surface samples | interdive events |
+------------------+--------------+-----------------+------------------+
^                  ^              ^                 ^                  ^--- cf_last_log
|                  |              |                 +--- cf_last_interdive
|                  |              +--- pt_profile_end
|                  +--- pt_profile_begin
+--- pt_profile_pre
```

A look at the raw data will show two distinct types of logs per dive. The pre-dive sample pointer points to events that occurred between this and the last dive. This is followed by dive samples.

|| 0x10........    || Pre-dive event, pointed to by pre-dive sample pointer in log
|| 0x02........    || Pre dive event
|| ...             || ...
|| 0x40 0x?? 0x??   || Start of sample data, second '0', pointed to be start dive sample pointer in log
|| ...             || ...

#### Inter-Dive (a.k.a Pre-Dive) Events ####

Before the first dive, between dives and after the last dive are inter-dive events. Cochran lists the various events in the menu but they include power-on, altitude change, temperature change, and configuration change events. These are multiple bytes (up to 20 bytes) because they contain a 6 byte time stamp (YMDhms bytes) and other data to describe the event.

Read [[Cochran Inter-Dive Events|CochranInterdiveEvents]] for more information.

### Dive Samples ###

The EMC records three pieces of information: change in depth, ascent rate and temperature. Depth is sampled every second and is stored in the first byte of the sample. Ascent rate is sampled in the first sample and every other second after and is recorded in the second byte. Temperature is sampled in the second sample and every other second after that.

| Seconds | Byte 1 | Byte 2 | Byte 3 |
|---------|--------|--------|--------|
|    0    | Depth  | Ascent rate | Tissue compartment 1 |
|    1    | Depth  | Temperature | Tissue compartment 2 |
|    2    | Depth  | Ascent rate | Tissue compartment 3 |
|    3    | Depth  | Temperature | Tissue compartment 4 |
|  ...    |  ...   |     ...     | .... |
|   19    | Depth  | Temperature | Tissue compartment 20 |
|   20    | Depth  | Ascent rate | NDL/deep stop minutes (LB) |
|   21    | Depth  | Temperature | NDL/deep stop minutes (HB) |
|   22    | Depth  | Ascent rate | Total deco minutes (LB) |
|   23    | Depth  | Temperature | Total deco minutes (HB) |
|   ...   |  ...   |    ...      | .... |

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
    // depth_feet is initialized with the start depth from the log.
    depth_feet += (float) (sample[0] & 0x3F) / 4 * (sample[0] & 0x40 ? -1 : 1);
}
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
```

#### Tissue Byte ####

I'm unsure how to interpret this byte. Higher values mean more saturation.

Sample code:

```
tissue = time_seconds % 24;
if (tissue >= 0 && tissue % <= 19)
	tissue[tissue] = sample[2];

if (tissue == 20)
	if (in_deco)
		first_stop_minutes = sample[2] + sample[5] * 256;
	else
		ndl_minutes = sample[2] + sample[5] * 256;
if (tissue == 22)
	if (in_deco)
		total_stop_minutes = sample[2] + sample[5] * 256;

sample += 3; // Advance to next sample
```

#### Dive Events ####

Most dive events are a single byte and indicate events like warnings (ascent rate, depth, battery, etc) and information like dive events (NDL, deco entered, exited, etc.) A few dive events have additional data bytes that describe the event more thoroughly, one example is a deco event where the deepest stop time and total stop time is encoded in four bytes that follow.

See [[Cochran Dive Events|CochranDiveEvents]] for more information on dive events.
