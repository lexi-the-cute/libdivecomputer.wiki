# Cochran EMC Logbook Format #

Each dive of the EMC is stored as a 512 byte record in a ring buffer called the logbook. This logbook entry contains all the summary information about the dive as well as pointers to where, in memory, the sample data related to the dive is stored. The buffer is circular in that it holds a finite number of entries and when they are all exhausted the oldest entry is overwritten. The maximum number of entries can vary between models and based on features enabled on the DC.

Sample data is also held in a ring buffer with older samples being overwritten when full. In some models/feature enablements there is more space for log entries than space to hold samples for as many dives so just because a dive is recorded in the logbook doesn't guarantee that the sample data exists.

## Overall Format ##

Each log entry is divided exactly in half with the first 256 bytes holding the start-of-dive information. This is information that is known when the dive computer enters dive mode (typically at 6ft.) Things like start date and time, surface water temp, previous surface interval, dive number and repetitive dive count, tissue compartment pressures and other information. It also contains pointers to the memory where the dive sample data starts. It contains two of these pointers, the first points to the start of pre-dive sample memory. These are events that occurred between the end of the last dive and this dive's start. These inter-dive events record significant events like altitude change, temperature change and configuration changes.

The second half of the log entry contains summary information known at the end of the dive. This includes information like dive time, maximum depth, average depth, minimum, maximum and average temperatures and ending tissue compartment pressures. This entry also contains a pointer to the end of the samples for this dive.

**Note:** All multi-byte integers are encoded in little endian format.

| Byte | Hex  | Size | Encoding | Description |
|------|------|------|----------|-------------|
|      |       |     |          | Dive Start Data |
|   0  | 0x00  |  1  |  0-59    | Start time second |
|   1  | 0x01  |  1  |  0-59    | Start time minute |
|   2  | 0x02  |  1  |  0-23    | Start time hour |
|   3  | 0x03  |  1  |  1-31    | Start date day |
|   4  | 0x04  |  1  |  1-12    | Start date month |
|   5  | 0x05  |  1  |  1-99, (< 92, add 2000; >= 92 add 1900) | Start date year |
|   6  | 0x06  |  4  |          | Pointer to dive sample data  |
|  10  | 0x0a  |  4  |  seconds since 1/1/1992 00:00:00 UTC | Internal clock time stamp of dive start |
|  14  | 0x0e  |  4  |  seconds since 1/1/1992 00:00:00 UTC | Internal clock time stamp of inter-dive samples |
|  18  | 0x12  |  6  |          | Unknown |
|  24  | 0x18  |  1  | &0x3 = 0-2 | Water conductivity, 0=fresh, 2=sea |
|  25  | 0x19  |  5  |          | Unknown |
|  30  | 0x1e  |  4  |          | Pointer to pre-dive sample data |
|  34  | 0x22  |  6  | bitfield | Dive computer configuration bitfield |
|  40  | 0x28  |  2  |          | Unknown |
|  42  | 0x2a  |  2  | /256 = feet | Start depth |
|  44  | 0x2c  |  2  |          | Unknown |
|  46  | 0x2d  |  2  | /256 = V | Starting battery voltage |
|  48  | 0x30  |  7  |          | Unknown |
|  55  | 0x37  |  1  |  F       | Start temperature in Fahrenheit |
|  56  | 0x38  |  28 |          | Unknown |
|  84  | 0x54  |  2  |  minutes | Surface interval prior to dive |
|  86  | 0x56  |  2  |          | Dive number |
|  88  | 0x58  |  1  |          | Unknown |
|  89  | 0x59  |  1  |  /4  kilo feet | Altitude in 1000s of feet |
|  90  | 0x5a  |  2  |  /256  hours | No-fly time at start of dive |
|  92  | 0x5c  |  20 |          | Unknown |
| 112  | 0x70  |  2  | /256 = % | PO2 Set point |
| 114  | 0x72  |  2  | /256 = % | PO2 Set point |
| 116  | 0x74  |  2  | /256 = % | PO2 Set point |
| 118  | 0x76  |  2  | /256 = % | PO2 Set point |
| 120  | 0x78  |  2  | /256 = % | PO2 Set point |
| 122  | 0x7a  |  2  | /256 = % | PO2 Set point |
| 124  | 0x7c  |  2  | /256 = % | PO2 Set point |
| 126  | 0x7e  |  2  | /256 = % | PO2 Set point |
| 128  | 0x80  |  2  | /256 = % | PO2 Set point |
| 130  | 0x82  |  12 |          | Unknown |
| 142  | 0x8e  |  2  | /256 = % | PO2 Alarm threshold |
| 144  | 0x90  |  2  | /256 = % | O2 percent, Gas 1 |
| 146  | 0x92  |  2  | /256 = % | O2 percent, Gas 2 |
| 148  | 0x94  |  2  | /256 = % | O2 percent, Gas 3 |
| 150  | 0x96  |  2  | /256 = % | O2 percent, Gas 4 |
| 152  | 0x98  |  2  | /256 = % | O2 percent, Gas 5 |
| 154  | 0x9a  |  2  | /256 = % | O2 percent, Gas 6 |
| 156  | 0x9c  |  2  | /256 = % | O2 percent, Gas 7 |
| 158  | 0x9e  |  2  | /256 = % | O2 percent, Gas 8 |
| 160  | 0xa0  |  2  | /256 = % | O2 percent, Gas 9 |
| 162  | 0xa2  |  2  | /256 = % | O2 percent, Gas 10 |
| 164  | 0xa4  |  2  | /256 = % | He percent, Gas 1 |
| 166  | 0xa6  |  2  | /256 = % | He percent, Gas 2 |
| 168  | 0xa8  |  2  | /256 = % | He percent, Gas 3 |
| 170  | 0xaa  |  2  | /256 = % | He percent, Gas 4 |
| 172  | 0xac  |  2  | /256 = % | He percent, Gas 5 |
| 174  | 0xae  |  2  | /256 = % | He percent, Gas 6 |
| 176  | 0xb0  |  2  | /256 = % | He percent, Gas 7 |
| 178  | 0xb2  |  2  | /256 = % | He percent, Gas 8 |
| 180  | 0xb4  |  2  | /256 = % | He percent, Gas 9 |
| 182  | 0xb6  |  2  | /256 = % | He percent, Gas 10 |
| 184  | 0xb8  |  2  |   feet   | Depth alarm threshold |
| 186  | 0xba  |  14 |          | Unknown |
| 200  | 0xc8  |  1  | /256 = % | Conservatism percentage |
| 201  | 0xc9  |  2  |          | Unknown |
| 203  | 0xcb  |  1  |          | Repetitive dive count (0 = first dive) |
| 204  | 0xcc  |  12 |          | Unknown |
| 216  | 0xd8  |  40 |  Unknown | Twenty 2 byte pressures for up to 20 tissues |
|      |       |     |          | Dive End Data |
| 256  | 0x100 |  4  |          | Pointer to end of dive samples |
| 260  | 0x104 |  33 |          | Unknown |
| 293  | 0x125 |   1 |  F       | Ending temperature in Fahrenheit |
| 294  | 0x126 |  10 |          | Unknown |
| 304  | 0x130 |  2  |  minutes | Run time (bottom time) |
| 306  | 0x132 |  2  | /4 = feet | Maximum depth |
| 308  | 0x134 |  2  |          | Unknown |
| 310  | 0x136 |  2  | /4 = feet | Average depth |
| 312  | 0x138 |  2  |  minutes | Minimum NDC |
| 314  | 0x13a |  2  |  seconds | Run time at which minimum NDC occurred |
| 316  | 0x13c |  2  |  minutes | Maximum forecasted deco time |
| 318  | 0x13e |  2  |  seconds | Run time at which maximum forecasted deco time occurred |
| 320  | 0x140 |  2  |  *10 = feet | Deepest deco ceiling |
| 322  | 0x142 |  2  |  minutes | Run time at which deepest ceiling occurred |
| 324  | 0x144 |  6  |          | Unknown |
| 330  | 0x14a |  1  |  feet/minute | Maximum ascent rate |
| 331  | 0x14b |  3  |          | Unknown |
| 334  | 0x14e |  2  |  minutes | Run time at which maximum ascent rate occurred |
| 336  | 0x150 |  58 |          | Unknown |
| 394  | 0x18a |  2  | /256 = V | Ending battery voltage |
| 396  | 0x18c |  7  |          | Unknown |
| 403  | 0x193 |  1  |  /2+20=F | Minimum temperature |
| 404  | 0x194 |  2  |  minutes | Run time at which minimum temperature occurred |
| 406  | 0x196 |  1  |          | Unknown |
| 407  | 0x197 |  1  |  /2+20=F | Maximum temperature |
| 408  | 0x198 |  2  |  minutes | Run time at which maximum temperature occurred |
| 410  | 0x19a |  18 |          | Unknown |
| 428  | 0x1ac |  2  |  / 256 = hours | No fly time at end of dive |
| 430  | 0x1ae |  2  |          | Number of events on this dive |
| 432  | 0x1b0 |  2  |  seconds | Actual deco time |
| 434  | 0x1b2 |  1  |          | Unknown |
| 435  | 0x1b3 |  1  |  seconds | Sample interval in seconds |
| 436  | 0x1b4 |  36 |          | Unknown |
| 472  | 0x1d8 |  40 |  Unknown | Twenty 2 byte pressures for up to 20 tissues |
