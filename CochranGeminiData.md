# Cochran Gemini Data Protocol #

This protocol is very similar to the [[Cochran Commander|CommanderData]] however because the Gemini supports logging of tank pressure its samples are extended to provide space for that information.

## Logbook Data ##

```
00000000  1d 04 12 03 03 06 57 03  04 00 50 1e 8f 15 a2 1a  |......W...P.....|
00000010  8f 15 00 00 00 00 44 52  00 22 00 00 00 00 00 00  |......DR."......|
00000020  04 00 db bd db 00 18 03  18 03 1b 00 6e 4d f7 4f  |............nM.O|
00000030  1b 00 3f 00 1b 00 0e 05  18 00 00 00 00 00 44 0b  |..?...........D.|
00000040  00 1b 00 1b 0f 00 00 00  60 00 00 00 00 1b 00 1b  |........`.......|
00000050  b0 04 b3 00 b3 00 00 00  58 02 00 15 35 00 66 01  |........X...5.f.|
00000060  50 0c 00 1b 00 1b 82 00  00 00 00 1a 00 00 03 1b  |P...............|
00000070  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000080  18 16 04 00 54 50 00 22  00 00 00 00 00 00 00 00  |....TP."........|
00000090  0e 01 39 00 0e 01 52 4c  cb 4a b9 19 ef 00 27 06  |..9...RL.J....'.|
000000a0  01 00 00 00 af 0e 26 00  e3 00 4c 00 44 00 12 00  |......&...L.D...|
000000b0  00 00 00 00 00 00 2f 00  15 00 60 00 08 0e 0a 00  |....../...`.....|
000000c0  00 00 55 00 af 0e af 0e  af 0e af 0e 12 00 11 00  |..U.............|
000000d0  ba 0f 00 15 00 15 00 15  00 15 af 0e af 0e 00 0b  |................|
000000e0  00 00 01 00 0e 25 c6 c6  67 72 0c 6b 00 01 00 3c  |.....%..gr.k...<|
000000f0  0e 15 1d 26 30 37 39 3a  38 30 28 1f 17 11 0c 09  |...&079:80(.....|
```

The first 6 bytes are the date (min, sec, day, hour, year, mon) or April, 18, 2003, 03:04:28. The start-dive sample offset is at 0x06, the value 0x00040357. The end-dive sample offset is at 0x80 and is 0x00041618. The starting PSI is at 0x3e an dis 0x0b44 or 2884 PSI. Start depth is at 0x38, or 18 / 4 = 4.50. Starting SGC (surface gas consumption, in PSI) is at 0x2a and is 0x001b or 27 PSI/minute. Since samples (other than temperature) log the change in a sensor reading the starting values are needed to seed the starting values.

The dive log format appears the same as the [[Cochran Commander log format|CochranCommanderLogFormat]].

## Sample Data ##

The sample data block contains all the data for the logged dives. Because the dive computer can record more dives than it has sample data memory the samples from earlier dives may have been overwritten by later dives. In order to parse the sample data for a dive pointers from the log data must be used. These pointers are relative to the start of memory on the dive computer so a pointer of 0x00040000 points to byte 0 of the sample data. The log contains three pointers: pre-dive events, dive-start and dive-end. Use these to location the dive's samples.

Sample data contains inter-dive events, dive samples and dive events. Inter-dive events occur before and after the dive. Dive events are embedded into the stream of dive samples.

### Inter-Dive Sample Events ###

The Cochran logs events like altitude changes, temperature changes and power-on events while the dive computer is above the surface. These events are much bigger because they contain date stamp information as well as information on the event. These aren't particularly useful for plotting dive profiles. It is important to know about these events when looking at raw sample data because they can indicate when dives start or end and can be useful when recovering sample data from corrupt dives.

Read [[Cochran Interdive Events|CochranInterdiveEvents]] for information on byte sizes of events.

### Dive Sample Data ###

```
00000000  40 09 01 01 40 01 01 6a  41 0e 40 01 41 80 40 6a  |@...@..jA.@.A.@j|
00000010  42 85 40 80 40 82 01 6a  41 87 42 08 40 94 41 6a  |B.@.@..jA.B.@.Aj|
00000020  41 8b 40 02 40 02 41 6a  40 8b 01 04 40 96 40 6a  |A.@.@.Aj@...@.@j|
00000030  41 86 40 04 01 04 41 6a  01 05 40 01 40 95 41 6a  |A.@...Aj..@.@.Aj|
00000040  40 85 42 08 41 05 41 6a  40 8b 01 01 02 80 02 6a  |@.B.A.Aj@......j|
00000050  02 19 40 04 40 9a 41 6a  40 96 01 05 42 80 42 6a  |..@.@.Aj@...B.Bj|
00000060  40 87 40 84 01 03 01 6a  40 08 40 83 40 97 40 6a  |@.@....j@.@.@.@j|
00000070  41 87 41 06 42 03 01 6a  01 88 01 88 40 81 01 6a  |A.A.B..j....@..j|
00000080  40 0b 40 05 40 8e 41 6a  01 84 41 80 01 03 41 6a  |@.@.@.Aj..A...Aj|
```

Samples are recorded every second. There are two bytes per sample. The first byte is always the depth change in 1/4 foot units. The second byte cycles through four different samples, ascent rate, SGC rate, tank PSI, and temperature. So although depth is sampled every second, the four are sampled every four seconds.

| Seconds | Byte 1 | Byte 2 |
|---------|--------|--------|
|    0    | Depth  | Ascent rate |
|    1    | Depth  | SGC rate |
|    2    | Depth  | Tank PSI |
|    3    | Depth  | Temperature |
|   ...   |  ...   | ... |

### Depth Change Byte ###

| Bit | Description |
|-----|-------------|
|  7  | Flag: 0=this is a sample, 1=this is a dive event |
|  6  | Flag: 0=depth change is negative (i.e. ascending), 1=positive |
| 5-0 | Depth change in 1/4 feet |

Sample code:

```
if (sample[1] & 0x80) {
    event_size = process_dive_event(sample);
    sample += event_size; // Advance past event.
} else {
    // depth_feet starts at the start depth defined in the log
    depth_feet += (float) (sample[0] & 0x3F) / 4 * (sample[0] & 0x40 ? -1 : 1);
}
```

### Ascent Rate Byte ###

| Bit | Description |
|-----|-------------|
|  7  | Flag: 1=ascent rate is positive (ascending), 0=ascent rate is negative |
| 6-0 | Ascent rate in feet per second |

Sample code:

```
if (time_seconds % 4 == 0)
    ascent_rate = (sample[1] & 0x7f) / 4 * (sample[1] & 0x80 ? 1 : -1);
```

### SGC Rate Byte ###

| Bit | Description |
|-----|-------------|
|  7  | Flag: 1=SGC rate change is negative, 0=positive |
| 6-0 | SGC rate change in 1/2 PSI per minute |

Sample code:
```
if (time_seconds % 4 == 1)
    sgc_rate -= (float) (sample[1] & 0x7f) * (sample[1] & 0x80 ? 1 : -1) / 2;
```

### Tank PSI Byte ###

| Bit | Description |
|-----|-------------|
|  7  | Flag: 1=PSI change is negative, 0=positive |
| 6-0 | PSI change in 1/4 PSI |

Sample code:
```
if (time_seconds % 4 == 2)
    psi -= (float) (sample[1] & 0x7f) * (sample[1] & 0x80 ? 1 : -1) / 4;
```

### Temperature Byte ###

### Tank PSI Byte ###

| Bit | Description |
|-----|-------------|
| 7-0 | Temperature in 1/2 degrees F above 20F |

Sample code:
```
if (time_seconds % 4 == 3)
    temperature_f = (float) sample[1] / 2 + 20;

sample += 2; // advance to next sample
```

### Dive Events ###

Dive events are interspersed with the dive samples and can be detected when the first byte of a sample has bit 7 set. When this bit is set it indicates this byte is a dive event. Most events are a single byte and indicate a warning or other event. Two types of dive events are followed by additional data bytes that describe the event. [[Cochran Dive Events|CochranDiveEvents]] shows the various known dive events and how many bytes each is comprised of.
